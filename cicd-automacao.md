# CI/CD e automação

## Esteira única

Um workflow só (`esteira.yml`) roda em `pull_request`, em `push` no ramo principal e em execução manual. O primeiro
job descobre o que mudou e liga **só** os módulos afetados.

```mermaid
flowchart TD
  ev([PR, push ou manual]) --> m[mudancas<br/>paths-filter]
  m -->|borda| bv[borda-validar]
  m -->|borda e PR| bp[borda-plan]
  m -->|worker| wv[worker-validar]
  m -->|stack| sv[stack-validar]
  m -->|docs| dv[docs-validar]
  m -->|ferramentas| fv[ferramentas-validar]
  bv -->|push| ba[borda-apply]
  wv -->|push| wd[worker-deploy]
  sv -->|push| sd[stack-deploy]
  ba -.espera.-> wd
  ba -.espera.-> sd
  bp & ba & wd & sd & dv & fv --> n[notificar<br/>um aviso só]
```

| Módulo | Caminhos (exemplo) | Valida | Implanta (push) |
| --- | --- | --- | --- |
| `borda` | `opentofu/**` | `tofu fmt -check`, `tofu validate`; `plan` no PR | `tofu apply` com trava contra destruição |
| `worker` | `services/<worker>/**`, `package*.json` | `wrangler deploy --dry-run` | `wrangler deploy` |
| `stack` | `docker-compose.yml`, `compose/**`, `services/**`, `scripts/stack.sh` | `docker compose config` de cada ambiente e stack | deploy na VM por SSH |
| `docs` | `docs/**`, `**/*.md` | links, âncoras e SVG | — |
| `ferramentas` | `package*.json`, scripts de tooling | `npm ci` e checagens | — |

Regras que evitam surpresa:

- **Mudança na própria esteira só valida.** Ela liga a validação de todos os módulos, mas nenhum plan, apply ou
  deploy.
- **Ordem:** o deploy do Worker e o da VM esperam o apply da borda quando ele roda, e não seguem se ele falhar.
- **Concorrência por recurso:** um job por vez no estado do OpenTofu, no deploy do Worker e no deploy da VM.
- **Dependabot:** os PRs dele passam pela mesma esteira. Só o `plan` fica de fora, porque esses PRs não recebem
  secrets.
- **Fonte única:** a lista de stacks de cada ambiente vem do próprio script de subida (`stack.sh <ambiente>
  --stacks`); a esteira valida o que ele lista.

## OpenTofu com estado no R2

- Backend `s3` apontando para um bucket do Cloudflare R2, com trava de concorrência por arquivo (`use_lockfile`).
- Estado e planos **criptografados pelo próprio OpenTofu** (`pbkdf2` + `aes_gcm`). Estado sem criptografia é
  recusado.
- Valores que não são segredo (IDs de conta e zona, nomes dos túneis, nome do bucket) ficam num `*.auto.tfvars`
  versionado. Credenciais e a senha do estado vêm de secrets.
- **Trava contra destruição:** antes do `apply`, um script lê o plano em JSON. Se alguma mudança contém `delete`
  (apagar ou recriar), o job para, e só segue por execução manual com `permitir_destruicao`.

```bash
tofu plan -out=tfplan
tofu show -json tfplan > plano.json
bash scripts/opentofu/trava-destruicao.sh plano.json   # falha se houver delete sem permissão
tofu apply tfplan
```

## Deploy na VM

```mermaid
sequenceDiagram
  participant GH as Runner do GitHub
  participant CF as Cloudflare Access
  participant VM as VM (sshd via túnel)
  GH->>CF: cloudflared access ssh + service token
  CF->>VM: SSH pelo túnel (nenhuma porta aberta)
  GH->>VM: git fetch + reset no clone
  GH->>VM: grava .env a partir dos secrets (umask 077)
  GH->>VM: pull das imagens + up -d --remove-orphans (fora da sessão)
  GH->>VM: reconecta e confere status e túnel
```

- A VM **não faz build**: só baixa imagens prontas, com tag fixada.
- O SSH passa pelo próprio túnel da VM. Se o `up` recriar o `cloudflared`, a sessão cai. Por isso a subida roda
  fora da sessão (`setsid nohup`), grava log e código de saída, e o passo seguinte reconecta por até alguns minutos
  para conferir.
- `known_hosts` fixo (`StrictHostKeyChecking yes`) e *service token* exclusivo do deploy.

## Avisos no Discord

Cada execução manda **uma** mensagem, pelo workflow reutilizável da organização:

| Identidade | Quando |
| --- | --- |
| **Ryuu DevOps** | PR, push e execução manual |
| **Ryuu Watch** | execuções do Dependabot; alertas de queda vêm do Worker de contingência |

Para reduzir ruído:

- **Só o que rodou:** jobs `skipped` não aparecem. `success` ✅, `failure` ❌ e `cancelled` ⏹️ (conta como falha).
- **Resumo da falha:** nome do job e da etapa que quebrou e as **últimas 3 linhas antes do `##[error]`** do log, sem
  data nem cores e com até ~300 caracteres, mais o link direto para o log completo.
- **Degradação segura:** o resumo lê a API do Actions (`actions: read`). Sem essa permissão, a mensagem sai do mesmo
  jeito, avisando que o log está indisponível.

```text
Esteira — falhou
repo · main @ abc1234 · PR #12: ajusta rota
✅ mudancas   ✅ worker-validar
❌ worker-deploy · etapa `Publicar o worker`
   No access to the specified service.
   [log do job](<LINK_DO_JOB>)
```
