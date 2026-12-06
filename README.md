<p align="center"><img src="assets/banner.png" alt="DirectHub" width="720"></p>

# DirectHub

Hub de comunicação local-first e de código aberto: um invólucro local para várias sessões oficiais do WhatsApp Web e do Instagram Direct, com isolamento persistente por conta.

## Baixar

Versão 0.1.0 alpha:

- **Windows 10/11 (x64):** [DirectHub-Setup-0.1.0-windows-x64.exe](https://github.com/symon-ga/directhub/releases/download/v0.1.0-alpha/DirectHub-Setup-0.1.0-windows-x64.exe)
- **Mac com chip M (Apple Silicon):** [DirectHub-0.1.0-mac-arm64.dmg](https://github.com/symon-ga/directhub/releases/download/v0.1.0-alpha/DirectHub-0.1.0-mac-arm64.dmg)

Os instaladores não têm certificado: veja os avisos de [Mac](#mac-com-chip-m-apple-silicon) e [Windows](#windows-alpha) abaixo. Notas e `SHA256SUMS.txt` na [página da versão](https://github.com/symon-ga/directhub/releases/tag/v0.1.0-alpha).

## Executar

Requer Node.js 20+.


1. Instale as dependências com `npm install`.
2. Inicie a aplicação com `npm start`.
3. Use **Adicionar conta**, escolha o serviço e leia o QR Code do WhatsApp Web ou entre com usuário e senha do Instagram.

Cada conta recebe uma partição Electron própria (`persist:<serviço>-<UUID>`). Contas guardadas antes do Instagram continuam como WhatsApp. Cookies, IndexedDB, cache e service workers ficam separados e são restaurados quando a aplicação reabre. Remover uma conta também apaga os dados locais da respetiva partição.

## Mac com chip M (Apple Silicon)

Roda nativo em arm64 (M1, M2, M3, M4); o código não tem módulos nativos, só o Electron.

- Do código-fonte: `npm install && npm start`.
- Instalador: `npm run dist:mac` gera `dist/DirectHub-<versão>-arm64.dmg`. O app sai com assinatura ad-hoc, sem certificado Apple. Se o macOS disser que o app está danificado ao abrir um `.dmg` baixado, rode `xattr -cr "/Applications/DirectHub.app"`.

## Windows (alpha)

Versão alpha para Windows 10/11 de 64 bits (x64). O código não tem módulos nativos, só o Electron.

- Do código-fonte: `npm install && npm start`.
- Instalador: `npm run dist:win` gera `dist/DirectHub Setup <versão>.exe` (NSIS; deixa escolher a pasta e cria atalhos DirectHub na área de trabalho e no menu Iniciar).
- O instalador não tem assinatura de código (não há certificado). Ao abrir, o SmartScreen pode avisar "O Windows protegeu o computador": clique em "Mais informações" e depois em "Executar assim mesmo".
- A barra de menu fica escondida; aperte Alt para mostrá-la. Só uma janela do app abre por vez: abrir de novo traz a existente para a frente.
- Ainda não foi testado em um Windows real.

## Segurança aplicada

- Cada conteúdo remoto usa `WebContentsView`; não há tag `<webview>` nem APIs WhatsApp não oficiais.
- Conteúdo do WhatsApp executa com `nodeIntegration: false`, `contextIsolation: true` e sandbox ativo.
- Apenas as vistas do WhatsApp usam uma identificação compatível com o Chrome atual, pois o serviço rejeita o token de produto Electron apesar do Chromium atualizado.
- A interface local só recebe uma API IPC estreita através do preload.
- O processo principal valida que chamadas de gestão de contas vieram da interface local.
- Permissões remotas são recusadas, exceto câmera e microfone quando solicitados por `web.whatsapp.com`; a navegação continua limitada a esse domínio.

## Estado desta entrega

A fundação de isolamento, persistência das contas, alternância de sessões e a primeira ponte de contadores não lidos estão prontas. O contador de não lidas do Instagram usa o seletor da receita de Instagram do [Ferdium](https://github.com/ferdium/ferdium-recipes/tree/main/recipes/instagram) (MIT). O cliente IMAP/SMTP, SQLite e a camada de IA local pertencem às fases seguintes do roteiro.

## Compilar

Requer Node.js 20+ e npm.

```bash
git clone https://github.com/symon-ga/directhub.git
cd directhub
npm install
npm start          # roda do código
npm test           # testes (node --test)
npm run check      # confere a sintaxe
npm run dist:mac   # instalador do Mac (dmg, arm64)
npm run dist:win   # instalador do Windows (NSIS, x64)
npm run dist:linux # AppImage e .deb (x64)
```

Os instaladores saem em `dist/`. Se o `npm start` sair sem abrir nada (relatado no Windows com npm 11, não reproduzido aqui), rode `node node_modules/electron/install.js` e tente de novo.

## Contribuir

O DirectHub é código aberto e aceita contribuições. Leia o [CONTRIBUTING](CONTRIBUTING.md), o [Código de Conduta](CODE_OF_CONDUCT.md) e, para vulnerabilidades, a [política de segurança](SECURITY.md). Conversa e dúvidas: [Discord do DirectHub](https://discord.gg/pX5K4Q92r).

## Licença

Código aberto sob a [Licença MIT](LICENSE): pode usar, estudar, modificar, redistribuir e usar comercialmente, mantendo o aviso de copyright e de licença. O nome e o logo DirectHub não são licenciados pela MIT.

A versão 0.1.0-alpha e as anteriores foram publicadas sob a PolyForm Strict 1.0.0; a partir da 0.2.0-alpha o código é MIT.

O seletor de não lidas do Instagram vem das receitas do [Ferdium](https://github.com/ferdium/ferdium-recipes) (MIT). Os ícones de WhatsApp e Instagram são do [Simple Icons](https://simpleicons.org) (CC0) e o de e-mail é do [Lucide](https://lucide.dev) (ISC, © Lucide Contributors). WhatsApp e Instagram são marcas da Meta; este projeto não tem relação com ela.
