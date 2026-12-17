# Calculadora de Ponto • Almoço 1h24

Aplicativo web (PWA) que registra a saída para o almoço e mostra o horário de
retorno (+1h24), com contagem regressiva e alerta. Depois de instalado no
celular, funciona **offline** e fica com ícone na tela inicial, igual a um
aplicativo comum. Os registros ficam salvos só no aparelho de cada pessoa.

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (pode ser público), por exemplo
   `calculadora-de-ponto`.
2. Envie **todos os arquivos desta pasta** para a raiz do repositório
   (`index.html`, `manifest.webmanifest`, `sw.js`, pasta `icons/` e `.nojekyll`).
   Dá para arrastar os arquivos na tela "Add file → Upload files" do GitHub.
3. No repositório, abra **Settings → Pages**.
4. Em "Build and deployment", escolha **Deploy from a branch**, branch `main`
   e pasta `/ (root)`, e salve.
5. Em alguns minutos o site fica no ar em:
   `https://SEU-USUARIO.github.io/calculadora-de-ponto/`
6. Mande esse link para o pessoal da empresa.

## Como cada pessoa salva como aplicativo

- **Android (Chrome):** abrir o link e tocar no botão verde
  "Instalar aplicativo no celular" (ou menu ⋮ → "Instalar aplicativo").
- **iPhone (Safari):** abrir o link, tocar em **Compartilhar** e depois em
  **Adicionar à Tela de Início**.

Depois de instalado, o aplicativo abre em tela cheia, sem barra do navegador,
e funciona mesmo sem internet.

## Atualizações

Ao trocar algum arquivo, aumente o número da versão no `sw.js`
(ex.: `calculadora-ponto-v2`) para os celulares baixarem a versão nova.
