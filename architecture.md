# Arquitetura e direção visual — TitaniumVonixx

## Produto e arquitetura

Vitrine responsiva de estética automotiva executada no navegador, sem backend, sem conta de pagamento e sem banco externo. HTML semântico, Tailwind CSS via CDN para utilitários e CSS próprio para identidade, JavaScript em módulos ES, `localStorage` para catálogo/estoque/carrinho/configuração Pix/pedidos pendentes e contas/sessão locais de clientes, e servidor estático Python para Preview. A autenticação de clientes é demonstrativa: senha manual derivada em hash PBKDF2 com salt; botões sociais apenas simulam retorno de nome/e-mail e não contatam provedores nem autenticam de forma segura. As únicas chamadas externas da interface são imagens placeholder `placehold.co`, a API QR indicada no briefing para desenhar o QR do Pix e os links explícitos de WhatsApp/Instagram. Catálogo exportável/importável como JSON.

Estrutura: `index.html`; `styles.css`; `src/core.mjs` com regras puras de catálogo, valores, pedido e BR Code; `src/accounts.mjs` com normalização e hash/verificação de senha locais; `src/app.mjs` com estado e interações; `tests/core.test.mjs` e `tests/accounts.test.mjs` com testes automatizados; `manus-routes.json`; `assets/logo.png` com o logo fornecido, copiado sem edição; `requirements.md` com escopo e limitações.

O Pix dinâmico é montado localmente no navegador com valor final e CRC16, a partir da chave, nome e cidade definidos no painel. Os dados de recebedor são vazios inicialmente, portanto o lojista deve preenchê-los antes de gerar um código válido. A imagem do QR é solicitada ao endpoint QRServer descrito no briefing. O painel compara localmente a senha digitada com um hash SHA-256 e abre pelo parâmetro `tvx_painel=8526`; como código, hash e parâmetro são entregues ao navegador, isso é apenas uma barreira visual, não autenticação segura. A conta de cliente também é local, não verificada e não sincronizada; os hashes de senha em `localStorage` não transformam o navegador em uma autoridade de autenticação. A tela de cartão é uma simulação local, sem adquirente, transmissão, armazenamento ou cobrança, e nunca deve afirmar aprovação de pagamento real.

O estoque numérico tem default 10 para produtos antigos/importados sem `stockQty`; a disponibilidade pública depende de `inStock` e saldo positivo, sem divulgar a quantidade. Pedidos do fluxo Pix ou WhatsApp ficam no armazenamento local e permanecem “Aguardando Pagamento” até ação manual do Admin. A confirmação desconta itens uma única vez pelo estado do pedido e limita saldos a zero; cancelamento não altera estoque. Como clientes e lojista não compartilham o `localStorage` entre dispositivos, essa lista não recebe automaticamente os pedidos feitos em outros navegadores e não verifica pagamentos Pix/WhatsApp. O fluxo é demonstrativo local, não uma operação comercial sincronizada.

## Alternativas visuais consideradas

- Oficina editorial premium, com azul-marinho e ciano técnico: 0,04.
- Branco clínico de catálogo farmacêutico: 0,07.
- Garagem retrô com grafite e amarelo industrial: 0,08.

Escolha: oficina editorial premium. As probabilidades são deliberadamente baixas, nas caudas, conforme orientação de design do projeto.

## Design

**Design Movement:** editorial automotivo contemporâneo, inspirado em boxes de detalhamento premium e superfícies de pintura vitrificada.

**Core Principles:** contraste forte entre vitrine clara e chamadas escuras; informação de produto fácil de escanear; compra direta com estado visível; tratamento mobile-first.

**Color Philosophy:** azul profundo (`#0369a1`) comunica domínio técnico; azul vivo (`#0284c7`) e ciano (`#06b6d4`) sugerem brilho e água; branco e cinza-gelo dão a sensação de superfície limpa; marinho (`#0f172a`) ancora legibilidade; verde (`#16a34a`) fica reservado para WhatsApp.

**Layout Paradigm:** cabeçalho compacto fixo, hero editorial assimétrico, faixa horizontal de marcas, filtros como trilho de chips rolável, catálogo em cards responsivos, carrinho como drawer lateral e administração/checkout em modais concentrados.

**Signature Elements:** filete ciano que imita reflexo de verniz; selo circular de detalhe automotivo no hero; etiquetas compactas de marca e categoria.

**Interaction Philosophy:** ações com rótulos explícitos; feedback imediato para adicionar/remover; busca e filtros sem recarregar; modais fecham pelo botão, Escape e backdrop; carrinho e produtos persistem localmente.

**Animation:** transições curtas de cor e elevação (150–220 ms), entrada suave de drawer/modal e hover discreto; respeitar `prefers-reduced-motion`.

**Typography System:** pilha de sistema sem dependência de fontes externas; títulos em sans-serif com pesos fortes e espaçamento compacto; corpo confortável e números/preços de alto contraste.

**Brand Essence:** itens de detalhamento profissional para quem cuida da aparência e proteção do carro; técnica, brilho, praticidade. Personalidade: precisa, confiável e direta.

**Brand Voice:** títulos objetivos, com foco em resultado e produto; microcopy simples e sem promessa de prazo/estoque não informada. Exemplos: “Cuidado profissional, brilho que aparece.” e “Escolha seus produtos e combine a entrega pelo WhatsApp.”

**Wordmark & Logo:** exibir o arquivo original fornecido junto ao nome em texto HTML; não recortar, redesenhar, vetorializar ou alterar a marca original.

**Signature Brand Color:** azul profundo automotivo `#0369a1`.
