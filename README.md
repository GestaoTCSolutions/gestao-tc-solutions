# Gestão e Lançamentos · TC Solutions

Site (GitHub Pages) que fala com o Apps Script da empresa. Visual e capa no padrão do app de Conferência.

## Arquivos
- `index.html` – o app inteiro (celular e computador)
- `config.js` – **única coisa para editar**: o link do app (termina em `/exec`)
- `capa-mobile.jpg` (vertical) e `capa-desktop.jpg` (horizontal) – capas
- `manifest.json`, `sw.js`, `icon-*.png` – instalar na tela inicial do celular

## Publicar
1. No GitHub: **New repository** (ex.: `gestao-lancamentos`), público.
2. **Add file → Upload files**, arraste todos os arquivos desta pasta e **Commit**.
3. **Settings → Pages → Branch: main / (root) → Save**. O endereço sai em `https://SEU-USUARIO.github.io/gestao-lancamentos/`.

## Ligar ao Apps Script
1. Cole o `Codigo.gs` novo (versão 31) no projeto do Apps Script.
2. **Implantar → Gerenciar implantações → Editar → Nova versão** (Executar como: você · Quem tem acesso: **Qualquer pessoa**).
3. Copie o link `.../exec` para `config.js` no GitHub.

O app antigo (link do Apps Script) continua funcionando igual.
