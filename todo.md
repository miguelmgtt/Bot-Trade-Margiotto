# Day Trade Bot - TODO

## Fase 1: Configuração Inicial e Estrutura do Projeto
- [x] Inicializar projeto com FastAPI/Express, banco de dados e autenticação
- [x] Pesquisar e selecionar API para dados do índice futuro B3
- [x] Configurar conexão com API de dados em tempo real (yfinance)

## Fase 2: Coleta de Dados
- [x] Implementar módulo de coleta de dados em tempo real (data_collector.py)
- [x] Armazenar dados históricos no banco de dados (tabela price_history)
- [x] Criar endpoints para consultar dados históricos (bot.getPriceHistory)

## Fase 3: Lógica de Negociação
- [x] Implementar estratégia de day trading (trading_strategy.py - MA, Bollinger, RSI, Combined)
- [x] Criar módulo de gerenciamento de risco (risk_management.py)
- [x] Implementar cálculo de tamanho de posição baseado em risco

## Fase 4: Backtesting
- [x] Implementar engine de backtesting (backtester.py)
- [ ] Criar interface para executar backtests (frontend)
- [ ] Gerar relatórios de performance (backend pronto)

## Fase 5: Execução de Ordens
- [x] Implementar módulo de simulação de ordens (OrderExecutor em risk_management.py)
- [ ] Criar interface para monitorar ordens (frontend)
- [x] Implementar logs de negociação (tabela bot_logs)

## Fase 6: Monitoramento e Dashboard
- [ ] Criar dashboard de monitoramento do bot (frontend)
- [ ] Implementar painel de estatísticas e performance (frontend)
- [ ] Criar interface de controle do bot (iniciar/parar) (frontend)

## Fase 7: Testes e Documentação
- [ ] Escrever testes unitários (Python e TypeScript)
- [x] Criar documentação técnica (BOT_README.md)
- [ ] Refatorar código para melhor manutenibilidade

## Fase 8: Entrega
- [ ] Preparar código-fonte para entrega
- [ ] Criar relatório de implementação
- [ ] Entregar ao usuário

## Componentes Implementados

### Backend (Node.js/Express)
- [x] Schema do banco de dados com 6 tabelas
- [x] Funções de consulta (db.ts)
- [x] Rotas tRPC para bot (server/routers.ts)

### Python (Módulos de Negociação)
- [x] data_collector.py - Coleta de dados e indicadores técnicos
- [x] trading_strategy.py - 4 estratégias de negociação
- [x] risk_management.py - Gerenciamento de risco e execução de ordens
- [x] backtester.py - Engine de backtesting

### Documentação
- [x] BOT_README.md - Documentação completa do projeto
