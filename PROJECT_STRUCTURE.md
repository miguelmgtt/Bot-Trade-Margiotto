# Estrutura Completa do Projeto Day Trading Bot

## 📂 Árvore de Diretórios Completa

```
daytrade_bot/
│
├── 📁 client/                          # Frontend React + Vite
│   ├── index.html                      # HTML principal
│   ├── public/                         # Arquivos estáticos
│   └── src/
│       ├── _core/
│       │   └── hooks/
│       │       └── useAuth.ts          # Hook de autenticação
│       │
│       ├── components/
│       │   ├── dashboard/              # Componentes do Dashboard
│       │   │   ├── BotConfigs.tsx      # Lista de configurações
│       │   │   ├── BotConfigDialog.tsx # Dialog de criação/edição
│       │   │   ├── BotControls.tsx     # Controles de ativação
│       │   │   ├── TradesHistory.tsx   # Histórico de trades
│       │   │   └── PerformanceChart.tsx # Gráficos de performance
│       │   │
│       │   ├── ui/                      # Componentes UI (Radix UI)
│       │   │   ├── accordion.tsx
│       │   │   ├── alert.tsx
│       │   │   ├── alert-dialog.tsx
│       │   │   ├── badge.tsx
│       │   │   ├── button.tsx
│       │   │   ├── card.tsx
│       │   │   ├── dialog.tsx
│       │   │   ├── input.tsx
│       │   │   ├── label.tsx
│       │   │   ├── select.tsx
│       │   │   ├── switch.tsx
│       │   │   ├── table.tsx
│       │   │   ├── tabs.tsx
│       │   │   ├── toast.tsx
│       │   │   └── ... (outros componentes UI)
│       │   │
│       │   ├── AIChatBox.tsx
│       │   ├── DashboardLayout.tsx
│       │   ├── ErrorBoundary.tsx
│       │   └── Map.tsx
│       │
│       ├── contexts/
│       │   └── ThemeContext.tsx        # Contexto de tema
│       │
│       ├── hooks/
│       │   ├── useComposition.ts
│       │   ├── useMobile.tsx
│       │   └── usePersistFn.ts
│       │
│       ├── lib/
│       │   ├── trpc.ts                  # Cliente tRPC
│       │   └── utils.ts                # Utilitários
│       │
│       ├── pages/
│       │   ├── Dashboard.tsx            # Dashboard principal
│       │   ├── Home.tsx                # Página inicial
│       │   ├── NotFound.tsx             # Página 404
│       │   └── ComponentShowcase.tsx
│       │
│       ├── App.tsx                      # Componente raiz
│       ├── main.tsx                     # Entry point
│       ├── index.css                    # Estilos globais
│       └── const.ts                     # Constantes
│
├── 📁 server/                           # Backend Node.js + Express
│   ├── _core/
│   │   ├── index.ts                    # Servidor Express principal
│   │   ├── trpc.ts                     # Configuração tRPC
│   │   ├── context.ts                  # Contexto tRPC
│   │   ├── cookies.ts                  # Gerenciamento de cookies
│   │   ├── env.ts                      # Variáveis de ambiente
│   │   ├── oauth.ts                    # Autenticação OAuth
│   │   ├── vite.ts                     # Configuração Vite (dev)
│   │   ├── systemRouter.ts             # Rotas do sistema
│   │   ├── dataApi.ts
│   │   ├── imageGeneration.ts
│   │   ├── llm.ts
│   │   ├── map.ts
│   │   ├── notification.ts
│   │   ├── sdk.ts
│   │   ├── storage.ts
│   │   ├── voiceTranscription.ts
│   │   └── types/
│   │       ├── cookie.d.ts
│   │       └── manusTypes.ts
│   │
│   ├── routers.ts                      # Rotas tRPC principais
│   ├── db.ts                           # Funções de banco de dados
│   └── storage.ts                      # Gerenciamento de storage
│
├── 📁 scripts/
│   └── bot/                            # Módulos Python
│       ├── data_collector.py            # Coleta de dados (yfinance)
│       ├── trading_strategy.py          # Estratégias de trading
│       ├── risk_management.py           # Gerenciamento de risco
│       ├── backtester.py               # Engine de backtesting
│       ├── broker_integration.py       # Integração com corretoras
│       └── notifications.py             # Sistema de notificações
│
├── 📁 drizzle/                         # Schema e migrações do banco
│   ├── schema.ts                       # Definição de tabelas
│   ├── relations.ts                   # Relações entre tabelas
│   ├── migrations/                     # Migrações do banco
│   ├── meta/                           # Metadados do Drizzle
│   │   ├── _journal.json
│   │   ├── 0000_snapshot.json
│   │   └── 0001_snapshot.json
│   └── 0000_fast_bucky.sql             # SQL de migração
│
├── 📁 shared/                          # Código compartilhado
│   ├── _core/
│   │   └── errors.ts                   # Erros compartilhados
│   ├── const.ts                        # Constantes compartilhadas
│   └── types.ts                        # Tipos compartilhados
│
├── 📁 patches/                         # Patches de dependências
│   └── wouter@3.7.1.patch
│
├── 📄 Arquivos de Configuração
│   ├── package.json                    # Dependências Node.js
│   ├── pnpm-lock.yaml                  # Lock file do pnpm
│   ├── tsconfig.json                   # Configuração TypeScript
│   ├── vite.config.ts                  # Configuração Vite
│   ├── vite.config.ts.bak              # Backup do Vite config
│   ├── vitest.config.ts                # Configuração Vitest
│   ├── drizzle.config.ts               # Configuração Drizzle
│   ├── components.json                  # Configuração de componentes
│   ├── .prettierrc                     # Configuração Prettier
│   ├── .prettierignore                 # Ignore do Prettier
│   ├── .gitignore                      # Ignore do Git
│   └── .env.example                     # Exemplo de variáveis de ambiente
│
└── 📄 Documentação
    ├── README.md                       # Documentação principal
    ├── BOT_README.md                   # Documentação técnica
    ├── README_INTEGRATION.md           # Guia de integração
    ├── PROJECT_STRUCTURE.md             # Este arquivo
    └── todo.md                         # Lista de tarefas
```

