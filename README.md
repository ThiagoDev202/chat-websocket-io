# chat-with-socketio

Aplicação de **chat em tempo real** construída com **Next.js 14 (App Router)** e **Socket.IO 4.8**. Usa um servidor HTTP customizado ([server.js](server.js)) que integra o handler do Next.js com um servidor Socket.IO na mesma porta, permitindo que o frontend e o canal WebSocket convivam em `http://localhost:3000`.

Usuários entram informando um nome, visualizam e criam salas no lobby, entram em uma sala e trocam mensagens em tempo real com os outros participantes.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Framework web | Next.js 14.2.14 (App Router) |
| UI | React 18 + TypeScript 5 |
| Estilo | Tailwind CSS 3.4 |
| Tempo real | Socket.IO 4.8 (servidor e cliente) |
| Notificações | react-toastify 10 |
| Dev server | nodemon 3.1 |
| Lint | ESLint 8 + `eslint-config-next` |

## Funcionalidades

- Entrada do usuário com nome (persistido em contexto React durante a sessão)
- Lobby com lista de salas ativas, atualizada em tempo real
- Criação de nova sala através de um modal
- Entrada em sala existente
- Envio e recebimento de mensagens em tempo real entre os membros de uma mesma sala
- Notificações toast quando usuários desconectam
- Atualização automática da lista de salas quando alguém entra ou desconecta

## Arquitetura

```
┌──────────────────────────────────────────────────────────┐
│ Browser (Next.js App Router)                             │
│                                                          │
│  app/page.tsx          →  entrada do nome                │
│  app/lobby/page.tsx    →  lista de salas + modal         │
│  app/chat/page.tsx     →  interface de mensagens         │
│                                                          │
│  Providers globais (app/layout.tsx):                     │
│    ClientProvider  →  nome do usuário                    │
│    RoomProvider    →  sala atual                         │
│    ToastContainer  →  notificações                       │
│                                                          │
│  Cliente Socket.IO: app/_helpers/socket.ts (io())        │
└──────────────────────────────────────────────────────────┘
                           ▲
                           │ WebSocket (mesma origem)
                           ▼
┌──────────────────────────────────────────────────────────┐
│ server.js (Node.js)                                      │
│                                                          │
│  http.createServer(nextHandler)                          │
│     └─ new Server(httpServer)   ← Socket.IO              │
│                                                          │
│  Eventos: connection, disconnect, joinRoom,              │
│           getRooms, sendMessageToRoom, sendMessage       │
│                                                          │
│  Salas: gerenciadas pelo adapter interno do Socket.IO    │
│         (em memória, sem persistência)                   │
└──────────────────────────────────────────────────────────┘
```

O Next.js não é iniciado com `next dev` / `next start` padrão: o [server.js](server.js) chama `next({ dev, hostname, port })`, obtém o `getRequestHandler()` e o entrega a um `http.createServer` comum. Em cima desse mesmo servidor HTTP é anexado o `Server` do Socket.IO, de modo que o HTTP do Next.js e o WebSocket compartilham a porta 3000.

## Estrutura de pastas

```
chat-with-socketio/
├── app/                              # Next.js App Router
│   ├── _helpers/
│   │   └── socket.ts                 # Cliente Socket.IO (singleton io())
│   ├── chat/
│   │   └── page.tsx                  # Tela de chat (envia e recebe mensagens)
│   ├── components/
│   │   └── modal.tsx                 # Modal de criação de sala
│   ├── context/
│   │   ├── ClientContext.tsx         # Contexto do nome do usuário
│   │   └── RoomContext.tsx           # Contexto da sala selecionada
│   ├── fonts/
│   │   ├── GeistVF.woff              # Fonte sans-serif local
│   │   └── GeistMonoVF.woff          # Fonte mono local
│   ├── lobby/
│   │   └── page.tsx                  # Lobby: lista de salas + criação
│   ├── favicon.ico
│   ├── globals.css                   # Diretivas Tailwind
│   ├── layout.tsx                    # Layout raiz + providers + toast
│   └── page.tsx                      # Home: input do nome
├── server.js                         # Servidor HTTP + Socket.IO
├── next.config.mjs                   # Configuração do Next (padrão)
├── tsconfig.json                     # Configuração do TypeScript
├── tailwind.config.ts                # Configuração do Tailwind
├── postcss.config.mjs                # Configuração do PostCSS
├── .eslintrc.json                    # Regras de lint
├── .gitignore
├── package.json
└── package-lock.json
```

## Eventos Socket.IO

| Direção | Evento | Payload | Descrição |
| --- | --- | --- | --- |
| Cliente → Servidor | `getRooms` | — | Solicita a lista atualizada de salas ativas |
| Cliente → Servidor | `joinRoom` | `room: string` | Entra em uma sala (cria se não existir) |
| Cliente → Servidor | `sendMessageToRoom` | `{ room, msg }` | Envia mensagem apenas para os membros da sala |
| Cliente → Servidor | `sendMessage` | `message` | Faz broadcast global da mensagem |
| Servidor → Cliente | `roomList` | `string[]` | Lista atual de salas ativas (broadcast) |
| Servidor → Cliente | `message` | `msg` | Mensagem recebida dentro da sala |
| Servidor → Cliente | `receiveMessage` | `message` | Mensagem recebida via broadcast global |
| Servidor → Cliente | `userDisconnected` | `socketId: string` | Notifica desconexão de um usuário |

As salas ativas são obtidas a partir de `io.sockets.adapter.rooms`, filtrando as entradas que correspondem a socket IDs individuais (ver [server.js:20-25](server.js#L20-L25)).

## Como rodar

**Pré-requisitos:** Node.js 16+ e npm.

```bash
# instalar dependências
npm install

# modo de desenvolvimento (nodemon + hot reload)
npm run dev
```

O servidor sobe em `http://localhost:3000`.

Outros scripts:

```bash
npm run build   # build do Next.js
npm run lint    # ESLint
```

### Atenção em produção

O script `npm start` definido em [package.json:9](package.json#L9) chama `next start`, que **não** inicia o Socket.IO (ele só serve o Next.js). Para rodar em produção com WebSocket ativo, use o próprio servidor customizado após o build:

```bash
NODE_ENV=production npm run build
NODE_ENV=production node server.js
```

## Fluxo de uso

1. Usuário abre `/` e digita seu nome (salvo em `ClientContext`).
2. É redirecionado para `/lobby`, que faz `socket.emit('getRooms')` e escuta `roomList` para exibir as salas.
3. Pode criar uma nova sala pelo modal ([app/components/modal.tsx](app/components/modal.tsx)) ou entrar em uma existente.
4. Ao entrar, `socket.emit('joinRoom', nomeDaSala)` é disparado, a sala é registrada no `RoomContext` e o router navega para `/chat`.
5. Em `/chat`, mensagens são enviadas com `sendMessageToRoom` e recebidas pelo listener de `message`.
6. Quando um usuário desconecta, o servidor emite `userDisconnected` e a lista de salas é re-emitida a todos.

## Limitações e notas

- **Sem persistência:** salas existem enquanto houver ao menos um socket conectado; mensagens vivem apenas no estado local dos componentes. Ao recarregar a página o histórico é perdido.
- **Porta fixa:** o valor `3000` está hardcoded em [server.js:7](server.js#L7). Para trocar, edite o arquivo.
- **Hostname fixo:** `localhost` em [server.js:6](server.js#L6); ajuste se for expor o servidor em outra interface.
- **Sem autenticação:** qualquer cliente que se conecte ao WebSocket pode entrar em qualquer sala.
