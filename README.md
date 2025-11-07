# Day Trading Bot - Sistema Completo

Sistema completo de day trading automatizado para o mercado brasileiro (B3) com dashboard web, integração com corretoras reais e sistema de notificações.

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Instalação](#instalação)
- [Configuração](#configuração)
- [Uso](#uso)
- [Funcionalidades](#funcionalidades)
- [Documentação](#documentação)

## 🎯 Visão Geral

Este projeto é um sistema completo de day trading automatizado que inclui:

- **Frontend React**: Dashboard web completo para gerenciar bots
- **Backend Node.js/TypeScript**: API REST com tRPC
- **Módulos Python**: Estratégias de trading, gerenciamento de risco, backtesting
- **Integração com Corretoras**: Binance e Alpaca APIs
- **Sistema de Notificações**: Email e SMS (Twilio)
- **Banco de Dados**: MySQL/TiDB com Drizzle ORM

## 📁 Estrutura do Projeto

```
daytrade_bot/
├── client/                      # Frontend React
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx   # Dashboard principal
│   │   │   ├── Home.tsx        # Página inicial
│   │   │   └── NotFound.tsx
│   │   ├── components/
│   │   │   ├── dashboard/      # Componentes do dashboard
│   │   │   │   ├── BotConfigs.tsx
│   │   │   │   ├── BotConfigDialog.tsx
│   │   │   │   ├── BotControls.tsx
│   │   │   │   ├── TradesHistory.tsx
│   │   │   │   └── PerformanceChart.tsx
│   │   │   └── ui/             # Componentes UI (Radix UI)
│   │   ├── lib/
│   │   │   └── trpc.ts         # Cliente tRPC
│   │   └── main.tsx
│   └── index.html
│
├── server/                      # Backend Node.js
│   ├── _core/
│   │   ├── index.ts            # Servidor Express
│   │   ├── trpc.ts             # Configuração tRPC
│   │   ├── context.ts          # Contexto tRPC
│   │   └── oauth.ts            # Autenticação OAuth
│   ├── routers.ts              # Rotas tRPC
│   └── db.ts                   # Funções de banco de dados
│
├── scripts/
│   └── bot/                     # Módulos Python
│       ├── data_collector.py    # Coleta de dados
│       ├── trading_strategy.py  # Estratégias de trading
│       ├── risk_management.py   # Gerenciamento de risco
│       ├── backtester.py       # Engine de backtesting
│       ├── broker_integration.py # Integração com corretoras
│       └── notifications.py    # Sistema de notificações
│
├── drizzle/                     # Schema do banco de dados
│   ├── schema.ts               # Definição de tabelas
│   └── migrations/             # Migrações do banco
│
├── shared/                      # Código compartilhado
│   └── const.ts
│
├── package.json                 # Dependências Node.js
├── tsconfig.json                # Configuração TypeScript
├── vite.config.ts               # Configuração Vite
├── drizzle.config.ts            # Configuração Drizzle
├── BOT_README.md                # Documentação técnica
├── README_INTEGRATION.md        # Guia de integração
└── README.md                    # Este arquivo
```

## 🚀 Instalação

### Pré-requisitos

- Node.js 22+
- Python 3.11+
- MySQL/TiDB
- pnpm (gerenciador de pacotes)

### Passo 1: Clonar/Configurar o Projeto

```bash
cd c:\Users\migue\Downloads\daytrade_bot
```

### Passo 2: Instalar Dependências Node.js

```bash
pnpm install
```

### Passo 3: Instalar Dependências Python

```bash
pip install yfinance pandas numpy
```

Para integração com corretoras (opcional):
```bash
pip install python-binance alpaca-trade-api twilio
```

### Passo 4: Configurar Banco de Dados

1. Crie um banco de dados MySQL:
```sql
CREATE DATABASE daytrade_bot;
```

2. Configure a variável de ambiente `DATABASE_URL` no arquivo `.env`

3. Execute as migrações:
```bash
pnpm db:push
```

### Passo 5: Configurar Variáveis de Ambiente

Copie o arquivo `.env.example` para `.env` e configure as variáveis:

```bash
cp .env.example .env
```

Edite o arquivo `.env` com suas credenciais.

## ⚙️ Configuração

### Arquivo .env

Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:

```bash
# Database
DATABASE_URL=mysql://user:password@localhost:3306/daytrade_bot

# OAuth (se necessário)
VITE_APP_ID=your_app_id
VITE_OAUTH_PORTAL_URL=your_oauth_url
JWT_SECRET=your_jwt_secret
OAUTH_SERVER_URL=your_oauth_server

# Binance (opcional)
BINANCE_API_KEY=your_binance_api_key
BINANCE_API_SECRET=your_binance_secret

# Alpaca (opcional)
ALPACA_API_KEY=your_alpaca_api_key
ALPACA_API_SECRET=your_alpaca_secret

# Email (opcional)
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
EMAIL_FROM=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
EMAIL_TO=recipient@email.com

# SMS Twilio (opcional)
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_FROM=+5511999999999
TWILIO_PHONE_TO=+5511888888888
```

## 🎮 Uso

### Desenvolvimento

Inicie o servidor de desenvolvimento:

```bash
pnpm dev
```

O servidor estará disponível em `http://localhost:3000`

### Produção

1. Build do projeto:
```bash
pnpm build
```

2. Inicie o servidor:
```bash
pnpm start
```

### Acessar o Dashboard

1. Acesse `http://localhost:3000`
2. Faça login (OAuth)
3. Navegue para `/dashboard`

## ✨ Funcionalidades

### Dashboard Frontend

- ✅ Visualização de configurações do bot
- ✅ Histórico de trades com filtros
- ✅ Gráficos de performance (Recharts)
- ✅ Controles para ativar/desativar bots
- ✅ Estatísticas em tempo real

### Integração com Corretoras

- ✅ Binance API
- ✅ Alpaca API
- ✅ Modo simulado para testes

### Sistema de Notificações

- ✅ Notificações por email (SMTP)
- ✅ Notificações por SMS (Twilio)
- ✅ Eventos: Trade aberto/fechado, Stop-loss, Take-profit, Erros

### Módulos Python

- ✅ Coleta de dados (yfinance)
- ✅ Estratégias de trading (MA, Bollinger, RSI, Combinada)
- ✅ Gerenciamento de risco
- ✅ Engine de backtesting

## 📚 Documentação

- **BOT_README.md**: Documentação técnica completa do projeto
- **README_INTEGRATION.md**: Guia de integração com corretoras e notificações
- **README.md**: Este arquivo (visão geral)

## 🔧 Scripts Disponíveis

```bash
pnpm dev          # Inicia servidor de desenvolvimento
pnpm build        # Build para produção
pnpm start        # Inicia servidor de produção
pnpm check        # Verifica tipos TypeScript
pnpm format       # Formata código com Prettier
pnpm test         # Executa testes
pnpm db:push      # Executa migrações do banco
```

## 🗄️ Banco de Dados

### Tabelas

- `users`: Usuários do sistema
- `bot_config`: Configurações dos bots
- `price_history`: Histórico de preços
- `trades`: Negociações executadas
- `bot_logs`: Logs do bot
- `back_test_results`: Resultados de backtests

## 🔐 Segurança

- ⚠️ **NUNCA** commite credenciais no código
- Use variáveis de ambiente para todas as credenciais
- Para produção, use um gerenciador de segredos
- Ative 2FA nas contas das corretoras
- Use contas de teste (paper trading) para desenvolvimento

## 🐛 Troubleshooting

### Erro de conexão com banco de dados

Verifique se:
- O MySQL está rodando
- A `DATABASE_URL` está correta
- O banco de dados foi criado
- As migrações foram executadas

### Erro ao instalar dependências Python

Certifique-se de ter Python 3.11+ instalado:
```bash
python --version
```

### Erro ao acessar o dashboard

Verifique se:
- O servidor está rodando (`pnpm dev`)
- As variáveis de ambiente OAuth estão configuradas
- O banco de dados está acessível

## 📝 Licença

MIT

## 👥 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Faça um fork do projeto
2. Crie uma branch para sua feature
3. Commit suas mudanças
4. Push para a branch
5. Abra um Pull Request

## 📞 Suporte

Para dúvidas ou problemas, abra uma issue no repositório.

---

**Desenvolvido com ❤️ para traders brasileiros**

