---
type: Project
description: "Fase: Entrega 3 no ar desde 06/08 (lightbox + depoimentos), revisão geral final concluída em 17/08 | Entrega 2: vídeo do cliente chegou 17/12 com placa "M&J CANDIDO'S" — decidido renomear o perfil GBP pra "M&J Candido's" e pedir vídeo novo | $800 recebidos até 22/08 (meses 1-4)"
tags: [institucional-company, status]
updated: 2026-12-28
---

# Status — institucional-company

---

## Estado Atual

**Fase:** Entrega 3 **no ar desde 06/08** — lightbox na galeria e seção de depoimentos (oculta até ter conteúdo). Entrega 2 segue **travada desde 20/07** no único item que depende do cliente (vídeo de verificação do GBP); prazo de 31/07 estourado por inação dele

**Site em produção:** https://mjmasonryma.com (HTTPS via Let's Encrypt, GH Pages) *(sem remote — só na máquina Windows)*
**Repositório:** https://github.com/edilsonribeiro/mjmasonry-site
**Plano de sprint:** [[sprint-entrega-1]]

---

## Modelo V2 ($1.000 em 6 meses)

| # | Mês | Entrega / Serviço | Valor | Status |
|:-:|-----|-------------------|:-----:|:------:|
| 1 | Mês 1 | Entrega 1 — Site no ar | $200 | ✅ Concluída — pago **2026-05-13**, site no ar em mjmasonryma.com (2026-06-08) |
| 2 | Mês 2 | Entrega 2 — SEO + Google Business | $200 | ⚠️ Travada no cliente — **pago (confirmado 2026-06-17)**, técnico 100% pronto, falta só a verificação do GBP |
| 3 | Mês 3 | Entrega 3 — Galeria + Testimonials | $200 | ✅ **Pago em 2026-07-29** — no ar desde 06/08, ainda não anunciada oficialmente ao cliente; falta só os depoimentos do cliente — ver [[sprint-entrega-3]]. ⚠️ Cobrado antes do previsto (regra original era não cobrar antes de fechar a Entrega 2 — ver nota abaixo) |
| 4 | Mês 4 | Manutenção — mês 1 | $200 (proposta previa $134) | ✅ Pago em **2026-08-22** |
| 5 | Mês 5 | Manutenção — mês 2 | **$100 (recalculado)** | 🔒 Pendente |
| 6 | Mês 6 | Manutenção — mês 3 | **$100 (recalculado)** | 🔒 Pendente |

> ⚠️ **Nota sobre valores:** recebido até agora = **$800** (4× $200 em 2026-05-13, 2026-06-17, 2026-07-29, 2026-08-22). A proposta original ([[proposta-cliente-v2]]) previa $200/$200/$200 nos meses 1–3 e depois $134/$133/$133 na manutenção (total $1.000). O 4º pagamento veio em $200 fixo, não $134 — **$66 a mais que o previsto**. Recalculando pra manter o contrato fechado em $1.000: restam $1.000 − $800 = **$200** pros meses 5 e 6, divididos igualmente em **$100 cada** (em vez de $133/$133). Se o total de $1.000 não for pra ficar fixo — por exemplo, se o cliente pagou $200 no mês 4 como valor novo combinado, não por engano — os meses 5–6 voltam a ser $133 cada e o contrato passa a somar $1.066. **Confirmar qual dos dois cenários é o real antes de cobrar os meses 5 e 6.**

---

## Entrega 2 — SEO + Google Business (em execução)

**Início:** Mês 2 pago (confirmado 2026-06-17). Escopo conforme [[proposta-cliente-v2]].
**Plano de sprint:** [[sprint-entrega-2]] — deadline 2026-07-31, caminho crítico = Google Business Profile (conta Google do cliente + verificação)

### Itens carregados da Entrega 1 (verificar/fechar)

