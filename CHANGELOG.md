# Changelog

## 0.2.0-alpha (preparada, ainda não publicada)

### Licença
- O DirectHub passa a ser código aberto sob a [Licença MIT](LICENSE). Até a 0.1.0-alpha, a licença era a PolyForm Strict 1.0.0.
- Novos: CONTRIBUTING, CODE_OF_CONDUCT, SECURITY e modelos de issue e de pull request.

### Windows
- Fixar o app na barra de tarefas mantém o nome DirectHub e o logo, também ao rodar do código (`npm start`). Novo `assets/icon.ico` (16 a 256 px). Contribuição de **Igor Capanema** ([#2](https://github.com/symon-ga/directhub/pull/2)). Obrigado!

### Outros
- Alvo Linux: `npm run dist:linux` gera AppImage e .deb (x64).
- Dev no Mac: o app roda como DirectHub.app, com identidade própria.

## 0.1.0-alpha
- Primeira versão pública: WhatsApp Web e Instagram Direct com sessões isoladas por conta, leitor de e-mail (IMAP/SMTP), instaladores para Windows (x64) e Mac (Apple Silicon).
