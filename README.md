
# Escola Segura — GitHub Pages (com Planilha de Resultados)

Este repositório publica o jogo **Escola Segura — Decisões na Escola** com:
- Tela inicial para **Nome** e **Turma**.
- **Planilha de resultados** local (localStorage) com exportação **.csv**.
- Compatível com **iOS/Android** e compartilhamento nativo (Web Share API) ao publicar via HTTPS.

## Como publicar
1. Crie um repositório público chamado `escola-segura` no seu GitHub.
2. Envie estes arquivos para a raiz do repositório:
   - `index.html`
   - `manifest.json`
   - `icons/icon-192.png`
   - `icons/icon-512.png`
3. Vá em **Settings → Pages** e selecione **Deploy from a branch**: `main` e pasta `/root`. Salve.
4. Acesse: `https://SEU-USUARIO.github.io/escola-segura/`

## Notas sobre a planilha
- Os resultados são armazenados **apenas no navegador** do usuário (localStorage), por privacidade e por ser um site estático.
- Para consolidar a planilha da turma, peça para os alunos clicarem em **“Baixar planilha (.csv)”** e enviarem o arquivo para você.
- Alternativamente, projete o jogo em sala e colete os resultados em um mesmo dispositivo.
