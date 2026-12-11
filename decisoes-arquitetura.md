# Decisões de arquitetura (ADRs)

Formato curto: contexto, decisão, consequências.

## ADR 1 — Entrada só por Cloudflare Tunnel (Zero Trust)

**Contexto.** O servidor doméstico está atrás de CGNAT e não recebe conexões. A VM em nuvem tem IP público, mas abrir
portas exige manter firewall, certificados e proteção contra varredura em dois lugares.

**Decisão.** Toda entrada passa por Cloudflare Tunnel, com conexão só de saída a partir de cada host. Painéis e SSH
ficam atrás do Cloudflare Access, com login do dono ou *service token* por consumidor.

**Consequências.**
- Nenhuma porta HTTP ou SSH aberta; a superfície de ataque é a borda da Cloudflare.
- WAF, cache e TLS saem de graça na borda.
- Dependência de um único provedor de borda. Fica mitigada por toda a configuração estar em código (reproduzível) e
  pela VPN opcional como acesso alternativo ao servidor doméstico.
- O próprio deploy passa pelo túnel e precisa sobreviver à recriação do `cloudflared` (subida fora da sessão SSH).

## ADR 2 — Borda em OpenTofu com estado remoto criptografado no R2

**Contexto.** Túneis, DNS, Access, WAF e rotas eram configurados no painel. Isso não deixava histórico nem revisão, e
o estado local do OpenTofu ficava preso a uma máquina.

**Decisão.** Toda a borda vira código em OpenTofu, aplicada pela CI. O estado fica num bucket R2 (backend `s3`, com
trava por arquivo), criptografado pelo próprio OpenTofu, e o apply para diante de qualquer destruição não autorizada.

**Consequências.**
- Mudança de borda passa por PR com `plan` revisado; o painel deixa de ser fonte da verdade.
- Estado acessível pela CI sem expor conteúdo sensível: sem a senha, o estado não abre.
- Recursos criados antes no painel precisam ser importados. Recursos fora do código (como um domínio personalizado
  preso a um Worker) podem conflitar com os declarados e precisam ser tirados antes do apply.

## ADR 3 — Contingência na borda com reserva por Service Binding

**Contexto.** Uma VM gratuita pode ser recuperada pelo provedor ou cair sem aviso. Sem reserva, o site e a API ficam
fora até a intervenção manual.

**Decisão.** Um Worker na frente da raiz mantém um estado (`normal` ou `contingencia`) num KV. Erro de túnel ou rede
grava `contingencia` e passa o tráfego para uma cópia da aplicação em Workers, chamada por Service Binding. A volta à
origem é explícita, feita pela rotina de reconciliação de dados.

**Consequências.**
- Disponibilidade sem servidor extra, dentro do plano gratuito.
- A reserva não tem hostname público próprio: só a borda a alcança.
- A troca de origem exige reconciliar os dados gravados durante a queda. Sem essa rotina, a volta não é automática
  (decisão consciente: preferir ficar na reserva a perder escrita).
- Só erros de infraestrutura disparam a contingência; o `500` da aplicação passa ao cliente.

## ADR 4 — Esteira única com módulos por caminho

**Contexto.** Quatro workflows separados (deploy, docs, borda, worker) disparavam juntos no mesmo merge, mandavam um
aviso cada e reimplantavam a VM mesmo quando só a documentação ou a borda mudava.

**Decisão.** Um workflow só, cujo primeiro job detecta os caminhos alterados e liga apenas os módulos afetados. Os
deploys seguem uma ordem (borda antes de Worker e VM), e mudança na própria esteira só valida.

**Consequências.**
- Menos execuções, nenhum deploy desnecessário, um ponto só para manter.
- Os nomes dos checks mudam (`stack-validate`, `edge-plan`...), o que importa se houver proteção de branch exigindo
  checks.
- A execução manual escolhe o módulo, o que permite republicar algo sem mudança de código.

## ADR 5 — Avisos enxutos: só o que rodou e o resumo da falha

**Contexto.** Com a esteira única, a maioria dos jobs aparece como `skipped` em cada execução, e a mensagem dizia
"falhou" sem dizer onde nem por quê.

**Decisão.** O workflow reutilizável de aviso descarta os `skipped`, trata `cancelled` como falha e, para cada job que
falhou, busca pela API a etapa e as últimas 3 linhas antes do `##[error]`, com o link do log. Sem permissão de
leitura do Actions, a mensagem sai igual, dizendo que o log está indisponível.

**Consequências.**
- A causa da maioria das falhas aparece no próprio aviso, sem abrir o GitHub.
- O trecho do log é curto de propósito: o GitHub mascara secrets registrados, mas um valor derivado pode escapar, e
  3 linhas limitam essa exposição.
- Cada repositório que usa o aviso concede `actions: read` ao job de notificação.
