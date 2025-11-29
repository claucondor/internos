# Guía Completa: Arquitectura de Miniapps con Integración XMTP

Esta guía documenta exhaustivamente cómo crear una arquitectura de **baseapp/miniapps** que aproveche la conectividad de **XMTP** (Extensible Message Transport Protocol).

---

## Tabla de Contenidos

1. [¿Qué es XMTP?](#qué-es-xmtp)
2. [Arquitectura de Miniapps](#arquitectura-de-miniapps)
3. [Diseño del Sistema](#diseño-del-sistema)
4. [SDKs y Herramientas XMTP](#sdks-y-herramientas-xmtp)
5. [Implementación de la BaseApp](#implementación-de-la-baseapp)
6. [Creación de Miniapps con XMTP](#creación-de-miniapps-con-xmtp)
7. [Ejemplos de Código](#ejemplos-de-código)
8. [Best Practices](#best-practices)
9. [Referencias](#referencias)

---

## ¿Qué es XMTP?

**XMTP (Extensible Message Transport Protocol)** es el protocolo de mensajería descentralizado más grande y seguro del mercado Web3.

### Características Principales

- **Mensajería End-to-End Encriptada**: Usa el protocolo MLS (Messaging Layer Security), igual que Signal y WhatsApp
- **Descentralizado y Permissionless**: Cualquier desarrollador puede construir aplicaciones
- **Sin Gas Fees**: Los mensajes se envían off-chain
- **Quantum-Resistant**: Protección contra ataques "Harvest Now, Decrypt Later"
- **Multi-identidad**: Permite comunicación entre cualquier identidad con firma criptográfica verificable

### Capacidades de Mensajería

- ✅ Mensajes directos (DMs) 1:1
- ✅ Chats grupales
- ✅ Texto, attachments, reacciones, read receipts
- ✅ Referencias a transacciones on-chain
- ✅ Content types extensibles
- ✅ Mensajería con agentes/bots

### Arquitectura de Tres Capas

1. **Capa de Aplicación**: UI/UX de la aplicación
2. **Capa de Cliente**: SDK que maneja encriptación, identidades, y codificación
3. **Capa de Red**: Nodos servidores distribuidos que almacenan y transmiten mensajes

---

## Arquitectura de Miniapps

Una arquitectura de **miniapps** (también llamada micro-frontends) permite que múltiples aplicaciones independientes coexistan en una aplicación contenedora (baseapp).

### Concepto de Micro Frontends

> *"Thinking about a website or web app as a composition of features owned by independent teams"*
> — [micro-frontends.org](https://micro-frontends.org/)

### Beneficios

- **Independencia de equipos**: Cada miniapp puede ser desarrollada, desplegada y mantenida independientemente
- **Tecnología agnóstica**: Diferentes miniapps pueden usar diferentes frameworks
- **Escalabilidad**: Fácil agregar o remover funcionalidades
- **Aislamiento**: Los errores en una miniapp no afectan a las demás
- **Carga bajo demanda**: Las miniapps se cargan solo cuando se necesitan

### Patrones de Arquitectura

#### 1. **Plugin-Based Architecture**
Sistema donde el core define interfaces y APIs que permiten a plugins/miniapps extender funcionalidad.

#### 2. **Module Federation** (Webpack 5+)
Permite que múltiples aplicaciones compartan módulos en runtime sin iframes.

```javascript
// webpack.config.js de la BaseApp (host)
module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'baseapp',
      remotes: {
        miniapp1: 'miniapp1@http://localhost:3001/remoteEntry.js',
        miniapp2: 'miniapp2@http://localhost:3002/remoteEntry.js',
      },
      shared: {
        react: { singleton: true },
        'react-dom': { singleton: true },
      },
    }),
  ],
};
```

#### 3. **Registry-Based System**
Sistema de registro centralizado donde las miniapps se auto-registran al iniciar.

---

## Diseño del Sistema

### Estructura de Directorios Propuesta

```
internos/
├── README.md
├── package.json
├── tsconfig.json
├── turbo.json                    # Turborepo config (opcional)
│
├── packages/
│   ├── baseapp/                  # Aplicación principal (host)
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── App.tsx           # Componente principal
│   │   │   ├── main.tsx
│   │   │   ├── core/
│   │   │   │   ├── MiniappRegistry.ts
│   │   │   │   ├── MiniappLoader.tsx
│   │   │   │   ├── MiniappContainer.tsx
│   │   │   │   └── types.ts
│   │   │   ├── providers/
│   │   │   │   ├── XMTPProvider.tsx
│   │   │   │   ├── WalletProvider.tsx
│   │   │   │   └── AppProviders.tsx
│   │   │   ├── hooks/
│   │   │   │   ├── useXMTP.ts
│   │   │   │   └── useMiniappAPI.ts
│   │   │   └── components/
│   │   │       ├── Navigation.tsx
│   │   │       └── Layout.tsx
│   │   └── webpack.config.js
│   │
│   ├── shared/                   # Código compartido entre miniapps
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── types/
│   │   │   │   ├── xmtp.ts
│   │   │   │   ├── miniapp.ts
│   │   │   │   └── index.ts
│   │   │   ├── utils/
│   │   │   │   ├── xmtp-helpers.ts
│   │   │   │   └── validation.ts
│   │   │   └── components/
│   │   │       └── shared-ui/
│   │   └── tsconfig.json
│   │
│   └── miniapps/                 # Directorio de miniapps
│       ├── chat-miniapp/         # Ejemplo: Miniapp de chat XMTP
│       │   ├── package.json
│       │   ├── src/
│       │   │   ├── index.tsx     # Entry point
│       │   │   ├── manifest.json # Metadata de la miniapp
│       │   │   ├── App.tsx
│       │   │   ├── components/
│       │   │   │   ├── ChatWindow.tsx
│       │   │   │   ├── MessageList.tsx
│       │   │   │   ├── MessageInput.tsx
│       │   │   │   └── ConversationList.tsx
│       │   │   ├── hooks/
│       │   │   │   └── useChat.ts
│       │   │   └── services/
│       │   │       └── chat-service.ts
│       │   └── webpack.config.js
│       │
│       ├── notifications-miniapp/  # Ejemplo: Notificaciones XMTP
│       │   └── ...
│       │
│       └── group-chat-miniapp/     # Ejemplo: Grupos XMTP
│           └── ...
│
└── config/
    ├── miniapps.config.ts        # Configuración de miniapps
    └── xmtp.config.ts            # Configuración XMTP
```

### Componentes Clave

#### 1. **MiniappRegistry** (BaseApp)
Gestiona el registro y descubrimiento de miniapps.

#### 2. **MiniappLoader** (BaseApp)
Carga dinámicamente miniapps bajo demanda.

#### 3. **XMTPProvider** (BaseApp)
Proveedor React Context que proporciona el cliente XMTP a toda la aplicación.

#### 4. **Miniapp Interface**
Contrato que todas las miniapps deben implementar.

---

## SDKs y Herramientas XMTP

### Paquetes NPM Disponibles

| Paquete | Versión | Estado | Uso |
|---------|---------|--------|-----|
| `@xmtp/browser-sdk` | 4.0.0 | Alpha | Clientes XMTP en navegador |
| `@xmtp/node-sdk` | Latest | Beta (Production-ready) | Clientes XMTP en Node.js |
| `@xmtp/react-sdk` | 5.0.1+ | Estable | Hooks React para XMTP |
| `@xmtp/agent-sdk` | 1.1.16 | Estable | Bots y agentes conversacionales |

### Instalación

```bash
# Para la BaseApp y miniapps React
npm install @xmtp/react-sdk

# Para funcionalidad en navegador
npm install @xmtp/browser-sdk

# Para agentes/bots
npm install @xmtp/agent-sdk
```

### Content Types Disponibles

XMTP incluye content types reutilizables:

- **Text messages**: Mensajes de texto plano
- **Reactions**: Reacciones emoji a mensajes
- **Read receipts**: Confirmaciones de lectura
- **Replies**: Respuestas a mensajes específicos
- **Remote attachments**: Archivos adjuntos
- **Transaction references**: Referencias a transacciones blockchain
- **Group updates**: Notificaciones de cambios en grupos

---

## Implementación de la BaseApp

### 1. Configuración Inicial

#### `package.json`

```json
{
  "name": "internos-baseapp",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "@xmtp/react-sdk": "^5.0.1",
    "ethers": "^6.0.0",
    "wagmi": "^2.0.0",
    "viem": "^2.0.0"
  },
  "devDependencies": {
    "@types/react": "^18.3.0",
    "@types/react-dom": "^18.3.0",
    "@vitejs/plugin-react": "^4.3.0",
    "typescript": "^5.5.0",
    "vite": "^5.4.0"
  }
}
```

### 2. Types y Interfaces

#### `packages/shared/src/types/miniapp.ts`

```typescript
import { ReactNode } from 'react';

export interface MiniappManifest {
  id: string;
  name: string;
  version: string;
  description: string;
  author: string;
  icon?: string;
  permissions: MiniappPermission[];
  routes?: MiniappRoute[];
}

export type MiniappPermission =
  | 'xmtp:read'
  | 'xmtp:write'
  | 'xmtp:groups'
  | 'wallet:read'
  | 'storage:read'
  | 'storage:write';

export interface MiniappRoute {
  path: string;
  label: string;
  icon?: string;
}

export interface MiniappAPI {
  // API que la baseapp expone a las miniapps
  xmtp: {
    client: any; // XMTP Client instance
    sendMessage: (to: string, content: any) => Promise<void>;
    getConversations: () => Promise<any[]>;
    onMessage: (callback: (message: any) => void) => () => void;
  };
  wallet: {
    address?: string;
    signer?: any;
  };
  navigation: {
    navigate: (path: string) => void;
    goBack: () => void;
  };
  storage: {
    get: (key: string) => Promise<any>;
    set: (key: string, value: any) => Promise<void>;
  };
}

export interface MiniappComponent {
  manifest: MiniappManifest;
  component: React.ComponentType<{ api: MiniappAPI }>;
  load: () => Promise<void>;
  unload: () => Promise<void>;
}
```

#### `packages/shared/src/types/xmtp.ts`

```typescript
import type { Client, Conversation } from '@xmtp/react-sdk';

export interface XMTPContextType {
  client: Client | null;
  isLoading: boolean;
  error: Error | null;
  initialize: (wallet: any) => Promise<void>;
  disconnect: () => void;
}

export interface Message {
  id: string;
  senderAddress: string;
  content: any;
  contentType: string;
  sent: Date;
  conversationId: string;
}

export interface ConversationWithMessages {
  conversation: Conversation;
  messages: Message[];
}
```

### 3. XMTP Provider

#### `packages/baseapp/src/providers/XMTPProvider.tsx`

```typescript
import React, { createContext, useContext, ReactNode } from 'react';
import { XMTPProvider as XMTPReactProvider, useClient } from '@xmtp/react-sdk';
import type { XMTPContextType } from '@internos/shared/types';

const XMTPContext = createContext<XMTPContextType | null>(null);

export const XMTPProvider: React.FC<{ children: ReactNode }> = ({ children }) => {
  return (
    <XMTPReactProvider>
      <XMTPProviderInner>
        {children}
      </XMTPProviderInner>
    </XMTPReactProvider>
  );
};

const XMTPProviderInner: React.FC<{ children: ReactNode }> = ({ children }) => {
  const { client, error, isLoading, initialize, disconnect } = useClient();

  const value: XMTPContextType = {
    client,
    isLoading,
    error,
    initialize,
    disconnect,
  };

  return (
    <XMTPContext.Provider value={value}>
      {children}
    </XMTPContext.Provider>
  );
};

export const useXMTP = () => {
  const context = useContext(XMTPContext);
  if (!context) {
    throw new Error('useXMTP must be used within XMTPProvider');
  }
  return context;
};
```

### 4. Miniapp Registry

#### `packages/baseapp/src/core/MiniappRegistry.ts`

```typescript
import type { MiniappComponent, MiniappManifest } from '@internos/shared/types';

class MiniappRegistry {
  private miniapps: Map<string, MiniappComponent> = new Map();
  private loadedMiniapps: Set<string> = new Set();

  register(miniapp: MiniappComponent): void {
    if (this.miniapps.has(miniapp.manifest.id)) {
      console.warn(`Miniapp ${miniapp.manifest.id} already registered`);
      return;
    }
    this.miniapps.set(miniapp.manifest.id, miniapp);
    console.log(`Miniapp registered: ${miniapp.manifest.name}`);
  }

  unregister(id: string): void {
    this.miniapps.delete(id);
    this.loadedMiniapps.delete(id);
  }

  async load(id: string): Promise<MiniappComponent | null> {
    const miniapp = this.miniapps.get(id);
    if (!miniapp) {
      console.error(`Miniapp ${id} not found`);
      return null;
    }

    if (!this.loadedMiniapps.has(id)) {
      await miniapp.load();
      this.loadedMiniapps.add(id);
    }

    return miniapp;
  }

  async unload(id: string): Promise<void> {
    const miniapp = this.miniapps.get(id);
    if (miniapp && this.loadedMiniapps.has(id)) {
      await miniapp.unload();
      this.loadedMiniapps.delete(id);
    }
  }

  getAll(): MiniappComponent[] {
    return Array.from(this.miniapps.values());
  }

  getById(id: string): MiniappComponent | undefined {
    return this.miniapps.get(id);
  }

  getByPermission(permission: string): MiniappComponent[] {
    return this.getAll().filter(miniapp =>
      miniapp.manifest.permissions.includes(permission as any)
    );
  }
}

export const miniappRegistry = new MiniappRegistry();
```

### 5. Miniapp Loader Component

#### `packages/baseapp/src/core/MiniappLoader.tsx`

```typescript
import React, { useEffect, useState, Suspense } from 'react';
import { miniappRegistry } from './MiniappRegistry';
import type { MiniappComponent, MiniappAPI } from '@internos/shared/types';
import { useXMTP } from '../providers/XMTPProvider';
import { useWallet } from '../providers/WalletProvider';

interface MiniappLoaderProps {
  miniappId: string;
}

export const MiniappLoader: React.FC<MiniappLoaderProps> = ({ miniappId }) => {
  const [miniapp, setMiniapp] = useState<MiniappComponent | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  const { client } = useXMTP();
  const { address, signer } = useWallet();

  useEffect(() => {
    const loadMiniapp = async () => {
      try {
        setLoading(true);
        const loaded = await miniappRegistry.load(miniappId);
        if (!loaded) {
          throw new Error(`Failed to load miniapp: ${miniappId}`);
        }
        setMiniapp(loaded);
      } catch (err) {
        setError(err as Error);
      } finally {
        setLoading(false);
      }
    };

    loadMiniapp();

    return () => {
      miniappRegistry.unload(miniappId);
    };
  }, [miniappId]);

  if (loading) {
    return <div>Loading miniapp...</div>;
  }

  if (error) {
    return <div>Error loading miniapp: {error.message}</div>;
  }

  if (!miniapp) {
    return <div>Miniapp not found</div>;
  }

  // Construir la API que se pasa a la miniapp
  const api: MiniappAPI = {
    xmtp: {
      client,
      sendMessage: async (to: string, content: any) => {
        if (!client) throw new Error('XMTP client not initialized');
        const conversation = await client.conversations.newConversation(to);
        await conversation.send(content);
      },
      getConversations: async () => {
        if (!client) throw new Error('XMTP client not initialized');
        return await client.conversations.list();
      },
      onMessage: (callback: (message: any) => void) => {
        // Implementar stream de mensajes
        return () => {}; // cleanup function
      },
    },
    wallet: {
      address,
      signer,
    },
    navigation: {
      navigate: (path: string) => {
        // Implementar navegación
        window.location.hash = path;
      },
      goBack: () => {
        window.history.back();
      },
    },
    storage: {
      get: async (key: string) => {
        return localStorage.getItem(`miniapp:${miniappId}:${key}`);
      },
      set: async (key: string, value: any) => {
        localStorage.setItem(`miniapp:${miniappId}:${key}`, JSON.stringify(value));
      },
    },
  };

  const MiniappComponent = miniapp.component;

  return (
    <Suspense fallback={<div>Loading miniapp component...</div>}>
      <MiniappComponent api={api} />
    </Suspense>
  );
};
```

### 6. App Principal

#### `packages/baseapp/src/App.tsx`

```typescript
import React, { useEffect, useState } from 'react';
import { XMTPProvider } from './providers/XMTPProvider';
import { WalletProvider } from './providers/WalletProvider';
import { MiniappLoader } from './core/MiniappLoader';
import { miniappRegistry } from './core/MiniappRegistry';

// Importar miniapps (en producción se cargarían dinámicamente)
import { chatMiniapp } from '@internos/miniapps/chat-miniapp';
import { notificationsMiniapp } from '@internos/miniapps/notifications-miniapp';

function App() {
  const [currentMiniapp, setCurrentMiniapp] = useState<string | null>(null);

  useEffect(() => {
    // Registrar miniapps al iniciar
    miniappRegistry.register(chatMiniapp);
    miniappRegistry.register(notificationsMiniapp);
  }, []);

  const miniapps = miniappRegistry.getAll();

  return (
    <WalletProvider>
      <XMTPProvider>
        <div className="app">
          <nav className="sidebar">
            <h1>Internos</h1>
            <ul>
              {miniapps.map(miniapp => (
                <li key={miniapp.manifest.id}>
                  <button onClick={() => setCurrentMiniapp(miniapp.manifest.id)}>
                    {miniapp.manifest.icon} {miniapp.manifest.name}
                  </button>
                </li>
              ))}
            </ul>
          </nav>

          <main className="content">
            {currentMiniapp ? (
              <MiniappLoader miniappId={currentMiniapp} />
            ) : (
              <div>Select a miniapp from the sidebar</div>
            )}
          </main>
        </div>
      </XMTPProvider>
    </WalletProvider>
  );
}

export default App;
```

---

## Creación de Miniapps con XMTP

### Estructura de una Miniapp

Cada miniapp debe:

1. **Exportar un manifest** con metadata
2. **Exportar un componente React** que reciba la `MiniappAPI`
3. **Implementar funciones `load()` y `unload()`** para lifecycle management
4. **Declarar permisos** necesarios

### Ejemplo: Chat Miniapp

#### `packages/miniapps/chat-miniapp/src/manifest.json`

```json
{
  "id": "chat-miniapp",
  "name": "XMTP Chat",
  "version": "1.0.0",
  "description": "Chat directo usando XMTP",
  "author": "Internos Team",
  "icon": "💬",
  "permissions": [
    "xmtp:read",
    "xmtp:write",
    "wallet:read"
  ],
  "routes": [
    {
      "path": "/chat",
      "label": "Chat",
      "icon": "💬"
    }
  ]
}
```

#### `packages/miniapps/chat-miniapp/src/index.tsx`

```typescript
import React from 'react';
import type { MiniappComponent, MiniappAPI } from '@internos/shared/types';
import manifest from './manifest.json';
import ChatApp from './App';

// Exportar la miniapp completa
export const chatMiniapp: MiniappComponent = {
  manifest,
  component: ChatApp,
  load: async () => {
    console.log('Chat miniapp loaded');
    // Inicializar recursos, cargar datos, etc.
  },
  unload: async () => {
    console.log('Chat miniapp unloaded');
    // Limpiar recursos, cancelar subscripciones, etc.
  },
};
```

#### `packages/miniapps/chat-miniapp/src/App.tsx`

```typescript
import React, { useState, useEffect } from 'react';
import type { MiniappAPI } from '@internos/shared/types';
import { ConversationList } from './components/ConversationList';
import { ChatWindow } from './components/ChatWindow';

interface ChatAppProps {
  api: MiniappAPI;
}

const ChatApp: React.FC<ChatAppProps> = ({ api }) => {
  const [conversations, setConversations] = useState<any[]>([]);
  const [selectedConversation, setSelectedConversation] = useState<any>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    loadConversations();
  }, []);

  const loadConversations = async () => {
    try {
      setLoading(true);
      const convos = await api.xmtp.getConversations();
      setConversations(convos);
    } catch (error) {
      console.error('Error loading conversations:', error);
    } finally {
      setLoading(false);
    }
  };

  const handleSendMessage = async (content: string) => {
    if (!selectedConversation) return;

    try {
      await api.xmtp.sendMessage(selectedConversation.peerAddress, content);
    } catch (error) {
      console.error('Error sending message:', error);
    }
  };

  if (loading) {
    return <div>Loading conversations...</div>;
  }

  return (
    <div className="chat-app">
      <div className="chat-sidebar">
        <h2>Conversations</h2>
        <ConversationList
          conversations={conversations}
          selected={selectedConversation}
          onSelect={setSelectedConversation}
        />
      </div>
      <div className="chat-main">
        {selectedConversation ? (
          <ChatWindow
            conversation={selectedConversation}
            onSendMessage={handleSendMessage}
            api={api}
          />
        ) : (
          <div>Select a conversation</div>
        )}
      </div>
    </div>
  );
};

export default ChatApp;
```

#### `packages/miniapps/chat-miniapp/src/components/ChatWindow.tsx`

```typescript
import React, { useState, useEffect } from 'react';
import { useMessages } from '@xmtp/react-sdk';
import type { MiniappAPI } from '@internos/shared/types';
import { MessageList } from './MessageList';
import { MessageInput } from './MessageInput';

interface ChatWindowProps {
  conversation: any;
  onSendMessage: (content: string) => Promise<void>;
  api: MiniappAPI;
}

export const ChatWindow: React.FC<ChatWindowProps> = ({
  conversation,
  onSendMessage,
  api,
}) => {
  const { messages, isLoading, error } = useMessages(conversation);
  const [sending, setSending] = useState(false);

  const handleSend = async (content: string) => {
    try {
      setSending(true);
      await onSendMessage(content);
    } catch (error) {
      console.error('Failed to send message:', error);
    } finally {
      setSending(false);
    }
  };

  if (error) {
    return <div>Error loading messages: {error.message}</div>;
  }

  return (
    <div className="chat-window">
      <div className="chat-header">
        <h3>Chat with {conversation.peerAddress.slice(0, 6)}...{conversation.peerAddress.slice(-4)}</h3>
      </div>

      <MessageList
        messages={messages}
        isLoading={isLoading}
        currentAddress={api.wallet.address}
      />

      <MessageInput
        onSend={handleSend}
        disabled={sending}
      />
    </div>
  );
};
```

#### `packages/miniapps/chat-miniapp/src/components/MessageList.tsx`

```typescript
import React, { useRef, useEffect } from 'react';

interface MessageListProps {
  messages: any[];
  isLoading: boolean;
  currentAddress?: string;
}

export const MessageList: React.FC<MessageListProps> = ({
  messages,
  isLoading,
  currentAddress,
}) => {
  const messagesEndRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages]);

  if (isLoading) {
    return <div className="message-list loading">Loading messages...</div>;
  }

  return (
    <div className="message-list">
      {messages.map((message, index) => {
        const isOwn = message.senderAddress === currentAddress;
        return (
          <div
            key={message.id || index}
            className={`message ${isOwn ? 'own' : 'other'}`}
          >
            <div className="message-sender">
              {isOwn ? 'You' : message.senderAddress.slice(0, 6)}
            </div>
            <div className="message-content">
              {message.content}
            </div>
            <div className="message-time">
              {new Date(message.sent).toLocaleTimeString()}
            </div>
          </div>
        );
      })}
      <div ref={messagesEndRef} />
    </div>
  );
};
```

#### `packages/miniapps/chat-miniapp/src/components/MessageInput.tsx`

```typescript
import React, { useState, KeyboardEvent } from 'react';

interface MessageInputProps {
  onSend: (content: string) => Promise<void>;
  disabled?: boolean;
}

export const MessageInput: React.FC<MessageInputProps> = ({
  onSend,
  disabled = false,
}) => {
  const [message, setMessage] = useState('');

  const handleSend = async () => {
    if (!message.trim() || disabled) return;

    await onSend(message);
    setMessage('');
  };

  const handleKeyPress = (e: KeyboardEvent<HTMLTextAreaElement>) => {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      handleSend();
    }
  };

  return (
    <div className="message-input">
      <textarea
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        onKeyPress={handleKeyPress}
        placeholder="Type a message..."
        disabled={disabled}
        rows={3}
      />
      <button onClick={handleSend} disabled={disabled || !message.trim()}>
        Send
      </button>
    </div>
  );
};
```

### Miniapp con Funcionalidades Avanzadas de XMTP

#### Ejemplo: Group Chat Miniapp

```typescript
// packages/miniapps/group-chat-miniapp/src/hooks/useGroupChat.ts
import { useState, useEffect } from 'react';
import type { MiniappAPI } from '@internos/shared/types';

export const useGroupChat = (api: MiniappAPI) => {
  const [groups, setGroups] = useState<any[]>([]);
  const [loading, setLoading] = useState(false);

  const createGroup = async (memberAddresses: string[], groupName: string) => {
    try {
      setLoading(true);
      const client = api.xmtp.client;

      // Crear grupo usando XMTP SDK
      const group = await client.conversations.newGroup(memberAddresses, {
        name: groupName,
        imageUrl: '', // opcional
      });

      await loadGroups();
      return group;
    } catch (error) {
      console.error('Error creating group:', error);
      throw error;
    } finally {
      setLoading(false);
    }
  };

  const loadGroups = async () => {
    try {
      setLoading(true);
      const client = api.xmtp.client;
      const allConversations = await client.conversations.list();

      // Filtrar solo grupos (vs DMs 1:1)
      const groupConversations = allConversations.filter(
        conv => conv.type === 'group'
      );

      setGroups(groupConversations);
    } catch (error) {
      console.error('Error loading groups:', error);
    } finally {
      setLoading(false);
    }
  };

  const addMemberToGroup = async (groupId: string, memberAddress: string) => {
    try {
      const client = api.xmtp.client;
      const group = groups.find(g => g.id === groupId);

      if (!group) throw new Error('Group not found');

      await group.addMembers([memberAddress]);
      await loadGroups();
    } catch (error) {
      console.error('Error adding member:', error);
      throw error;
    }
  };

  const removeMemberFromGroup = async (groupId: string, memberAddress: string) => {
    try {
      const client = api.xmtp.client;
      const group = groups.find(g => g.id === groupId);

      if (!group) throw new Error('Group not found');

      await group.removeMembers([memberAddress]);
      await loadGroups();
    } catch (error) {
      console.error('Error removing member:', error);
      throw error;
    }
  };

  useEffect(() => {
    loadGroups();
  }, []);

  return {
    groups,
    loading,
    createGroup,
    addMemberToGroup,
    removeMemberFromGroup,
    refresh: loadGroups,
  };
};
```

### Miniapp con Reactions y Read Receipts

```typescript
// packages/miniapps/chat-miniapp/src/hooks/useMessageActions.ts
import { useState } from 'react';
import type { MiniappAPI } from '@internos/shared/types';

export const useMessageActions = (api: MiniappAPI, conversation: any) => {
  const [sending, setSending] = useState(false);

  const sendReaction = async (messageId: string, emoji: string) => {
    try {
      setSending(true);

      // Enviar reacción usando content type de XMTP
      await conversation.send({
        reaction: {
          reference: messageId,
          action: 'added',
          content: emoji,
        }
      }, {
        contentType: 'xmtp.org/reaction:1.0',
      });
    } catch (error) {
      console.error('Error sending reaction:', error);
      throw error;
    } finally {
      setSending(false);
    }
  };

  const sendReadReceipt = async (messageId: string) => {
    try {
      await conversation.send({
        reference: messageId,
      }, {
        contentType: 'xmtp.org/readReceipt:1.0',
      });
    } catch (error) {
      console.error('Error sending read receipt:', error);
    }
  };

  const sendReply = async (messageId: string, replyContent: string) => {
    try {
      setSending(true);

      await conversation.send({
        reference: messageId,
        content: {
          text: replyContent,
        },
      }, {
        contentType: 'xmtp.org/reply:1.0',
      });
    } catch (error) {
      console.error('Error sending reply:', error);
      throw error;
    } finally {
      setSending(false);
    }
  };

  const sendAttachment = async (file: File) => {
    try {
      setSending(true);

      // Subir archivo a almacenamiento (ej. IPFS, Pinata)
      const fileUrl = await uploadFile(file);

      await conversation.send({
        filename: file.name,
        mimeType: file.type,
        url: fileUrl,
      }, {
        contentType: 'xmtp.org/remoteAttachment:1.0',
      });
    } catch (error) {
      console.error('Error sending attachment:', error);
      throw error;
    } finally {
      setSending(false);
    }
  };

  return {
    sendReaction,
    sendReadReceipt,
    sendReply,
    sendAttachment,
    sending,
  };
};

// Helper para subir archivos
async function uploadFile(file: File): Promise<string> {
  // Implementar upload a IPFS, Pinata, u otro servicio
  // Retornar URL del archivo
  throw new Error('Not implemented');
}
```

---

## Ejemplos de Código

### Inicialización Completa del Sistema

```typescript
// packages/baseapp/src/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';
import './index.css';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

### Wallet Provider con Web3

```typescript
// packages/baseapp/src/providers/WalletProvider.tsx
import React, { createContext, useContext, useState, ReactNode } from 'react';
import { BrowserProvider, JsonRpcSigner } from 'ethers';

interface WalletContextType {
  address: string | null;
  signer: JsonRpcSigner | null;
  connect: () => Promise<void>;
  disconnect: () => void;
  isConnected: boolean;
}

const WalletContext = createContext<WalletContextType | null>(null);

export const WalletProvider: React.FC<{ children: ReactNode }> = ({ children }) => {
  const [address, setAddress] = useState<string | null>(null);
  const [signer, setSigner] = useState<JsonRpcSigner | null>(null);

  const connect = async () => {
    if (!window.ethereum) {
      alert('MetaMask not installed');
      return;
    }

    try {
      const provider = new BrowserProvider(window.ethereum);
      const accounts = await provider.send('eth_requestAccounts', []);
      const signer = await provider.getSigner();

      setAddress(accounts[0]);
      setSigner(signer);
    } catch (error) {
      console.error('Error connecting wallet:', error);
    }
  };

  const disconnect = () => {
    setAddress(null);
    setSigner(null);
  };

  const value: WalletContextType = {
    address,
    signer,
    connect,
    disconnect,
    isConnected: !!address,
  };

  return (
    <WalletContext.Provider value={value}>
      {children}
    </WalletContext.Provider>
  );
};

export const useWallet = () => {
  const context = useContext(WalletContext);
  if (!context) {
    throw new Error('useWallet must be used within WalletProvider');
  }
  return context;
};
```

### Conectar XMTP con Wallet

```typescript
// packages/baseapp/src/components/ConnectXMTP.tsx
import React from 'react';
import { useXMTP } from '../providers/XMTPProvider';
import { useWallet } from '../providers/WalletProvider';

export const ConnectXMTP: React.FC = () => {
  const { client, initialize, isLoading, error } = useXMTP();
  const { signer, isConnected, connect: connectWallet } = useWallet();

  const handleConnect = async () => {
    if (!isConnected) {
      await connectWallet();
      return;
    }

    if (!signer) {
      console.error('No signer available');
      return;
    }

    try {
      await initialize(signer);
    } catch (err) {
      console.error('Failed to initialize XMTP:', err);
    }
  };

  if (client) {
    return (
      <div className="xmtp-status connected">
        XMTP Connected
      </div>
    );
  }

  return (
    <div className="xmtp-status">
      <button onClick={handleConnect} disabled={isLoading}>
        {isLoading ? 'Connecting...' : 'Connect XMTP'}
      </button>
      {error && <div className="error">{error.message}</div>}
    </div>
  );
};
```

### Stream de Mensajes en Tiempo Real

```typescript
// packages/miniapps/chat-miniapp/src/hooks/useMessageStream.ts
import { useEffect, useState } from 'react';
import type { MiniappAPI } from '@internos/shared/types';

export const useMessageStream = (api: MiniappAPI, conversationId: string) => {
  const [newMessages, setNewMessages] = useState<any[]>([]);

  useEffect(() => {
    const client = api.xmtp.client;
    if (!client) return;

    let stream: any;

    const startStream = async () => {
      try {
        // Stream de mensajes de todas las conversaciones
        stream = await client.conversations.streamAllMessages();

        for await (const message of stream) {
          if (message.conversationId === conversationId) {
            setNewMessages(prev => [...prev, message]);
          }
        }
      } catch (error) {
        console.error('Error in message stream:', error);
      }
    };

    startStream();

    return () => {
      stream?.return?.(); // Cerrar stream al desmontar
    };
  }, [conversationId, api.xmtp.client]);

  return newMessages;
};
```

---

## Best Practices

### 1. Seguridad

- **Validación de permisos**: Verificar siempre que la miniapp tenga los permisos necesarios antes de ejecutar acciones
- **Sanitización de inputs**: Validar y sanitizar todos los inputs del usuario
- **Aislamiento**: Cada miniapp debe estar aislada y no poder acceder directamente a otras miniapps
- **CSP (Content Security Policy)**: Implementar políticas de seguridad de contenido

```typescript
// Ejemplo de validación de permisos
function checkPermission(miniappId: string, permission: string): boolean {
  const miniapp = miniappRegistry.getById(miniappId);
  if (!miniapp) return false;

  return miniapp.manifest.permissions.includes(permission as any);
}

// Uso en MiniappAPI
const api: MiniappAPI = {
  xmtp: {
    sendMessage: async (to: string, content: any) => {
      if (!checkPermission(miniappId, 'xmtp:write')) {
        throw new Error('Permission denied: xmtp:write');
      }
      // ... resto de la implementación
    },
  },
};
```

### 2. Performance

- **Lazy Loading**: Cargar miniapps solo cuando se necesitan
- **Code Splitting**: Dividir código en chunks más pequeños
- **Memoización**: Usar React.memo, useMemo, useCallback apropiadamente
- **Virtualización**: Para listas largas de mensajes, usar virtualización

```typescript
// Ejemplo de lazy loading de miniapps
const ChatMiniapp = React.lazy(() => import('@internos/miniapps/chat-miniapp'));

// En el loader
<Suspense fallback={<LoadingSpinner />}>
  <ChatMiniapp api={api} />
</Suspense>
```

### 3. Gestión de Estado

- **Context API**: Para estado compartido dentro de la miniapp
- **Estado local**: Para UI state que no necesita persistirse
- **LocalStorage**: Para datos que deben persistir entre sesiones (a través de api.storage)

```typescript
// Ejemplo de persistencia de preferencias
const savePreferences = async (preferences: any) => {
  await api.storage.set('preferences', preferences);
};

const loadPreferences = async () => {
  return await api.storage.get('preferences');
};
```

### 4. Manejo de Errores

- **Error Boundaries**: Implementar error boundaries para cada miniapp
- **Graceful degradation**: Manejar casos donde XMTP no esté disponible
- **User feedback**: Mostrar mensajes claros al usuario

```typescript
// Error Boundary para miniapps
class MiniappErrorBoundary extends React.Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Miniapp error:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="miniapp-error">
          <h2>Something went wrong</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

### 5. Testing

- **Unit tests**: Para funciones y hooks individuales
- **Integration tests**: Para flujos completos de miniapps
- **E2E tests**: Para casos de uso críticos

```typescript
// Ejemplo de test de hook
import { renderHook, waitFor } from '@testing-library/react';
import { useMessageStream } from './useMessageStream';

describe('useMessageStream', () => {
  it('should stream new messages', async () => {
    const mockApi = {
      xmtp: {
        client: mockXMTPClient,
      },
    };

    const { result } = renderHook(() =>
      useMessageStream(mockApi as any, 'conv-123')
    );

    // Simular mensaje nuevo
    mockXMTPClient.emit('message', { conversationId: 'conv-123', content: 'Hi' });

    await waitFor(() => {
      expect(result.current.length).toBe(1);
    });
  });
});
```

### 6. Comunicación entre Miniapps

- **Event Bus**: Sistema de eventos para comunicación indirecta
- **Shared State**: Para datos que múltiples miniapps necesitan acceder
- **Evitar acoplamiento**: Las miniapps no deben depender directamente unas de otras

```typescript
// Event bus simple
class EventBus {
  private listeners: Map<string, Set<Function>> = new Map();

  on(event: string, callback: Function) {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }
    this.listeners.get(event)!.add(callback);

    return () => this.off(event, callback);
  }

  off(event: string, callback: Function) {
    this.listeners.get(event)?.delete(callback);
  }

  emit(event: string, data?: any) {
    this.listeners.get(event)?.forEach(callback => callback(data));
  }
}

export const eventBus = new EventBus();

// Uso en MiniappAPI
const api: MiniappAPI = {
  // ... otros métodos
  events: {
    on: (event: string, callback: Function) => eventBus.on(event, callback),
    emit: (event: string, data?: any) => eventBus.emit(event, data),
  },
};
```

### 7. Versionado y Compatibilidad

- **Semantic versioning**: Para miniapps y la baseapp
- **API versioning**: Versionar la MiniappAPI
- **Deprecation warnings**: Avisar cuando APIs antiguas serán removidas

```typescript
// Ejemplo de compatibilidad con versiones
interface MiniappManifest {
  id: string;
  version: string;
  minBaseAppVersion: string; // Versión mínima requerida de baseapp
  // ... otros campos
}

function isCompatible(miniapp: MiniappManifest, baseAppVersion: string): boolean {
  // Comparar versiones semánticas
  return compareVersions(baseAppVersion, miniapp.minBaseAppVersion) >= 0;
}
```

---

## Referencias

### Documentación XMTP

- [XMTP Official Website](https://xmtp.org)
- [XMTP JavaScript SDK - GitHub](https://github.com/xmtp/xmtp-js)
- [XMTP React SDK - NPM](https://www.npmjs.com/package/@xmtp/react-sdk)
- [XMTP Browser SDK - NPM](https://www.npmjs.com/package/@xmtp/browser-sdk)
- [XMTP Node SDK - GitHub](https://github.com/xmtp/xmtp-js/tree/main/sdks/node-sdk)
- [XMTP Agent SDK - NPM](https://www.npmjs.com/package/@xmtp/agent-sdk)
- [XMTP Protocol Overview](https://docs.xmtp.org/protocol/overview)
- [XMTP Security Properties](https://docs.xmtp.org/protocol/security)

### Arquitecturas de Micro Frontends

- [Micro Frontends Official](https://micro-frontends.org/)
- [Module Federation with Webpack](https://malcolmkee.com/blog/a-plugin-based-frontend-with-module-federation/)
- [Nx - Micro Frontend Architecture](https://nx.dev/docs/technologies/module-federation/concepts/micro-frontend-architecture)
- [The Micro-Frontend Architecture Handbook](https://www.freecodecamp.org/news/complete-micro-frontends-guide/)
- [Comprehensive Guide to Micro Frontends](https://medium.com/appfoster/a-comprehensive-guide-to-micro-frontend-architecture-cc0e31e0c053)
- [Micro Frontend Best Practices](https://www.xenonstack.com/insights/micro-frontend-architecture)

### Content Types y Extensibilidad

Los content types de XMTP permiten enviar diferentes tipos de mensajes estructurados. Puedes crear tus propios content types personalizados.

### Ejemplos y Quickstarts

- [XMTP Quickstart PWA with Privy](https://github.com/humanagent/xmtp-quickstart-pwa-privy)
- [XMTP Example Chat React](https://github.com/robo-kitten/xmtp-example-chat-react)

---

## Próximos Pasos Sugeridos

1. **Inicializar el Proyecto**
   - Crear estructura de monorepo con pnpm/yarn workspaces o Turborepo
   - Configurar TypeScript y build tools

2. **Implementar BaseApp**
   - Crear componentes core (Registry, Loader, Providers)
   - Configurar routing y navegación
   - Implementar sistema de permisos

3. **Desarrollar Primera Miniapp**
   - Chat básico 1:1 con XMTP
   - Implementar envío y recepción de mensajes
   - Añadir UI básica

4. **Extender Funcionalidad**
   - Grupos de chat
   - Reactions y read receipts
   - Attachments
   - Notificaciones

5. **Testing y Optimización**
   - Tests unitarios y de integración
   - Performance optimization
   - Error handling

6. **Documentación**
   - Guía de desarrollo de miniapps
   - API reference
   - Ejemplos y tutoriales

---

**Autor**: Claude AI
**Fecha**: 2025-11-29
**Versión**: 1.0.0
