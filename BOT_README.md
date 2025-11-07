# Bot de Day Trading - Índice Futuro B3

Um bot de negociação automatizado para day trading no Mini-Índice Futuro (WIN) da B3, desenvolvido em Python com interface web em Node.js/React.

## Arquitetura do Projeto

```
daytrade_bot/
├── client/                    # Frontend React
│   └── src/
│       ├── pages/            # Páginas da aplicação
│       ├── components/       # Componentes reutilizáveis
│       └── App.tsx          # Roteamento principal
├── server/                    # Backend Node.js/Express
│   ├── routers.ts           # Rotas tRPC
│   ├── db.ts                # Funções de banco de dados
│   └── _core/               # Infraestrutura
├── scripts/bot/              # Módulos Python do bot
│   ├── data_collector.py    # Coleta de dados
│   ├── trading_strategy.py  # Estratégias de negociação
│   ├── risk_management.py   # Gerenciamento de risco
│   └── backtester.py        # Engine de backtesting
├── drizzle/                  # Schema do banco de dados
│   └── schema.ts            # Definição de tabelas
└── package.json             # Dependências do projeto
```

## Banco de Dados

O projeto utiliza MySQL/TiDB com as seguintes tabelas:

### `users`
Tabela de usuários com autenticação OAuth.

### `bot_config`
Armazena configurações de cada bot:
- `symbol`: Símbolo do ativo (ex: WINM25)
- `strategyName`: Nome da estratégia
- `isActive`: Status do bot
- `riskPercentage`: Percentual de risco por negociação
- `stopLossPercentage`: Percentual de stop-loss
- `takeProfitPercentage`: Percentual de take-profit
- `maxPositionSize`: Tamanho máximo de posição

### `price_history`
Histórico de preços em tempo real:
- `symbol`: Símbolo do ativo
- `timestamp`: Data/hora
- `open`, `high`, `low`, `close`: Preços OHLC
- `volume`: Volume negociado

### `trades`
Log de todas as negociações executadas:
- `entryTime`, `entryPrice`: Entrada da posição
- `exitTime`, `exitPrice`: Saída da posição
- `profitLoss`, `profitLossPercentage`: Resultado
- `status`: OPEN, CLOSED, CANCELLED
- `reason`: Motivo do fechamento

### `bot_logs`
Logs de eventos do bot (INFO, WARNING, ERROR, DEBUG).

### `back_test_results`
Resultados de backtests:
- `totalTrades`, `winningTrades`, `losingTrades`
- `winRate`, `profitFactor`, `maxDrawdown`
- `sharpeRatio`

## Módulos Python

### `data_collector.py`
Coleta dados históricos e em tempo real do Ibovespa usando yfinance.

**Classes:**
- `DataCollector`: Busca dados OHLCV
- `TechnicalIndicators`: Calcula indicadores técnicos (SMA, EMA, Bollinger, RSI, MACD)

**Exemplo de uso:**
```python
from data_collector import DataCollector, TechnicalIndicators

collector = DataCollector("^BVSP")
data = collector.fetch_historical_data(period="3mo", interval="1d")

indicators = TechnicalIndicators()
sma_20 = indicators.moving_average(data, period=20)
bb = indicators.bollinger_bands(data, period=20)
```

### `trading_strategy.py`
Implementa estratégias de negociação baseadas em análise técnica.

**Estratégias disponíveis:**
- `MovingAverageCrossover`: Cruzamento de médias móveis (EMA 12/26)
- `BollingerBandStrategy`: Bandas de Bollinger (período 20, 2σ)
- `RSIStrategy`: Índice de Força Relativa (período 14)
- `CombinedStrategy`: Combinação de múltiplos indicadores

**Exemplo de uso:**
```python
from trading_strategy import MovingAverageCrossover

strategy = MovingAverageCrossover(fast_period=12, slow_period=26)
signals = strategy.generate_signals(data)

for signal in signals:
    print(f"{signal.timestamp}: {signal.signal_type.value} @ {signal.price}")
```

### `risk_management.py`
Gerencia risco, dimensiona posições e executa ordens.

**Classes:**
- `RiskManager`: Calcula tamanho de posição, stop-loss, take-profit
- `OrderExecutor`: Executa ordens (market, limit)

