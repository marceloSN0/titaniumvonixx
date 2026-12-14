# TitaniumVonixx

Vitrine estática para produtos de estética automotiva. Arquitetura e escopo completo: [architecture.md](./architecture.md) e [requirements.md](./requirements.md).

## Preview local

Com Python 3 instalado, rode `python3 -m http.server 3000 --bind 0.0.0.0` na pasta raiz e abra a porta 3000. O site também pode ser servido por qualquer servidor de arquivos estáticos. As rotas da aplicação estão em `manus-routes.json`.

## Administração e limites

O modal de administração abre pelo endereço com o parâmetro `?tvx_painel=8526`; a senha é verificada no navegador por comparação SHA-256 com `ADMIN_PASSWORD_HASH` em `src/app.mjs`. O Admin permite editar `stockQty`, somar reposição, ver pedidos pendentes e só baixar o estoque após confirmação manual. Produtos, carrinho, Pix e pedidos ficam no `localStorage`: pedidos feitos em outros navegadores/dispositivos não são sincronizados e nenhum pagamento é verificado automaticamente. Como o app é apenas frontend, o parâmetro e o hash ficam acessíveis no navegador e não constituem autenticação segura de produção. Preencha a chave, nome e cidade Pix no painel e confirme os recebimentos diretamente no banco. O cartão é apenas uma demonstração local e não processa pagamentos. O logo enviado está em `assets/logo.png` e foi copiado sem alterações.

## Testes

Execute `node --test tests/core.test.mjs` para verificar filtros, normalização de estoque, disponibilidade, baixa de pedidos, valores e CRC16 do BR Code.
