# infra-docs

![Docker Compose](https://img.shields.io/badge/runtime-docker_compose-2496ED)
![Cloudflare Tunnel](https://img.shields.io/badge/acesso-cloudflare_tunnel-F38020)
![Cloudflare Workers](https://img.shields.io/badge/conting%C3%AAncia-cloudflare_workers-F38020)
![OpenTofu](https://img.shields.io/badge/borda-opentofu-FFDA18)
![Cloudflare R2](https://img.shields.io/badge/estado-cloudflare_r2-F38020)
![GitHub Actions](https://img.shields.io/badge/ci%2Fcd-github_actions-2088FF)
![Zero Trust](https://img.shields.io/badge/acesso-zero_trust-6E40C9)

Documentação pública de uma infraestrutura pessoal que junta um servidor doméstico, uma VM gratuita em nuvem e a borda
da Cloudflare. O site e a API saem da VM, e os serviços pessoais (nuvem de arquivos, chat, monitoramento) saem do
servidor doméstico, atrás de CGNAT. Nenhum host tem porta de entrada aberta: tudo entra pela Cloudflare, de dentro
para fora, pelo Cloudflare Tunnel. Se a origem principal cai, um Worker na borda passa o tráfego para uma reserva
serverless. A borda inteira (túneis, DNS, Access, WAF, cache e rotas) é código em OpenTofu, e uma esteira única valida
e implanta só o que mudou.

> Conteúdo sanitizado: endereços, domínios, identificadores e segredos reais aparecem como placeholders
> (`app.seudominio.com`, `<INTERNAL_IP>`, `<DISCORD_WEBHOOK_URL>`). Este repositório é espelhado automaticamente a
> partir do repositório privado da infraestrutura.

```mermaid
flowchart LR
    internet((Internet)) --> cf[Cloudflare<br/>WAF, Access, cache]
    cf --> worker[Worker de contingência<br/>estado no KV]
    worker -->|normal| tvm[túnel da VM]
    worker -->|contingência| reserva[Worker reserva<br/>Service Binding]
    worker -->|serviços pessoais| tcasa[túnel da casa]
    tvm --> app[app]
    tcasa --> svc[serviços na rede interna]
```

## 1. Peças principais

| Peça | Tecnologia | Papel |
| --- | --- | --- |
| Entrada | Cloudflare Tunnel (`cloudflared`) | conexão só de saída a partir de cada host; nenhuma porta aberta |
| Borda | Cloudflare WAF, Access, Cache Rules | filtra ataques, exige identidade nos painéis e no SSH, faz cache do site público |
| Contingência | Cloudflare Workers + Workers KV | detecta queda da origem e atende pela reserva serverless |
| Infra como código | OpenTofu, estado no Cloudflare R2 | borda declarada em código, com estado criptografado e trava contra destruição |
| Contêineres | Docker Compose em stacks | túnel, rede, bancos, apps, monitoramento e VPN, que sobem e atualizam sem tocar umas nas outras |
| Monitoramento | Beszel | hub no servidor doméstico, agente opcional na VM |
| Acesso privado | Cloudflare WARP, WireGuard (opcional) | dispositivos do dono alcançam serviços privados sem porta aberta |
| CI/CD | GitHub Actions | esteira única por módulos e um aviso enxuto no Discord por execução |

## 2. Princípios de defesa em profundidade

1. **Nada exposto por padrão:** nenhum host publica porta HTTP ou SSH para a internet.
2. **Borda antes da origem:** WAF, limitação de taxa e checagem de navegador filtram o tráfego antes do túnel.
3. **Identidade em vez de rede:** painéis e SSH ficam atrás do Access, com login do dono ou *service token* por
   consumidor.
4. **Isolamento entre contêineres:** rede Docker dedicada, bancos sem publicação para a internet e limite de memória
   por serviço.
5. **Camadas adicionais:** VPN WireGuard e firewall `iptables` em contêiner prontos para o servidor doméstico.
6. **Segredos fora do git:** só modelos `.env.example` são versionados; a CI grava os valores reais a partir de
   secrets.
7. **Falha explícita:** secret ausente, plano que apaga recurso ou subida que não termina param a esteira com a causa.

## 3. Estrutura do repositório

```text
README.md                          visão geral (este arquivo)
seguranca-borda-e-rede.md          túnel, Zero Trust, WAF, contingência na borda, isolamento e camadas extras
cicd-automacao.md                  esteira única, OpenTofu com estado no R2, deploy na VM e avisos no Discord
decisoes-arquitetura.md            ADRs das principais escolhas
examples/docker-compose.example.yml  stack com túnel e rede interna, sem porta publicada
examples/esteira.example.yml       esteira com módulos por caminho, trava contra destruição e aviso único
```

## 4. Exemplos

- [`examples/docker-compose.example.yml`](examples/docker-compose.example.yml): o túnel na frente de uma aplicação
  e de um banco, sem `ports:`, com tag fixada, limite de memória e `.env` obrigatório.
- [`examples/esteira.example.yml`](examples/esteira.example.yml): detecção de mudanças com `dorny/paths-filter`,
  validação e apply do OpenTofu com trava contra destruição, deploy que espera a borda e um aviso só no fim.

Os exemplos usam placeholders (`<VERSAO>`, `<PORTA_INTERNA>`, `<ORG>`) e não rodam sem preenchê-los.

## 5. Documentação complementar

- [Segurança de borda e rede](seguranca-borda-e-rede.md)
- [CI/CD e automação](cicd-automacao.md)
- [Decisões de arquitetura](decisoes-arquitetura.md)
