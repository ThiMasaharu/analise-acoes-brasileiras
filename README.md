# Análise de Investimentos

Script Python para análise de uma carteira de ações brasileiras com coleta de dados fundamentalistas e visualização de indicadores técnicos.

## Funcionalidades

### 1. Coleta de Dados

- **Oceans14**: Histórico de cotações e lucro dos ativos
- **Status Invest**: Indicadores fundamentalistas (P/L, P/VP, Dívida/EBITDA, Tag Along, Liquidez média diária, Setor)

### 2. Visualizações

- **Gráfico Cotação × Lucro**: Para cada ativo da carteira, exibe uma linha com a evolução da cotação e barras representando o lucro histórico
- **Distribuição por Setor**: Gráfico de pizza mostrando a proporção do valor investido em cada setor da economia

### 3. Indicadores Fundamentalistas

O script extrai e exibe indicadores-chave do Status Invest:

- **P/L** (Preço/Lucro)
- **P/VP** (Preço/Valor Patrimonial)
- **Dívida Líquida/EBITDA**
- **Tag Along**
- **Liquidez Média Diária**
- **Setor de Atuação**

## Como Usar

### 1. Configuração Inicial

Defina sua carteira de ativos no arquivo `carteira.txt` ou diretamente no script:

```python
carteira = {
    "VALE3": 1000,
    "SBSP3": 1000,
    "BBAS3": 1000,
    "AXIA3": 1000,
    "B3SA3": 1000,
    "EMBJ3": 1000,
    "ABEV3": 1000,
}
```

A chave é o ticker da ação e o valor é o montante investido em R$.

### 2. Instalação de Dependências

```bash
pip install -r requirements.txt
```

### 3. Executar o Script

Execute as células do notebook em sequência. O script irá:

1. Gerar gráficos de cotação × lucro para cada ativo
2. Criar um gráfico de pizza com a distribuição por setor
3. Exibir uma tabela com os setores, valores investidos e proporções

## Estrutura do Código

### Funções Principais

#### Coleta de Dados Oceans14

- `buscar_dados_ocean(ticker_symbol)`: Requisita histórico de cotações e lucro da API Oceans14

#### Coleta de Dados Status Invest

- `criar_sessao_statusinvest()`: Cria uma sessão HTTP reutilizável com retry automático
- `buscar_dados_statusinvest(ticker_symbol)`: Coleta indicadores fundamentalistas via web scraping
- `_buscar_dados_statusinvest_pagina()`: Realiza o scraping da página do ativo
- `extrair_nome_empresa()`: Extrai nome da empresa do JSON-LD
- `_extrair_valor_indicador()`: Busca valores de indicadores no HTML
- `extrair_setor_atuacao()`: Extrai setor de atuação

#### Utilitários

- `normalizar_ticker()`: Padroniza o formato do ticker
- `texto_limpo()`: Remove espaços desnecessários
- `parse_numero_br()`: Converte números no formato brasileiro para float
- `fmt_num()`, `fmt_brl()`, `fmt_liq()`: Formatadores para exibição

#### Visualizações

- `plotar_cotacao_lucro()`: Cria gráfico de cotação × lucro
- `construir_dataframe_setores()`: Prepara dados para visualização por setor

## Configurações

### Delays e Timeouts

- `STATUSINVEST_TIMEOUT`: 20 segundos (timeout das requisições)
- `STATUSINVEST_DELAY_RANGE`: (1.0, 2.0) segundos (delay entre consultas de ativos)

Esses valores respeitam os limites de requisição dos sites e evitam bloqueios.

### User-Agent e Headers

O script simula um navegador real com User-Agent do Chrome e headers apropriados para evitar bloqueios.

## Notas Importantes

- O script **não tenta contornar CAPTCHA, WAF ou autenticação**
- Em caso de erro HTTP 403 ou 429, a coleta falha explicitamente
- Delays aleatórios entre requisições evitam disparadores de proteção
- Sessões HTTP reutilizam conexões para melhor performance
- O script trabalha apenas com tickers válidos de ações brasileiras

## Requisitos

- Python 3.8+
- Ver `requirements.txt` para dependências

## Tratamento de Erros

O script implementa:

- Try/except para cada requisição HTTP
- Validação de formato de dados
- Mensagens de erro informativas com o ticker do ativo
- Fallback para nomes de empresa a partir de múltiplas fontes

## Performance

- Sessão HTTP persistente com conexões reutilizadas
- Retry automático para erros transitórios (500, 502, 503, 504)
- Limite de pool de conexões (4) para evitar sobrecarga
- Delays entre ativos para respeitar os servidores

## Limitações

- Dados históricos dependem da disponibilidade em Oceans14
- Indicadores fundamentalistas podem não estar disponíveis para todos os ativos
- Web scraping do Status Invest pode quebrar em caso de mudanças no layout
- Alguns setores podem não ser identificados automaticamente

## Autor

Desenvolvido para análise de carteira de investimentos em ações brasileiras.
