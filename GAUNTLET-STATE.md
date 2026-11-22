# Gauntlet Loop — tresia.com.br (index.html)

**Objective**: Auditoria a11y + UX — achar e corrigir defeitos remanescentes de acessibilidade, responsividade e UX, sem redesign visual. Preservar GTM, canonical/OG e os tokens de design.
**Metric** (harness `measure.mjs`, Playwright + Chrome headless):
- axe-core (WCAG 2.0/2.1/2.2 A/AA + best-practice): 0 violações serious/critical em 375px e 1440px
- Lighthouse mobile e desktop: Accessibility, SEO e Best Practices ≥ 95
- Sem rolagem horizontal em 375px e 1440px; 0 erros de console (exceto GTM)
- Crítico independente: PASS no checklist manual WCAG 2.2 AA do componente (teclado, foco, movimento, alvos de toque, conteúdo)
**Boundary**: máx. 3 rodadas builder→crítico por componente; depois crítico de integração e relatório.
**Git**: branch local `gauntlet/site`, sem push. Hook Nova bloqueia commit sem evaluator PASS → decisão do usuário: sem commits até o fim; snapshots em `scratchpad/snap/`, críticos avaliam cópias congeladas em `scratchpad/sites/<comp>-r<n>/`. Baseline determinístico: `base0-{375,1440}.png` (canvas oculto).

**No-redesign metric**: screenshots full-page 375/1440 (reduced-motion, animações pausadas) do commit 970cdf4 em `scratchpad/harness/baseline-{375,1440}.png` (`shots.mjs`). Mudança visível fora do gap corrigido = FAIL.
**Exceções visuais aprovadas pelo usuário (2026-11-20)**: (1) botão pausar/reproduzir no hero; (2) restaurar estilo declarado dos kickers `.head .kicker` (laranja-600, .76rem). Fora disso, diff visual = FAIL.
**Não-regressão**: as 5 linhas `done:` de `.kata/*.yaml` continuam verdadeiras (ex.: contato DEVE continuar `<dl>`).

## Checklists manuais (probes Playwright)
- **A-global**: 2.4.1 skip-link primeiro foco e alvo `<main>` focável; 2.4.11 foco não obscurecido pelo header sticky ao tabular a página toda; 2.4.7 foco visível em todos os interativos; menu mobile (390px): aria-expanded/rótulo, Escape, clique fora, foco devolvido, sem foco em links ocultos com menu fechado; 2.5.8 alvos ≥ 24×24; 1.4.10 reflow em 320px; 1.4.12 text-spacing sem corte; reduced-motion desliga scroll suave/transições; `lang`, título, meta.
- **B-hero**: 2.2.2 demo em ciclo (setInterval 7s) tem mecanismo de pausa/parada ou para sozinho; reduced-motion para de fato o ciclo e as animações; nada de `aria-live` martelando leitor de tela; contraste de texto sobre gradiente/imagem (medido); h1 único; CTAs ≥ 24px; 320px sem corte.
- **C-conteudo**: hierarquia de headings sem saltos; cartões sem affordance falsa; CTA "Solicitar orçamento" → #contato; passos animados param com reduced-motion; contraste de textos secundários; 320px.
- **D-contato-rodape**: `<dl>` válido (axe definition-list/dlitem); links nova aba com aviso; contraste na seção escura (`.contact .k`, `.foot-bottom`) ≥ 4,5:1; links do rodapé ≥ 24×24 ou espaçamento suficiente (2.5.8); tel/mailto corretos; headings do rodapé coerentes.

## Baseline (rodada 0)
Lighthouse mobile: Perf 87 · A11y 93 · BP 100 · SEO 100 — desktop: Perf 98 · A11y 93 · BP 100 · SEO 100
axe serious: `definition-list`, `dlitem` (dl do #contato com div aninhado). Sem overflow, sem erros de console.

| Componente | Escopo | Status | Rodada | Último gap crítico |
|---|---|---|---|---|
| A-global | head/meta, skip-link, nav + menu mobile, CSS global, foco, reduced-motion | building→critique r2 | 1 build | aplicado: `html{scroll-padding-top:84px}`, outline `--orange-600` (escuro: `--orange`), menu fecha em focusout, skip-link foca main via JS. Diff 0 px. Original: 2.4.11: Shift+Tab em 375/320 deixa link do Maps e logo do rodapé 100% sob header sticky → `html{scroll-padding-top:84px} section[id]{scroll-margin-top:0}`. Secundários: 1.4.11 outline laranja 2,46:1 no claro (→ `--orange-600` 4,93:1 / 3,69:1 no escuro); menu mobile sem focusout; `main` sem tabindex=-1 |
| B-hero | #topo, ilustração/demo animada em ciclo | build r2→critique r3 (última) | r2 build | r2 build: syncToggle adia esconder até blur. Crítica r2: 2.2.2 agora OK (15 animações pausam, canvas congela, edge cases ok, 0 diff visual além do botão/.live). GAP: anel de foco do `.motion-toggle` 2,34–2,58:1 (<3:1) → coberto pela troca global para `--orange-600` em A-global; secundário: foco cai no body se reduced-motion esconde o botão focado. Original: 2.2.2: demo cicla 7s + canvas rAF + blink/wave infinitos, sem controle de pausa (botão fora de `.demo` role=img; deve pausar animações infinitas da página toda: hop/dash/pulse). Secundários: 1.4.11 anel de foco laranja 2,46:1 sobre #fbf9f6 (→ A-global); `.live` quebra em 320px |
| C-conteudo | #como-funciona, #solucoes, CTA | **pass** | r2 (crítico novo) | PASS: AX tree sem 01/02/03, print mostra 9/9 .reveal, kickers = .kicker (4,93/5,18:1), crops 0 px fora dos kickers (shift 4,11/8,22px esperado), axe 0. | aplicado: `::before` alt-text `/ ""`, `@media print` p/ `.reveal`, `.head .kicker` (4,93:1 / 5,18:1). Kicker menor desloca conteúdo ~4px cada (consequência da mudança aprovada). Original: `.steps li::before` "01/02/03" exposto ao leitor de tela → `content: "0" counter(s) / ""`. Secundários: `@media print` para `.js .reveal`; kicker `.head p` sobrescreve `.kicker` (MUDANÇA VISUAL — decisão do usuário) |
| D-contato-rodape | #contato (dl), footer | **pass** | r2 (crítico novo) | PASS: axe 0 (definition-list/dlitem ok), AX tree 3 pares dt/dd, geometria idêntica 320–1440, links intactos. Nota: diff 24px em y=654 (375, demo-title do hero) atribuído a ruído — reconferir na integração. Histórico: axe agora 0; pixel diff 0 vs base0. Original: axe definition-list/dlitem: dl>div>(span.ico + div>dt+dd); manter dl, mover .ico para dentro do dt. Secundário: 2.4.11 foco sob header (precisa `html{scroll-padding-top}` → A-global) |
| Integração | página completa 375/1440 | pending | — | — |

## Métrica automática
- r1 (após D): Lighthouse mobile A11y 100 · BP 100 · SEO 100 (Perf 84); desktop 100/100/100 (Perf 98). axe 0 serious/critical. **Métrica automática PASS** — daqui em diante o veredito depende dos checklists manuais.
- r2 (após A+B r2): Lighthouse mobile A11y 100 · BP 100 · SEO 100 (Perf 86); desktop 100/100/100 (Perf 100). axe 0 em qualquer impacto. Console limpo.
