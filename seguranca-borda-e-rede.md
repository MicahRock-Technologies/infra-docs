# Segurança de borda e rede

## Visão geral

```mermaid
flowchart LR
  user([Visitante]) --> waf
  admin([Dono, com login]) --> access

  subgraph cf[Cloudflare]
    waf[WAF e rate limit] --> worker[Worker de contingência]
    access[Access / Zero Trust] --> worker
    worker -- estado --> kv[(Workers KV)]
    worker -- Service Binding --> reserva[Worker reserva<br/>app + banco serverless]
  end

  subgraph vm[VM em nuvem]
    tvm[cloudflared] --> app[app:PORTA_INTERNA]
  end

  subgraph casa[Servidor doméstico - CGNAT]
    tcasa[cloudflared] --> svc[serviços na rede interna]
    svc --> db[(bancos de laboratório)]
  end

  worker -->|túnel da VM| tvm
  worker -->|túnel da casa| tcasa
```

As setas para os túneis são lógicas: quem abre a conexão é o `cloudflared` de cada host, **de dentro para fora**.

## Cloudflare Tunnel sem portas expostas

- Cada host roda um contêiner `cloudflared` com o token do seu túnel. A conexão é só de saída, então nenhum host
  publica porta HTTP ou SSH.
- O servidor doméstico fica atrás de CGNAT e nem teria como receber conexão. O túnel resolve isso sem DDNS e sem
  redirecionamento de porta.
- O ingress de cada túnel (qual hostname vai para qual `contêiner:porta`) fica no OpenTofu, não no `cloudflared`. O
  roteamento é revisado em PR e aplicado pela esteira.
- Hostname sem regra recebe `404` no próprio túnel.

```text
app.seudominio.com    -> http://app:<PORTA_INTERNA>        (túnel da VM)
cloud.seudominio.com  -> http://<HOST_INTERNO>:<PORTA_INTERNA> (túnel da casa)
ssh-vm.seudominio.com -> ssh://<HOST_INTERNO>:22           (túnel da VM, atrás do Access)
```

## Zero Trust com Access

- Painéis administrativos e o hostname de SSH ficam atrás do Cloudflare Access.
- Pessoas entram com login do dono; máquinas, com um *service token* por consumidor (um para o deploy da CI, outro
  para o backup), que pode ser revogado sozinho.
- Caminhos que precisam ficar públicos dentro de um hostname protegido (por exemplo, a conexão dos agentes de
  monitoramento) têm uma aplicação de Access própria, mais específica, com política *bypass* só naquele caminho.
- Dispositivos do dono (celular, PC) entram pelo WARP e alcançam serviços privados sem porta aberta.

## WAF da zona

- Regras gerenciadas e regras próprias bloqueiam scanners e caminhos típicos de ataque (`/wp-admin`, `/.env`,
  `/.git`) antes da origem.
- Limitação de taxa nos endpoints de autenticação.
- Checagem de integridade do navegador e proteção contra bots ligadas na zona.
- Tudo declarado no OpenTofu: mudança de regra passa por PR e plano revisado.

## Contingência na borda (Workers)

Um Worker gratuito fica na frente das rotas públicas:

1. **Normal:** repassa a requisição à origem pelo túnel, com timeout. Respostas da aplicação, inclusive `500`, passam
   como vieram.
2. **Queda:** só erros de túnel ou rede (`502`, `503`, `504`, `521`–`523`, `530`, falha de conexão ou timeout)
   disparam a contingência.
3. **Contingência:** o Worker grava o estado num KV, avisa no Discord (no máximo uma vez por janela) e atende pela
   reserva, outro Worker com a aplicação e um banco serverless, chamado por **Service Binding**, sem hostname público.
4. **Retorno:** só depois que a rotina de reconciliação aplica na origem os dados gravados na reserva. Assim, a troca
   de origem não perde nem diverge dados.

Para serviços sem reserva, o Worker devolve páginas próprias de manutenção e de erro (`404`, `500`, `502`, `503`)
apenas para navegação (`Accept: text/html`); chamadas de API recebem o erro original.

As rotas ficam em *fail open*: se a cota diária gratuita de Workers acaba, o tráfego segue direto para a origem.

## Isolamento de contêineres

- Todos os serviços ficam numa rede Docker externa dedicada (`proxy-network`) e se chamam pelo nome do contêiner.
- Bancos de laboratório não são publicados para a internet. Só existem no servidor doméstico e escutam na rede
  interna ou na LAN.
- A VM em nuvem roda só o essencial (túnel, aplicação e agente de monitoramento), com limite de memória por
  contêiner e swap de proteção contra o OOM killer.
- O agente de monitoramento da VM usa a rede do host, mas escuta só em `127.0.0.1` e não monta o `docker.sock`.
- Imagens com tag de versão fixada, nunca `latest`; o Dependabot propõe as atualizações por PR.

## Camadas adicionais

| Camada | Estado | Uso |
| --- | --- | --- |
| WireGuard | opcional (perfil do compose) | VPN própria para o servidor doméstico |
| Firewall `iptables` em contêiner | pronto, desligado | camada extra no servidor doméstico |
| DNS local (`dnsmasq`) | ativo no servidor doméstico | nomes internos na LAN, sem depender do DNS público |

## Segredos

- Só modelos `.env.example` (nomes de variáveis, sem valor) são versionados.
- Na VM, os `.env` são gravados pela CI a partir de secrets, com `umask 077`. Os valores vão entre aspas simples (o
  compose não interpreta `$`) e não podem ter aspas nem quebra de linha.
- O token de API da borda é exclusivo da esteira, sem permissão de storage, e não fica em nenhuma máquina que roda
  serviço.