**Exemplo de uso:**
```python
from risk_management import RiskManager, OrderExecutor, Order, OrderType

risk_mgr = RiskManager(account_balance=50000, risk_per_trade=0.02)
quantity = risk_mgr.calculate_position_size(entry_price=120000, stop_loss_price=118000)
stop_loss = risk_mgr.calculate_stop_loss(120000, stop_loss_percentage=2.0)
take_profit = risk_mgr.calculate_take_profit(120000, take_profit_percentage=3.0)

executor = OrderExecutor()
order = Order(symbol="WINM25", order_type=OrderType.MARKET, direction="BUY", quantity=quantity, price=120000)
executed = executor.execute_market_order(order, 120000)
```

### `backtester.py`
Engine de backtesting para validar estratégias em dados históricos.

**Classes:**
- `Backtester`: Executa backtests
- `BacktestAnalyzer`: Analisa e compara resultados

**Exemplo de uso:**
```python
from backtester import Backtester, BacktestAnalyzer
from trading_strategy import MovingAverageCrossover

strategy = MovingAverageCrossover()
signals = strategy.generate_signals(data)

backtester = Backtester(initial_balance=50000)
result = backtester.run_backtest(data, signals, strategy_name="MA Crossover")

analyzer = BacktestAnalyzer()
analyzer.print_report(result)
```

## API REST (tRPC)

### Bot Configuration
- `bot.listConfigs`: Lista configurações do usuário
- `bot.getConfig`: Obtém uma configuração específica
- `bot.createConfig`: Cria nova configuração
- `bot.updateConfig`: Atualiza configuração

### Price History
- `bot.getPriceHistory`: Obtém histórico de preços

### Trades
- `bot.getTrades`: Lista negociações de uma configuração

### Logs
- `bot.getLogs`: Obtém logs do bot

### Backtest
- `bot.getBacktestResults`: Obtém resultados de backtests

## Fluxo de Uso

1. **Autenticação**: Usuário faz login via OAuth
2. **Criar Configuração**: Define símbolo, estratégia e parâmetros de risco
3. **Backtesting**: Testa a estratégia em dados históricos
4. **Ativar Bot**: Inicia o bot para negociação simulada
5. **Monitorar**: Acompanha posições, P&L e logs em tempo real
6. **Análise**: Revisa relatórios de performance

## Próximas Fases

- [ ] Interface web para configuração do bot
- [ ] Dashboard de monitoramento em tempo real
- [ ] Integração com corretoras reais (Binance, Alpaca)
- [ ] Notificações via email/SMS
- [ ] Histórico de performance e estatísticas
- [ ] Suporte a múltiplas estratégias simultâneas
- [ ] Otimização automática de parâmetros
- [ ] API de webhooks para eventos

## Requisitos

- Node.js 22+
- Python 3.11+
- MySQL/TiDB
- Dependências Python: yfinance, pandas, numpy

## Instalação

```bash
# Instalar dependências Node.js
pnpm install

# Instalar dependências Python
pip install yfinance pandas numpy

# Executar migrações do banco de dados
pnpm db:push

# Iniciar servidor de desenvolvimento
pnpm dev
```

## Estrutura de Dados

### Signal (Sinal de Negociação)
```python
@dataclass
class TradeSignal:
    timestamp: str
    signal_type: SignalType  # BUY, SELL, HOLD
    price: float
    confidence: float  # 0 a 1
    reason: str
    indicators: dict
```

### Position (Posição Aberta)
```python
@dataclass
class Position:
    symbol: str
    direction: str  # BUY ou SELL
    entry_price: float
    quantity: int
    entry_time: str
    stop_loss: float
    take_profit: float
    current_price: Optional[float]
    unrealized_pnl: Optional[float]
    unrealized_pnl_percentage: Optional[float]
```

## Notas Importantes

- **Simulação**: Por padrão, o bot executa em modo de simulação (paper trading)
- **Risco**: Configure o percentual de risco por negociação com cuidado
- **Backtesting**: Sempre teste uma estratégia em dados históricos antes de ativar
- **Slippage**: O simulador aplica 0.1% de slippage por padrão
- **Comissão**: Descontada automaticamente em cada negociação

## Disclaimer

Este bot é fornecido para fins educacionais e de pesquisa. Não é recomendado para negociação real sem testes extensivos e supervisão profissional. O trading envolve risco significativo de perda financeira.
