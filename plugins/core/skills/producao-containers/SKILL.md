---
name: producao-containers
description: Use antes de propor, revisar ou aplicar endurecimento (firewall, SSH, sysctl, daemon do Docker) em servidor de producao que roda containers ou orquestracao (Swarm, Kubernetes, Compose), e ao avaliar script de hardening de terceiros para esse tipo de host.
---

# Endurecer servidor de produção com containers

O invariante:

> **Uma medida de segurança que derruba o acesso ou os serviços é um incidente,
> não uma correção.**

O segundo: **reverter é voltar ao estado exato de antes, nunca a um estado
"permissivo".** Desligar o firewall "para garantir o acesso" troca um risco
visível por um risco silencioso.

Um VPS sozinho e um nó de Swarm ou Kubernetes parecem iguais por SSH. Não são.
No nó orquestrado, o runtime é dono de parte do firewall, as portas entre nós
não aparecem no `docker ps`, e reiniciar o daemon é reiniciar a produção.

## Antes de qualquer mudança

1. **Liste as medidas e espere a autorização.** Por servidor, toda vez. Uma
   autorização anterior não vale para a próxima mudança.
2. **Descubra o papel do host:**

   ```bash
   docker info --format '{{.Swarm.LocalNodeState}} {{.Swarm.ControlAvailable}}'
   pgrep -a kubelet; pgrep -a kube-proxy
   ss -lntup                      # tudo o que escuta, inclusive fora do Docker
   docker service ls --format '{{.Name}} {{.Ports}}'   # o que o routing mesh publica
   ```

3. **Mostre o impacto antes de aplicar:** o que vai ser bloqueado, quais
   conexões em uso caem e quais serviços reiniciam. Se a ferramenta tem modo de
   ensaio, rode o ensaio e mostre o resultado.
4. **Nunca feche o próprio caminho de acesso.** Mexer em SSH, como trocar a
   porta, exigir só chave ou restringir o root, é decisão do dono do servidor,
   não melhoria automática.

## O que nunca fazer num nó orquestrado

| Ação | Por quê |
|---|---|
| `iptables -F` / política `ACCEPT` como "rollback" | apaga `DOCKER-USER`, `DOCKER-ISOLATION-*`, `DOCKER-INGRESS`, `KUBE-*` e as regras da CNI, e deixa o host sem firewall |
| `systemctl restart docker` automático | reinicia todos os containers: em Swarm de um nó só, a produção inteira cai; no Kubernetes, os pods morrem |
| UFW `default deny` liberando só SSH, 80 e 443 | bloqueia o tráfego entre nós do cluster (portas abaixo) e serviços fora do Docker |
| `ufw limit` na porta do SSH | por volta de 6 conexões a cada 30 s por IP: pipeline de deploy, Ansible e painel de gestão começam a falhar de forma intermitente |
| `MaxAuthTries` baixo sem avisar | cliente com várias chaves no agente recebe `Too many authentication failures` |
| `rp_filter = 1` às cegas | pode quebrar host com várias interfaces, roteamento assimétrico e algumas CNIs |

Portas entre nós, que vão para a chain INPUT do host:

- **Swarm:** 2377/tcp, 7946/tcp+udp, 4789/udp
- **Kubernetes:** 6443, 10250, 2379–2380
- **CNI:** VXLAN 8472/udp, BGP 179/tcp, WireGuard 51820/udp, conforme a CNI

## Containers ignoram o UFW

Porta publicada pelo Docker passa pela `FORWARD` e pela `nat`, não pela `INPUT`.
O UFW em `deny` mostra "protegido" enquanto o container continua aberto para a
internet.

- Para auditar, olhe `docker ps` **e** `docker service ls`. Serviço do Swarm
  publicado pelo routing mesh não mostra `0.0.0.0:` no `docker ps`. Confira
  também o IPv6 (`[::]:`).
- Para remediar, use regras em `DOCKER-USER` ou faça o bind em `127.0.0.1`
  atrás do proxy reverso. Nunca dependa só do UFW.
- `live-restore` vale apenas para containers avulsos, não para serviços do Swarm.
  Não o apresente como correção num nó Swarm.

## Reversão automática (dead-man's switch)

É o mecanismo certo para mudanças em rede e SSH, desde que feito assim:

- **Salve o que vai ser alterado e restaure exatamente isso:**
  - `iptables-save` / `ip6tables-save` com `-restore`;
  - cópia de `/etc/ufw/`, não o texto do `ufw status`;
  - o drop-in do sshd;
  - o arquivo do `sysctl.d`;
  - o `daemon.json`.
- **Cubra tudo o que a mudança tocou.** Se o sysctl entrou na mudança, ele
  entra na reversão.
- **Arme o timer fora da sessão.** Use `systemd-run --on-active=5m`, ou então
  `setsid nohup` como alternativa. Um subshell em background pode morrer junto
  com a conexão que ele deveria proteger.
- **Confirme por uma conexão nova,** feita do mesmo lugar de onde o acesso
  real acontece, e com o mesmo método de autenticação.
- **Não reinicie o runtime e não esvazie chains na reversão.** Se a restauração
  exata não for possível, pare e chame o humano.

## Avaliar script de hardening de terceiros

Leia antes de rodar. Rodar para ver o que faz, em produção, é exatamente o
risco. Perguntas que reprovam rápido:

1. A reversão restaura o backup ou só "abre tudo"? Ela cobre tudo o que o
   script altera?
2. Existe `iptables -F`, `ufw disable`, `restart docker` ou `restart kubelet`
   em algum caminho automático?
3. O firewall novo conhece as portas do cluster e os serviços que escutam fora
   do Docker?
4. A checagem de chave antes de desligar a senha confirma a chave **de quem está
   rodando**, ou aceita qualquer `authorized_keys` em `/home/*`?
5. O que o README promete, como "zero lockout", "MCP" ou "production-ready",
   existe no código?

Para comentar no repositório do autor, aponte arquivo e linha, explique o
cenário de falha e proponha a correção. Reconheça as boas ideias. Crítica sem
caminho de correção não ajuda ninguém.