## 📊 Estatísticas do Projeto

### Frontend (React + TypeScript)
- **Páginas**: 4 (Home, Dashboard, NotFound, ComponentShowcase)
- **Componentes Dashboard**: 5
- **Componentes UI**: 50+
- **Hooks Customizados**: 3
- **Contextos**: 1 (Theme)

### Backend (Node.js + TypeScript)
- **Rotas tRPC**: 15+
- **Funções de Banco**: 10+
- **Módulos Core**: 15+

### Python
- **Módulos**: 6
- **Classes**: 15+
- **Estratégias**: 4 (MA, Bollinger, RSI, Combinada)

### Banco de Dados
- **Tabelas**: 6
- **Relacionamentos**: Múltiplos

## 🔑 Arquivos Principais

### Frontend
- `client/src/pages/Dashboard.tsx` - Dashboard principal
- `client/src/components/dashboard/*` - Componentes do dashboard
- `client/src/App.tsx` - Roteamento principal

### Backend
- `server/_core/index.ts` - Servidor Express
- `server/routers.ts` - Rotas tRPC
- `server/db.ts` - Funções de banco

### Python
- `scripts/bot/data_collector.py` - Coleta de dados
- `scripts/bot/trading_strategy.py` - Estratégias
- `scripts/bot/risk_management.py` - Gerenciamento de risco
- `scripts/bot/backtester.py` - Backtesting
- `scripts/bot/broker_integration.py` - Integração com corretoras
- `scripts/bot/notifications.py` - Notificações

### Configuração
- `package.json` - Dependências Node.js
- `drizzle/schema.ts` - Schema do banco
- `.env.example` - Variáveis de ambiente

## 🎯 Funcionalidades por Módulo

### Dashboard Frontend
- ✅ Visualização de configurações
- ✅ Histórico de trades
- ✅ Gráficos de performance
- ✅ Controles de ativação
- ✅ Estatísticas em tempo real

### Backend API
- ✅ CRUD de configurações
- ✅ Consulta de trades
- ✅ Consulta de logs
- ✅ Resultados de backtest
- ✅ Configuração de brokers
- ✅ Configuração de notificações

### Módulos Python
- ✅ Coleta de dados (yfinance)
- ✅ Indicadores técnicos
- ✅ Estratégias de trading
- ✅ Gerenciamento de risco
- ✅ Backtesting
- ✅ Integração com corretoras
- ✅ Sistema de notificações

## 📦 Dependências Principais

### Frontend
- React 19.1.1
- TypeScript 5.9.3
- Vite 7.1.7
- tRPC 11.6.0
- React Query 5.90.2
- Recharts 2.15.2
- Radix UI (componentes)
- Tailwind CSS 4.1.14
- Lucide React (ícones)

### Backend
- Express 4.21.2
- tRPC Server 11.6.0
- Drizzle ORM 0.44.5
- MySQL2 3.15.0
- Zod 4.1.12

### Python
- yfinance 0.0.6
- pandas 0.0.3
- numpy 0.0.1
- python-binance (opcional)
- alpaca-trade-api (opcional)
- twilio (opcional)

## 🚀 Como Executar

1. **Instalar dependências**:
   ```bash
   pnpm install
   pip install yfinance pandas numpy
   ```

2. **Configurar banco de dados**:
   ```bash
   pnpm db:push
   ```

3. **Configurar variáveis de ambiente**:
   ```bash
   cp .env.example .env
   # Edite o .env com suas credenciais
   ```

4. **Iniciar servidor**:
   ```bash
   pnpm dev
   ```

5. **Acessar**:
   - Frontend: http://localhost:3000
   - Dashboard: http://localhost:3000/dashboard

---

**Última atualização**: 2025-01-27

