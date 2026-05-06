# EcoTonel - Projeto final GitHub Pages + Google Apps Script

Este pacote contém o site completo da EcoTonel com páginas institucionais, agenda em cards, calculadora, contato, área de materiais, FAQ, política, termos e painel administrativo.

## Arquivos principais

- `index.html`: página inicial otimizada para cliente final.
- `como-funciona.html`: explicação do fluxo de atendimento.
- `materiais.html`: materiais aceitos e recusados.
- `calculadora.html`: estimativa de quantidade e valor.
- `agenda.html`: calendário em cards com datas, reservados e vagas livres.
- `areas.html`: áreas atendidas e orientação de taxa por bairro.
- `faq.html`: dúvidas frequentes.
- `contato.html`: contato com envio para WhatsApp.
- `admin.html`: painel interno protegido por senha.
- `app-config.js`: URL do Apps Script já configurada.
- `script.js`: funções públicas, cálculo, agenda e reservas.
- `admin.js`: funções administrativas, rotas e combustível.
- `apps-script/Code.gs`: backend para Google Apps Script e Google Sheets.

## Apps Script configurado

URL usada no front-end:

`https://script.google.com/macros/s/AKfycbwWy2ilM229iAz9IOn5IlNt9GfG9Hyufi50MyIOkBPixi5XVAIeI2aO8E3WD7lZk5JbUQ/exec`

Código de implantação:

`AKfycbwWy2ilM229iAz9IOn5IlNt9GfG9Hyufi50MyIOkBPixi5XVAIeI2aO8E3WD7lZk5JbUQ`

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie todos os arquivos da pasta do site para a raiz do repositório.
3. Entre em `Settings > Pages`.
4. Em `Build and deployment`, selecione `Deploy from a branch`.
5. Escolha a branch `main` e a pasta `/root`.
6. Salve e aguarde o link do GitHub Pages.

## Como aplicar o backend no Google Apps Script

1. Abra uma planilha nova no Google Sheets.
2. Acesse `Extensões > Apps Script`.
3. Cole o conteúdo de `apps-script/Code.gs` no arquivo `Code.gs`.
4. Salve.
5. Clique em `Implantar > Nova implantação`.
6. Tipo: `App da Web`.
7. Executar como: `Eu`.
8. Quem tem acesso: `Qualquer pessoa`.
9. Copie a URL `/exec` e coloque em `app-config.js`, caso gere uma nova implantação.
10. Acesse a URL do Apps Script uma vez para inicializar as abas da planilha.

## Segurança aplicada

- O painel admin usa senha e token temporário.
- O front-end público não recebe acesso direto de edição administrativa.
- As ações administrativas exigem token válido.
- O formulário usa honeypot anti-spam.
- O backend valida token público do site e valida campos críticos.

Senha inicial do Admin: `EcoTonel2025!`

Após acessar, altere a senha em `Admin > Configurações > Nova senha administrativa`.
