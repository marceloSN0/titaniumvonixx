# Requisitos — TitaniumVonixx

## Objetivo e tecnologia

Criar e-commerce vitrine responsivo em HTML5, Tailwind CSS e JavaScript puro, sem backend pesado e sem banco de dados externo. Os produtos e dados locais persistem em `localStorage`. Não fazer pesquisa na internet nem gerar imagens por IA. Usar placeholders limpos e ícones SVG leves. Usar o logo enviado exatamente como fornecido, sem modificar marca ou nome.

## Identidade

Nome: TitaniumVonixx. Marcas: Vonixx, Vintex, Razux e Zacs. Paleta: azul profundo `#0369a1`, azul `#0284c7`, branco `#ffffff`, cinza gelo `#f8fafc`, ciano `#06b6d4`, verde WhatsApp `#16a34a`, marinho `#0f172a`.

## Loja

- Cabeçalho fixo com logo, busca por produto/marca, contador de carrinho e acesso à conta do cliente junto do carrinho. Não mostrar opção Admin aos clientes; o modal de senha só abre automaticamente com o parâmetro `?tvx_painel=8526`.
- Hero com o título “Brilho e Proteção Profissional para o Seu Carro”, subtítulo das quatro marcas e âncora para catálogo.
- Filtros: Todos, Vonixx, Vintex, Razux, Zacs, Lavagem, Ceras e Proteção, Limpeza Interna, Pneus e Plásticos.
- Primeiro acesso: exatamente os seis produtos abaixo. Busca/filtros, cards com descrição, imagem placeholder, preço em reais, adicionar ao carrinho e compra direta por WhatsApp.
  1. V-Floc Vonixx 500ml — Vonixx • Lavagem — R$ 34,90 — Lava-autos super concentrado de pH neutro com alto poder de lubrificação e brilho.
  2. Blend Ceramic & Carnauba Spray Wax 500ml — Vonixx • Ceras e Proteção — R$ 59,90 — Cera híbrida de SiO2 e carnaúba tipo 1 que promove hidrorrepelência e brilho quente.
  3. Sintra Fast 500ml — Vonixx • Limpeza Interna — R$ 29,90 — Limpador bactericida flotador universal de pH balanceado para painéis, bancos e carpetes.
  4. Delet Limpador de Pneus e Borrachas 500ml — Vintex • Pneus e Plásticos — R$ 39,90 — Limpador de alta performance desenvolvido para remoção de sujeira severa em pneus e borrachas.
  5. Makker Restaurador de Plásticos 500ml — Razux • Pneus e Plásticos — R$ 44,90 — Renovador e condicionador de plásticos externos que devolve o aspecto original sem engordurar.
  6. Higicouro Limpador de Couro 500ml — Zacs • Limpeza Interna — R$ 36,90 — Limpador de couro desenvolvido para remover impurezas e renovar sem ressecar o material.
- Placeholder de produto deve usar nome do item e identidade azul/ciano, sem gerar imagens. Produtos têm `inStock` e `stockQty` (quantidade inteira não negativa, padrão 10 inclusive em registros JSON antigos); a vitrine mostra somente “Em estoque” ou “Esgotado”, sem exibir a quantidade, e bloqueia compra/carrinho quando o sinalizador é falso ou o saldo chega a zero. O Admin edita ambos e preserva-os no JSON; inclui reposição rápida por soma.

## Administração

Senha local verificada no navegador por SHA-256; o hash inicial é `76734da4ddb4a2d0321ff3d6765f2c95abcab3a9fb0468757f12696d5eb5908a`. O modal abre automaticamente com `?tvx_painel=8526`, sem botão Admin visível. Como não há servidor, hash e parâmetro ficam expostos no cliente e não oferecem autenticação segura de produção. Administrador pode criar, editar, excluir e restaurar produtos; manter `inStock`/`stockQty` e somar reposição; confirmar pagamentos ou cancelar pedidos pendentes; manter dados Pix; exportar/importar JSON de produtos validado.

Pedidos iniciados por WhatsApp ou Pix são gravados como “Aguardando Pagamento”; somente a confirmação manual no Admin baixa as quantidades, atualiza `inStock` e impede estoque negativo. Cancelar mantém o saldo. Pedidos e inventário ficam apenas no `localStorage` deste navegador, sem sincronização entre clientes e dispositivos e sem confirmação bancária automática.

## Carrinho, recebimento e checkout

