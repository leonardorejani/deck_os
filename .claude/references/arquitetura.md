# Arquitetura do Deck: mapa por pasta e fases

Texto movido do CLAUDE.md, sem alteração. Abrir ao mexer em `ios/`, `mac/`, `painel/` ou `helpers/`.

- `prototipo/`: protótipo navegável em HTML/CSS/JS puro, com os tokens do design system tatile
  (`prototipo/tatile/`). `index.html` é a tela do iPhone, `mac.html` o app do Mac, `dados.js` os
  dados e o formato da config que os dois compartilham (sincronizam entre abas do navegador). `nativo.html` (com `nativo.js`, `nativo.css` e `nativo-dados.js`) é a fase 5: pareamento do app
  nativo e canal em uso, em cima do painel de `index.html`, e segue o mesmo seletor que o `mac.html`.
- `painel/`: a página do iPhone de verdade (HTML/CSS/JS puro, mesmo visual do protótipo, dados do Mac pelo canal em `canal.js`, com o
  rodízio do código). O `Deck.app` leva ela empacotada e o `ios/scripts/empacotar-painel.sh` também. Testes de tela em `painel/teste`
  (`node painel/teste/rodar.mjs`, Chrome e o Mac de mentira em `servidor-falso.mjs`). Auditor: `node ~/.claude/skills/tatile/auditor/auditar.mjs painel`.
- `mac/`: app de barra de menus do Mac em Swift. `mac/Package.swift` é o pacote `Nucleo` sem tela
  (`mac/Nucleo`, testes em `mac/Testes`), que compila no Mac e no Linux do CI. Camadas do keepwright:
  spec, prototipo, nucleo, mac, painel (página do iPhone) e ios (app nativo, fases 5 a 7).
- `ios/`: app nativo do iPhone (fase 5). `ios/Pacote` é o pacote `DeckCasca` sem tela (protocolo `Canal`, ponte
  com a página, fluxo de pareamento, `X-Deck-Codigo-Novo`), testado no Mac e no Linux. `ios/App` é o SwiftUI e a
  WKWebView, `ios/Web` a ponte (`window.DeckCanal`) e as telas de pareamento, `ios/project.yml` o xcodegen.
  `bash ios/instalar.sh --abrir` empacota o painel, compila e instala no iPhone conectado.
  Fase 6, cabo: `Cabo.swift`, `Quadros.swift` e `Soquete.swift` existem nos dois pacotes (espelhos, com quadro de
  ouro igual nos testes). No Mac, `PortaDoCabo` abre a conexão pelo usbmuxd (`Usbmux.swift`) e o `DeckServidor` a liga. O `Deck.app` (`mac/App`) liga as duas portas sozinho (`ModeloApp.ligarNativo`), mostra o pedido de
  pareamento por Bluetooth e o app nativo em Conectar iPhone, e grava o log em `~/Library/Logs/Deck/deck.log`.
  Prova no iPhone: `docs/provas/fase-6-cabo.md`.
  Fase 7, Bluetooth: `Enlace.swift` (fio de bytes e os 6 dígitos), `EnlaceSeguro.swift` (aperto de mão cifrado, só onde há
  CryptoKit) e `VazaoBluetooth.swift` existem nos dois pacotes (espelhos). No Mac, `PortaDoBluetooth.ligar` anuncia o serviço
  e atende cada iPhone. No iPhone, `GerenteBluetooth` pareia e reconecta, e a `Casca` escolhe cabo ou Bluetooth. Sentido
  invertido (12/11/2026): o iPhone também anuncia (`RadioPeriferico.swift`) e o Mac conecta como central (`BluetoothCentral.swift`).
  Prova no iPhone: `docs/provas/fase-7-bluetooth.md`.
  Fase 8, instalar e renovar: `./build.sh` gera `dist/Deck-1.2.dmg`, `./instalar-iphone.sh` faz a primeira instalação no iPhone e o
  `Deck.app` renova o app a cada 5 dias (`mac/Nucleo/Renovacao.swift`, `mac/App/Modelo/ModeloRenovacao.swift`).
  Prova no iPhone: `docs/provas/fase-8-instalar-e-renovar.md`.
- `painel/`: a página do iPhone. Fase 4, PWA: `manifest.webmanifest` e `icones/pwa/`, `sw.js` (só a casca em cache, a API nunca), `pwa.js`
  (registro do service worker, Wake Lock e deslocamento contra queima de tela) e `pareamento.js` (certificado pelo QR e código de 6
  dígitos). Quem carrega arquivo novo no `index.html` tem que pô-lo na lista `ESSENCIAIS` do `sw.js` (o `pwa.teste.mjs` cobra).
  Auditor: `node ~/.claude/skills/tatile/modulos/pwa/scripts/auditar.mjs painel` (0 erros). Prova no iPhone: `docs/provas/fase-4-pwa.md`.
- `helpers/whatsapp/`: ajudante em Go (whatsmeow, MPL-2.0) do WhatsApp por QR, só leitura, desligado por padrão
  (`whatsapp.origem` = `qr`, SPEC 13 item 35). `helpers/whatsapp/build.sh` gera o binário universal, o `build.sh` e o
  `scripts/bancada.sh` o põem em `Contents/Helpers`. No núcleo, `mac/Nucleo/Fontes/WhatsAppQR.swift` (`PonteWhatsAppQR`)
  o abre e lê as linhas de JSON. Testes: `go test` em `helpers/whatsapp` e `mac/Testes/FontesWhatsAppQRTestes.swift`.
  Prova com QR de verdade: `scripts/whatsapp-qr-prova.sh`.
- Regra do produto: **o Mac configura, o iPhone mostra** (ver `.claude/rules/01-invariants.md`).

### Deck Bancada

Variante do app do Mac para testar telas sem tocar no Deck instalado (`mac/Nucleo/Variante.swift`, SPEC 13.31). Bundle
`com.leonardorejani.deck.bancada`, dados em `Application Support/Deck Bancada`, porta 4791, log e Chaveiro próprios, sem cabo,
Bluetooth, renovação nem rede (só loopback). `scripts/bancada.sh` compila a worktree atual e instala em
`~/Applications/Deck Bancada.app` sem abrir. Primeira abertura copia a config do Deck real (só leitura).
Tudo que for do dono (pasta, log, Chaveiro, porta) tem que passar por `Variante.atual`, nunca por caminho fixo.
