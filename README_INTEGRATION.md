# Guia de Integração - Day Trading Bot

Este documento descreve como configurar e usar as novas funcionalidades implementadas.

## 📊 Dashboard Frontend

O dashboard está disponível em `/dashboard` e inclui:

### Funcionalidades
- **Visualização de Configurações**: Gerencie todos os bots configurados
- **Histórico de Trades**: Visualize todas as negociações executadas
- **Gráficos de Performance**: Acompanhe P&L acumulado e métricas
- **Controles do Bot**: Ative/desative bots individualmente

### Como Acessar
1. Faça login no sistema
2. Navegue para `/dashboard` ou clique em "Dashboard" na página inicial
3. Use as abas para navegar entre diferentes seções

## 🔌 Integração com Corretoras Reais

### Binance

#### Configuração
1. Obtenha suas credenciais da API Binance:
   - Acesse https://www.binance.com/en/my/settings/api-management
   - Crie uma nova API Key
   - Salve a API Key e Secret Key

2. Configure as variáveis de ambiente:
```bash
BINANCE_API_KEY=sua_api_key
BINANCE_API_SECRET=sua_secret_key
```

3. No dashboard, configure o broker:
   - Selecione o bot
   - Configure o broker como "BINANCE"
   - Insira suas credenciais (opcional, se já configuradas via env)

#### Instalação de Dependências Python
```bash
pip install python-binance
```

#### Uso
O módulo `broker_integration.py` fornece a classe `BinanceBroker`:
```python
from broker_integration import BrokerFactory, BrokerType

broker = BrokerFactory.create_broker(BrokerType.BINANCE)
if broker.connect():
    order = BrokerOrder(
        symbol="BTCUSDT",
        side="BUY",
        quantity=0.001,
        order_type="MARKET"
    )
    result = broker.place_order(order)
```

### Alpaca

#### Configuração
1. Obtenha suas credenciais da API Alpaca:
   - Acesse https://app.alpaca.markets/paper/dashboard/overview
   - Vá em "API Keys"
   - Crie uma nova API Key

2. Configure as variáveis de ambiente:
```bash
ALPACA_API_KEY=sua_api_key
ALPACA_API_SECRET=sua_secret_key
```

3. No dashboard, configure o broker:
   - Selecione o bot
   - Configure o broker como "ALPACA"
   - Marque "Paper Trading" para usar conta de teste
   - Insira suas credenciais

#### Instalação de Dependências Python
```bash
pip install alpaca-trade-api
```

#### Uso
```python
from broker_integration import BrokerFactory, BrokerType

broker = BrokerFactory.create_broker(BrokerType.ALPACA, paper=True)
if broker.connect():
    order = BrokerOrder(
        symbol="AAPL",
        side="BUY",
        quantity=1,
        order_type="MARKET"
    )
    result = broker.place_order(order)
```

### Modo Simulado
Se nenhuma credencial estiver configurada, o sistema usa automaticamente o modo simulado para testes.

## 📧 Sistema de Notificações

### Email

#### Configuração
1. Configure as variáveis de ambiente:
```bash
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
EMAIL_FROM=seu_email@gmail.com
EMAIL_PASSWORD=sua_senha_app
EMAIL_TO=destinatario@email.com
```

2. Para Gmail, você precisa:
   - Ativar "Senhas de app" em https://myaccount.google.com/apppasswords
   - Usar a senha de app gerada como `EMAIL_PASSWORD`

3. No dashboard, configure notificações:
   - Selecione o bot
   - Configure notificações por email
   - Defina quais eventos deseja receber

#### Eventos Notificados
- **Trade Aberto**: Quando o bot abre uma nova posição
- **Trade Fechado**: Quando uma posição é fechada
- **Stop-Loss**: Quando o stop-loss é ativado
- **Take-Profit**: Quando o take-profit é ativado
- **Erros Críticos**: Quando há erros no sistema

### SMS (Twilio)

#### Configuração
1. Crie uma conta no Twilio:
   - Acesse https://www.twilio.com/
   - Crie uma conta gratuita
   - Obtenha Account SID e Auth Token

2. Configure as variáveis de ambiente:
```bash
TWILIO_ACCOUNT_SID=seu_account_sid
TWILIO_AUTH_TOKEN=seu_auth_token
TWILIO_PHONE_FROM=+5511999999999
TWILIO_PHONE_TO=+5511888888888
```

3. No dashboard, configure notificações SMS

#### Instalação de Dependências Python
```bash
pip install twilio
```

### Uso Programático

```python
from notifications import NotificationManager, get_notification_manager

manager = get_notification_manager()

# Notificar trade aberto
manager.notify_trade_opened("WINM25", "BUY", 120000.0, 1)

# Notificar stop-loss
manager.notify_stop_loss("WINM25", 120000.0, 117600.0, -2400.0)

# Notificar take-profit
manager.notify_take_profit("WINM25", 120000.0, 123600.0, 3600.0)

# Notificar erro
manager.notify_error("Erro ao conectar com a API")
```

## 🔧 Integração no Código do Bot

Para integrar notificações e brokers no seu bot de trading:

```python
from broker_integration import BrokerFactory, BrokerType
from notifications import get_notification_manager
from risk_management import RiskManager, OrderExecutor

# Configurar broker
broker = BrokerFactory.create_broker(BrokerType.BINANCE)
broker.connect()

# Configurar notificações
notifications = get_notification_manager()

# Quando abrir trade
order = broker.place_order(broker_order)
notifications.notify_trade_opened(symbol, direction, price, quantity)

# Quando fechar trade
if reason == "STOP_LOSS":
    notifications.notify_stop_loss(symbol, entry_price, exit_price, loss)
elif reason == "TAKE_PROFIT":
    notifications.notify_take_profit(symbol, entry_price, exit_price, profit)
else:
    notifications.notify_trade_closed(symbol, pnl, pnl_percentage, reason)
```

## 📝 Variáveis de Ambiente Completas

Crie um arquivo `.env` na raiz do projeto:

```bash
# Database
DATABASE_URL=mysql://user:password@localhost:3306/daytrade_bot

# Binance
BINANCE_API_KEY=your_binance_api_key
BINANCE_API_SECRET=your_binance_secret

# Alpaca
ALPACA_API_KEY=your_alpaca_api_key
ALPACA_API_SECRET=your_alpaca_secret

# Email
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
EMAIL_FROM=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
EMAIL_TO=recipient@email.com

# SMS (Twilio)
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_FROM=+5511999999999
TWILIO_PHONE_TO=+5511888888888
```

## ⚠️ Segurança

- **NUNCA** commite credenciais no código
- Use variáveis de ambiente para todas as credenciais
- Para produção, use um gerenciador de segredos (AWS Secrets Manager, Azure Key Vault, etc.)
- Ative 2FA nas contas das corretoras
- Use contas de teste (paper trading) para desenvolvimento

## 🚀 Próximos Passos

1. Configure as credenciais das corretoras
2. Configure as notificações (email/SMS)
3. Teste em modo simulado primeiro
4. Execute backtests antes de ativar bots reais
5. Monitore os logs e notificações

## 📚 Documentação Adicional

- [Binance API Docs](https://binance-docs.github.io/apidocs/)
- [Alpaca API Docs](https://alpaca.markets/docs/)
- [Twilio SMS Docs](https://www.twilio.com/docs/sms)