- [x] **Confirmar email destinatário do Formspree** ✅ (2026-07-02) — cliente verificou `mj_candidos@outlook.com` e o Target do action Email no Workflow do form foi trocado. **Leads agora chegam direto no email do cliente.** ⚠️ Email correto é **outlook.com** — o `hotmail.com` anotado em maio estava errado
- [x] **Corrigir email no código do site** ✅ (2026-07-02) — `src/data/contact.ts` corrigido pra `mj_candidos@outlook.com` (commit `de78cb5`), deploy verificado em produção
- [x] **Teste end-to-end** ✅ **VALIDADO** (2026-07-02) — lead de teste enviado via form em produção (CAPTCHA ok, Inbox do Formspree, notificação disparada) e **cliente confirmou recebimento no Outlook**. Circuito de leads 100% funcional: site → Formspree → `mj_candidos@outlook.com`
- Nota: única submission em spam (11/06) era solicitação de SEO — spam real, nenhum lead perdido. Formshield funcionando
- [x] **Tagline** ✅ (confirmada 2026-08-17) — cliente escolheu "Built by Family. Built to Last." (opção 1), já era o default, nada mudou no código
- [x] **Teste mobile real** ✅ (2026-08-05) — iPhone + Android físicos, funcionou

### ✅ Concluído em 2026-07-02 (dia 1 do sprint — commit `c1d6c3f`, verificado em produção)

- WebP com fallback JPG via componente `Pic.astro` (galeria 2.4MB → 1.1MB)
- Hero com preload + eager + fetchpriority (LCP)
- Title + meta description únicos por página (keywords locais)
- Open Graph + Twitter Card + canonical
- JSON-LD `HomeAndConstructionBusiness` em todas as páginas
- `sitemap.xml` (manual, 5 páginas) + `robots.txt`
- Página 404 custom
- ~2.6MB de assets órfãos removidos

### ✅ Concluído em 2026-07-13 (commit `c048bf0`, verificado em produção)

- **Console errors** — 5 páginas em produção 100% limpas (0 erros, 0 warnings)
- **JSON-LD validado no Rich Results Test** — LocalBusiness ✅ + Organization ✅; únicos avisos são `postalCode`/`streetAddress` ausentes (opcionais, intencionais — service-area business)
- **PageSpeed mobile ≥ 90 nas 5 páginas** ✅ — pós-fixes (Perf/A11y/BP/SEO): Home **100**/95/100/100 · About **95**/95/100/100 · Services **98**/95/100/100 · Gallery **99**/100/100/100 · Contact **100**/100/100/100
- **Google Search Console configurado** ✅ — propriedade verificada (arquivo `google0d9869d7d4e894d7.html` no repo, **não remover**), sitemap submetido, indexação solicitada das 5 páginas (Home/About/Services já indexadas; Gallery/Contact na fila)
- **Conteúdo do GBP preparado** — [[gbp-perfil]] com categoria, descrição, serviços, área e passo a passo do cadastro
- **Fixes de performance** (PSI mobile home estava 89/95/100/100, ofensor = render-blocking):
  - Fontes self-hosted (Inter variável + Poppins woff2, subset latin) em `public/fonts/` — elimina o CSS bloqueante do fonts.googleapis.com (~750ms)
  - `inlineStylesheets: 'always'` no Astro — CSS inline, zero stylesheet externo
  - Logos quantizados: ícone header 91KB → 6KB (redimensionado pra 2x do display), logo full 119KB → 29KB (RMS diff < 5, imperceptível)

### ✅ Concluído em 2026-07-20

