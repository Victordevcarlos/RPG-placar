# Placar Munchkin

Placar de nível, itens, modificação e combate para jogar com os amigos no celular, com salas compartilhadas por link ou código.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro |
| `config.js` | Configuração do Firebase (você preenche) |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Ícone e instalação na tela inicial |
| `sw.js` | Faz o app abrir mais rápido e funcionar sem internet (sem salas) |
| `firestore.rules` | Regras de acesso do banco das salas |

## 1. Firebase (salas compartilhadas, plano gratuito)

1. Acesse https://console.firebase.google.com e crie um projeto (pode desativar o Google Analytics).
2. No menu **Firestore Database**, clique em **Criar banco de dados**, escolha o modo de produção e a região `southamerica-east1` (São Paulo).
3. Na aba **Regras** do Firestore, apague o que estiver lá, cole o conteúdo de `firestore.rules` e clique em **Publicar**.
4. Em **Configurações do projeto** (engrenagem) > **Seus apps**, clique no ícone **Web** (`</>`), dê um nome e registre.
5. Copie os valores mostrados (`apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`) para dentro de `config.js`.

Sem o `config.js` preenchido, o placar funciona normalmente, mas só no próprio celular.

## 2. GitHub Pages

1. Crie um repositório, por exemplo `placar-munchkin`.
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`, e salve.
4. Em um ou dois minutos o app fica em `https://SEU-USUARIO.github.io/placar-munchkin/`.

## 3. Jogando

- **Criar sala:** aba com o ícone de pessoa e **+** > **Criar**. Aparece um código de 4 letras.
- **Convidar:** botão de enviar (avião de papel) manda o link pelo WhatsApp ou outro app. Quem abrir o link entra direto na sala.
- **Entrar pelo código:** digite o código no campo **Código** e toque na seta.
- **Instalar:** no Chrome do Android, menu > **Adicionar à tela inicial**. No iPhone, Safari > Compartilhar > **Adicionar à Tela de Início**.

## Observações

- Qualquer pessoa com o código ou o link da sala consegue ver e alterar o jogo dela. Não guarde nada pessoal no app.
- O plano gratuito do Firebase (Spark) tem limites diários de leitura e gravação muito acima do que um grupo de amigos usa.
- Quando você mudar `index.html`, aumente o número em `const C='placar-v1'` no `sw.js` (por exemplo `placar-v2`) para os celulares pegarem a versão nova.