- Drawer com quantidade editável, remoção, subtotal/total e abas lado a lado para **Entrega** e **Retirada na Loja**; a aba de entrega é a seleção inicial.
- Entrega: exigir endereço com rua, número, bairro e referência; permitir seleção de frete logo abaixo do endereço: bairro próximo até 20 km custa R$ 0,50 fixos; acima de 20 km custa R$ 1,00 por km somente ida. Distância opcional acima de 20 km calcula o valor; se não informada, avisar “Frete a confirmar pelo WhatsApp (R$ 1,00/km)” sem somar valor estimado. O frete integra o total do carrinho, checkout e Pix e aparece no WhatsApp. Oferecer localização via GPS, complementando o endereço e gerando link direto `https://www.google.com/maps?q=LATITUDE,LONGITUDE`. Se o endereço for digitado, gerar link de busca `https://www.google.com/maps/search/?api=1&query=...`. Exibir campo opcional “Observação para a entrega”. Se a permissão GPS for negada, orientar a digitação manual.
- Retirada: frete grátis (R$ 0,00); mostrar “Av. Bernardo Manuel 10371 loja B”, “Seg à sexta: 8h às 18h | Sábado: 8h às 15h” e link `https://www.google.com/maps/search/?api=1&query=Av.+Bernardo+Manuel+10371+loja+B`.
- WhatsApp abre `https://wa.me/5585997820540` com produtos, quantidades, total, modalidade (“Entrega” ou “Retirada na Loja”), endereço e link Maps aplicável, além da observação de entrega.
- Checkout local recebe nome, exibe e confirma detalhes do recebimento/observação e permite escolher Pix ou cartão.
- Pix: gerar BR Code EMV com chave aleatória, recebedor, cidade, valor exato, CRC16 JS; criar QR via `https://api.qrserver.com/v1/create-qr-code/?size=220x220&data=` mais valor codificado; exibir recebedor, total, código copiável e botão de contato WhatsApp para comprovante. Os campos de recebedor vêm vazios até configuração administrativa; não afirmar que está pronto enquanto faltarem dados.
- Cartão: formulário demonstrativo visual de número, titular, validade, CVV e parcelas de 1x–6x; sem gateway, backend, transmissão, armazenamento ou cobrança. Avisar claramente para não usar dados reais; tela de confirmação deve ser chamada de simulação, nunca aprovação real.

## Cadastro e login de clientes

- Mostrar “Entrar / Cadastrar” ao lado do carrinho; em sessão local ativa, mostrar “Olá, [Primeiro Nome]” com opções “Meus Dados” e “Sair”.
- Permitir login por e-mail e senha e cadastro manual com nome completo, telefone/WhatsApp, e-mail, senha e endereço padrão de entrega (rua, número, bairro, cidade/referência). Validar os usuários mantidos no `localStorage`.
- Disponibilizar os botões Google, Microsoft e Apple com ícones SVG; como não há backend/OAuth, cada botão solicita apenas nome e e-mail e cria/abre uma conta simulada neste navegador.
- Armazenar contas e sessão somente no navegador. Senhas manuais são derivadas em hash PBKDF2 com salt; o fluxo não representa autenticação segura ou sincronizada entre dispositivos.
- Após login, preencher o endereço padrão na aba Entrega e o nome do cliente no checkout Pix/Cartão. “Meus Dados” permite atualizar o perfil e o endereço padrão.

## Rodapé e contatos

TitaniumVonixx; marcas Vonixx • Vintex • Razux • Zacs; Av. Bernardo Manuel 10371 loja B; Seg à sexta: 8h às 18h | Sábado: 8h às 15h; WhatsApp (85) 99782-0540 em `https://wa.me/5585997820540`; Instagram @titaniumvonixx com o link fornecido. Selo explicando Pix/checkout demonstrativo, entrega por motoboy ou retirada e botão WhatsApp flutuante.

## Limites de entrega

A página é local/estática. O `localStorage` existe apenas no navegador e pode ser apagado pelo usuário. Pedidos iniciados nos navegadores dos clientes não são enviados ao navegador do lojista; esta lista local serve apenas ao mesmo navegador/origem e não é prova de pagamento. Contas de clientes são uma simulação local, sem autenticação real, verificação de e-mail, sincronização ou recuperação de senha; hashes locais não protegem contra alteração do navegador. O hash e o parâmetro de Admin podem ser vistos no código. Pix depende de configuração da loja e deve ser conferido no aplicativo bancário antes da confirmação manual. Cartão não é processado.