- **Conta Google do negócio criada** (login `mj_candidos@outlook.com`; senha no gerenciador — repassar por canal seguro; recovery = telefone do cliente)
- **A11y 100 nas 5 páginas** — fix de contraste (token `gold-dark` #856A1D nos eyebrows sobre fundo claro + navy sólido no CTA dourado), commits `750c6b8`/`c58bd9f`. PSI mobile: Home 100/100/100/100 · About 96/100/100/100 · Services 100/100/100/100
- **GBP criado e preenchido** ✅ — M & J Masonry, categoria Pedreiro (Masonry contractor), service area 13 cidades South Shore, tel + site + chat SMS, **10 serviços** (3 presets + 7 custom em inglês) e **descrição** cadastrados. **Verificação adiada** ("Confirmar depois"): pede endereço de correspondência do cliente (privado). Perfil "não visível publicamente" até verificar. Faltam fotos (upload manual) e horário

### ✅ Fechamento de 2026-07-20 (fim do dia)

- **Mensagens 1 e 2 ENVIADAS** ao cliente (PT-BR, tom natural, passo a passo autossuficiente testado no browser). Senha da conta por canal seguro
- **Endereço do cliente obtido** (recibo Namecheap): 240 Concord St #3, Rockland, MA 02370 — incluído na Mensagem 2 (o fluxo de verificação não persiste endereço se abandonado)
- **SEO 100% fechado**: 5/5 páginas indexadas (Gallery/Contact confirmadas), sitemap "Processado" (5 págs), Rich Results limpo, **7 cliques orgânicos na 1ª semana**
- **Formspree checado**: nenhum lead real ainda (2 testes + 3 spams filtrados); notificações vão pro outlook do cliente
- **Mensagem 3 (entrega oficial) redigida** — enviar quando a verificação aprovar, com prints

### ✅ Concluído em 2026-08-24/25

- **Cliente mandou 2 vídeos pelo WhatsApp** — não eram o vídeo de verificação pedido (arredores + nome + equipamento), e sim clipes soltos: um de uma rua qualquer (sem uso), outro do adesivo da caminhonete "M&J Candido's" com telefone. Cliente não tinha entendido o pedido.
- **1 dos 2 vídeos (adesivo da caminhonete) subido como mídia do perfil GBP** — status "Pendente" (moderação automática do Google).
- **Verificação do GBP concluída por SMS**, não por vídeo — mais simples e o cliente topou na hora. Endereço de correspondência confirmado com o cliente (240 Concord St #3, Rockland, MA 02370 — bate com o que já estava anotado, fonte Namecheap) e submetido como endereço privado (service area business, não publicado). Código de 6 dígitos enviado pro (857) 251-7967, aceito pelo cliente. Google agora está "processando a verificação" — **prazo informado: até 5 dias**.
- Perfil ainda **não aparece publicamente** (testado: busca direta pelo nome, pelo telefone e no Google Maps — nada ainda). Normal enquanto a verificação está em análise.

### ⚠️ Checado em 2026-09-12 — verificação por SMS NÃO foi aprovada

23 dias depois (bem além do prazo de "até 5 dias" informado em 25/08), o painel resetou pro
estado inicial: voltou a pedir "Faça a verificação" do zero, sem nenhuma explicação do motivo
da rejeição (comportamento comum do Google — falha silenciosa). Confirmado também por busca
direta ("M & J Masonry Rockland MA") e no Google Maps: **perfil não aparece em lugar nenhum**,
só concorrentes. O vídeo do adesivo continua "Pendente" (dependia da verificação aprovar).

**Decisão:** tentar o método de vídeo agora (o planejado originalmente), já que SMS já foi tentado
e falhou uma vez sem explicação. Refeito o cadastro do endereço de correspondência (mesmo endereço)
e cheguei na tela de instruções do vídeo — dessa vez **só a opção de vídeo apareceu** (SMS sumiu da
lista de métodos, possivelmente "queimado" pela tentativa anterior).

**Requisitos exatos do vídeo** (Google exige tudo em UMA gravação contínua, sem cortes):
1. Mostrar a área ao redor — placas da rua ou empresas vizinhas (precisa bater com a área de
   cobertura informada no cadastro)
2. Mostrar o nome da empresa impresso no cartão de visita, na licença ou no veículo — precisa
   ser **exatamente** "M & J Masonry" (o nome cadastrado)
3. Mostrar equipamentos comerciais, sistema de agendamento, ou abrir um veículo com a marca —
   confirma autorização pra representar a empresa

Não enviei nada — saí da tela sem submeter, esperando o cliente gravar.

### 📹 2026-12-17 — vídeo do cliente chegou, não serve; decidido mudar o nome do perfil

José Renato mandou o vídeo pelo WhatsApp (17/12 18:01). Gravação contínua, mas **só 6,7 s**.
Mostra placa impressa **"M&J CANDIDO'S – Landscape & Hardscape"** + 857-251-7967, serra Stihl,
carrinho de mão, lâmina de neve, caminhonete sem marca e a casa/rua de relance (sem placa de rua).
Não atende o requisito 2: o perfil está cadastrado como "M & J Masonry" e não existe nada impresso
com esse nome.

Às 18:10 ele mandou mais 2 vídeos (mesma gravação, 7,8 s, um em qualidade maior): começa na rua
(sem placa de rua), passa pela casa e termina na placa "M&J CANDIDO'S" + ferramentas. Melhor que o
primeiro, mas curto e sem abrir a caminhonete. Mensagem pedindo o vídeo novo de 20–30 s enviada
pelo WhatsApp em 18/12 20:40. Vídeos guardados em `~/Projetos/mjmasonry-gbp-video/`.

**Decisão do Ed (17/12):** renomear o perfil GBP para **"M&J Candido's"** (exatamente como na placa
e no adesivo da caminhonete) em vez de pedir material impresso com "M & J Masonry". Site e domínio
(`mjmasonryma.com`) continuam como estão.

### 🔜 Próximos passos (aguardando o cliente, depois o Google)

0. ~~Renomear o perfil~~ ✅ **feito em 18/12** — nome agora `M&J Candido's` (salvo pelo painel "minha
   empresa" na busca do Google, conta `mj_candidos@outlook.com`; aceito sem análise extra, ainda
   "não visível publicamente"). Descrição também trocada em 18/12
   ("M&J Candido's is a family-owned masonry…", resto igual)
**2026-12-23 — tentativa de enviar o vídeo de 17/12:** reinformei o endereço de correspondência
(240 Concord St #3, Rockland, MA 02370) e o único método oferecido é vídeo. Mas o fluxo **não aceita
upload**: só tem "Comece a gravar" (gravação ao vivo pela câmera, dentro do próprio fluxo do Google),
com o aviso **"Não envie vídeos pré-gravados"** e a recomendação de **1 a 2 minutos**. Parei antes de
gravar — os vídeos do WhatsApp não servem por esse caminho.

**2026-12-23, 2ª tentativa:** cliquei em "Comece a gravar" no computador. Não abre câmera nem upload:
aparece um **QR code** ("Conclua a verificação por vídeo no seu dispositivo móvel"), a ser lido num
celular logado em `mj_candidos@outlook.com`. Nada foi enviado. O endereço de correspondência não fica
salvo entre as visitas: precisa ser digitado de novo.

**2026-12-24:** mensagem enviada ao José Renato (WhatsApp, 12:00) corrigindo a do dia 18: não mandar
vídeo pronto, gravar numa chamada com o Ed lendo o QR code. Aguardando ele marcar dia e hora. Dos
vídeos de 17/12 foram seis arquivos (três gravações em duplicata, até 8,5 s); nenhum mostra placa de
rua nem a caminhonete sendo aberta.

José Renato respondeu no mesmo dia (16:18): entendeu e vai avisar o dia em que pode.

**2026-12-28:** nome trocado também no site, de "M & J Masonry" para "M&J Candido's" (textos, títulos,
descrições, JSON-LD, assunto do e-mail do formulário). Domínio mantido. **Logo** refeito com
o mesmo símbolo e o nome novo (opção 2, escolhida pelo Ed): `logo-mj.webp` (Home/About), `logo-mj-dark.webp`
(rodapé) e `logo-mj.png` (dados estruturados). Falta mostrar ao José Renato.

1. **Cliente grava AO VIVO no celular dele** (1–2 min, sem cortes), logado em `mj_candidos@outlook.com`:
   rua/placa da rua → placa "M&J CANDIDO'S" → ferramentas → abrir a caminhonete. O caminho exato das
   telas no celular ainda não foi conferido
2. Fazer login em business.google.com (`mj_candidos@outlook.com`) → Fazer verificação → reinformar o
   endereço de correspondência (240 Concord St #3, Rockland, MA 02370) → enviar o vídeo
3. Verificação aprovada → **fotos** (upload manual das 8 da galeria + logo) + **horário de funcionamento** no perfil
4. Confirmar perfil no ar (`site:` e buscas "masonry Rockland MA") → **enviar Mensagem 3 com prints** → ENTREGA

**Detalhes de infra pra lembrar:** a máquina Mint **tem** Node v24 + npm 11 (a nota antiga de que não tinha estava errada) — dá pra rodar `npm run build`, `astro preview` e Lighthouse local. Sitemap é manual: se criar página nova, atualizar `public/sitemap.xml` na mão. Se o deploy do Pages falhar com "deployment_failed" transiente, re-disparar com `gh workflow run "Deploy to GitHub Pages"`.

---

## Entrega 3 — Galeria + Depoimentos (antecipada, construída em 2026-08-05)

Plano detalhado: [[sprint-entrega-3]]. Feita fora de ordem porque a Entrega 2 está parada há duas semanas esperando o cliente, e nada da Entrega 3 depende do GBP.

⚠️ **Construída, não entregue formalmente ao cliente** (sem Mensagem 3/anúncio). A regra original era não cobrar o Mês 3 antes de fechar a Entrega 2, mas o Mês 3 **foi cobrado e pago em 2026-07-29** mesmo com a Entrega 2 ainda travada no GBP — regra não seguida na prática, registrado aqui pra não perder o histórico.

✅ **NO AR desde 2026-08-06** — PR #1 mergeada, `master` em `afe8ebf`, deploy verde. Validado direto em `mjmasonryma.com`: **29/29 checagens** e **Lighthouse mobile 100/100/100/100** em Home, About, Gallery e Contact (Services 98 em performance — variação de rodada, o A/B pré-deploy não acusou regressão).

**Entregue** (commit `881781c`):
- **Lightbox** na galeria (8 fotos) e no preview da Home (4) — `<dialog>` nativo, sem dependência de JS, 1,7 KB inline e nenhuma requisição extra. Teclado, swipe, prev/next, contador, legenda, preload dos vizinhos, WebP com fallback
- **Seção de depoimentos** na Home — pronta e **oculta enquanto não houver depoimento real**; basta preencher `src/data/testimonials.ts` depois. Sem JSON-LD de review de propósito (review auto-publicada não é elegível a estrela no Google)
- **Validação:** 29 checagens headless passando, A/B de performance sem regressão (Home 99 antes e depois), A11y/BP/SEO 100 nas 5 páginas

**Teste em aparelho físico:** ✅ feito em 2026-08-05, funcionou — fecha um item que arrastava desde a Entrega 1.

**Falta:** depoimentos reais do cliente (a seção está no ar, invisível, esperando o conteúdo).

### ✅ Concluído em 2026-08-17

- **Revisão geral final** — checkout local sincronizado com `origin/master` (estava 2 commits atrás, faltava todo o código do Lightbox/Testimonials); build de produção limpo, conteúdo das 5 páginas revisado (sem typo/placeholder), meta/JSON-LD conferidos
- **`sitemap.xml` corrigido** — `lastmod` de Home e Gallery estava parado em 02/07; atualizado pra 06/08 (data real do deploy da Entrega 3), commit `96bbfcc`
- **Tagline confirmada com o cliente** — "Built by Family. Built to Last." (opção 1), já é a que está no código, nada a mudar
- **Data de nascimento também já recebida** do cliente (uso interno, conta Google)
- **Mais um contato feito com o cliente** — follow-up cobrando o vídeo de verificação do GBP (sem resposta desde a Mensagem 2, 2026-07-20) e pedindo os 2-3 depoimentos da Entrega 3
- Observação levantada, não corrigida (decisão do dono do projeto): a Home mostra selo "5★ Customer Rated" sem nenhum review público existir ainda — vale reconsiderar quando os depoimentos reais entrarem

---

## Entrega 1 — concluída ✅ (site no ar em 2026-06-08)

### ✅ Concluído

**Infraestrutura:**
- [x] Repo público `mjmasonry-site` no GitHub
- [x] Workflow GH Actions de deploy automático (push em master → deploy ~30s)
- [x] **Domínio próprio `mjmasonryma.com` no ar com HTTPS** — cliente comprou o domínio, CNAME + DNS configurados, `SITE_URL`/`BASE_PATH=/` setados como repo vars, workflow ajustado (commit `65e1e83`, 2026-06-08)
- [x] Fotos reais do cliente na galeria (8 fotos) + galeria por categoria + fotos nos service cards (commit `d5174f1`, 2026-05-25)
- [x] Favicon com logo do cliente (commit `c1def83`, 2026-05-25)

**Funcionalidade:**
- [x] 5 páginas Astro (Home, About, Services, Gallery, Contact)
- [x] Formulário Free Estimate integrado com Formspree (Form ID `xnjrqadr`, secret no GH Actions)
- [x] Botões Call + Text (SMS) + WhatsApp + Email + Location em design uniforme
- [x] 8 ícones SVG custom themed (substituindo emojis)
- [x] Menu mobile hambúrguer funcional
- [x] Header responsivo (tagline e CTA escondidos em viewport médio)
- [x] Logo do cliente aplicada (full no footer, icon-only no header)
- [x] Imagem placeholder do "Who We Are" trocada pelo logo (Home + About)

**Código:**
- [x] Dados de contato centralizados em `src/data/contact.ts`
- [x] Componente `ServiceIcon.astro` com 8 SVGs
- [x] Data centralizada em `src/data/services.ts`
- [x] Helper `link()` em `src/lib/url.ts` (sub-path GH Pages + custom domain sem mudança de código)

**Dados do cliente confirmados:**
- [x] Telefone `(857) 251-7967` confirmado
- [x] WhatsApp ativo nesse número
- [x] Email do cliente — ⚠️ o correto é `mj_candidos@outlook.com` (confirmado 2026-07-02); a "correção" pra `hotmail.com` de maio estava errada
- [x] Logo PNG (otimizado de 9.6MB → 119KB full + 91KB icon)

**Testes:**
- [x] Build sem erros
- [x] Layout desktop testado
- [x] Layout mobile testado (DevTools device mode)
- [x] Mobile menu toggle funcionando
- [x] Form action apontando pro Formspree correto
- [x] HTML servido com classes responsivas corretas

### Itens que ficaram em aberto (migrados pra seção Entrega 2 acima)

Confirmação do email no Formspree, teste end-to-end de lead, tagline definitiva e teste em dispositivos reais.

---

## Links

- [[sprint-entrega-3]] — Plano da Entrega 3 (Galeria + Depoimentos) — **construída, aguardando fechar a Entrega 2**
- [[sprint-entrega-2]] — Plano da Entrega 2 (SEO + Google Business) — **vigente, travada no cliente**
- [[sprint-entrega-1]] — Plano da Entrega 1 (concluída)
- [[orcamento-v2]] — Orçamento V2 (vigente)
- [[proposta-cliente-v2]] — Proposta enviada ao cliente
- [[demandas-dev]] — Tarefas técnicas detalhadas
- [[demandas-cliente]] — Pendências do cliente
- [[../../../Todo/Coletar dados cliente — site M & J Masonry|Tarefa: Coletar dados cliente]]
- Repositórios: `~/Projetos/mjmasonry-site` (produção) | `mjmasonry` (protótipos antigos) *(não clonado nesta máquina — [GitHub](https://github.com/edilsonribeiro/mjmasonry-site))*
