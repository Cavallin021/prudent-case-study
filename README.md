# Prudent Investor: plataforma de análise e simulação de carteiras

Plataforma web de análise de investimentos para o investidor pessoa física. Ela reúne cotações e indicadores de ações, BDRs, FIIs, fundos, Tesouro Direto, criptomoedas e commodities. Na área logada, o investidor cadastra suas carteiras, analisa empresas e simula o desempenho da carteira.

Trabalhei no projeto durante meu estágio, entre 2024 e 2025, numa equipe que, ao longo do projeto, teve seis desenvolvedores. Atuei nas duas pontas:

- **No front-end**, fiquei com a área logada: dashboard de análise fundamentalista e técnica, simulações de carteira (backtest e Monte Carlo) e cadastro de ativos.
- **No back-end**, desenvolvi os módulos de carteiras, ativos e notícias.

> **Sobre este repositório.** O produto foi vendido, e o direito de uso do código e da marca pertence ao cliente. Por isso, aqui não há código-fonte nem link para o sistema em produção. Este documento descreve o problema, as decisões e a minha participação.

## Stack

| Camada | Tecnologias |
| --- | --- |
| Front-end | Next.js 14 (App Router), React 18, TypeScript |
| Back-end | Node.js, NestJS, TypeScript |
| Dados | TanStack Query, Axios, API REST própria e API pública do Banco Central (SGS) |
| UI | Tailwind CSS, MUI 5 (Data Grid, Date Pickers), Ant Design |
| Gráficos | TradingView Lightweight Charts, ApexCharts, Ant Design Charts, D3 |
| Datas e números | Day.js, date-fns, IMask, react-number-format |
| Entrega | Firebase em produção; Docker e Azure Pipelines no ambiente de homologação; Husky nos commits |

## Como o front está organizado

```mermaid
flowchart LR
  U[Investidor] --> P[Páginas públicas<br/>ações, FIIs, fundos, Tesouro,<br/>cripto, commodities, notícias]
  U -->|login| L[Área logada]
  L --> D[Dashboard<br/>valuation, balanços,<br/>saúde financeira, análise técnica]
  L --> S[Simulações<br/>backtest e Monte Carlo]
  L --> C[Carteiras e<br/>cadastro de ativos]
  L --> K[Calculadora de<br/>independência financeira]
  P & D & S & C --> SV[Camada de services<br/>um módulo por domínio]
  SV --> API[(API de mercado<br/>cotações, indicadores, notícias)]
  SV --> AL[(API da área logada<br/>carteiras e ativos)]
  S --> BCB[(API do Banco Central<br/>série Selic)]
```

O código separa as responsabilidades em camadas:

- **`services/`** tem um módulo por domínio: ações, FIIs, fundos, Tesouro, cripto, moedas, carteira e alertas;
- **`domain-types/`** guarda os modelos e os *mappers*, que convertem as respostas da API em tipos usados pela interface;
- **`types/adapters/`** define contratos de HTTP, cache e datas, para trocar a implementação sem mexer nas telas;
- **`errors/`** tem erros tipados (acesso negado, termos não aceitos, validação, não encontrado), tratados num hook central.

## O que eu desenvolvi

### Simulação de carteira: backtest

A tela recebe uma carteira do usuário e reconstrói como ela teria rendido no passado, comparando-a com referências de mercado.

- **Estrutura da feature.** Criei as páginas de Backtest e Monte Carlo, o seletor de simulação e os blocos de resultado.
- **Seletor de período.** O gráfico pode ser recortado em 1, 2 e 5 anos e no acumulado do ano (YTD). Cada recorte reindexa todas as séries para a mesma base, então a carteira e as referências partem do mesmo ponto.
- **Referências de mercado.** Troquei as ações individuais por **CDI** e **IVVB11** como linhas de comparação no gráfico.
- **Integração com o Banco Central.** Consumi a série da Selic da API SGS do BCB para usar como taxa livre de risco e como régua de comparação.
- **Tabela de rentabilidade histórica.** Mostra o retorno mês a mês por ano e o acumulado. Corrigi a representação percentual e o layout para telas menores.
- **Tabela de consistência.** Para janelas de 1, 12, 24 e 32 meses e para o período total, mostra quantos meses a carteira ficou **acima e abaixo da Selic**.
- **Indicadores de risco.** Integrei à tela os indicadores calculados no backtest: retorno total e anualizado, volatilidade, Sharpe, Sortino, Calmar, Treynor e drawdown máximo, exibidos por janela de tempo.

### Simulação de carteira: Monte Carlo

Projeta a carteira para o futuro gerando muitos caminhos de preço possíveis. Os preços seguem um **movimento browniano geométrico**, com média e desvio dos retornos históricos. Depois o gráfico mostra faixas de percentis.

Fiz os **cards de resultado**: probabilidade de retorno negativo, **VaR** e **CVaR** (perda média nos piores cenários), tanto em percentual quanto em reais sobre o valor investido.

### Dashboard de análise de empresas

Tela por ticker com várias abas:

- **Balanço financeiro, Saúde financeira e Eficiência e performance.** Criei as tabelas que consomem os demonstrativos da API. Também criei uma função de máscara de valores que formata milhões e bilhões de forma legível, sem quebrar o layout das colunas.
- **Valuation.** Fiz os componentes de cards informativos, a barra de valuation e a tabela de indicadores.
- **Análise técnica.** Implementei o **IFR/RSI** de 14 períodos com a suavização de Wilder e montei os gráficos de linha e de candles com **Lightweight Charts**, incluindo o painel reservado ao expoente de Hurst.
- **Seletor de tickers.** Busca de ativos para trocar a empresa analisada.

### Carteiras e cadastro de ativos

- Fiz a seleção de carteira e de ativos na tela "Meus Ativos" e corrigi as rotas.
- Mostrei mensagens de erro claras ao cadastrar ativos e adicionei estados de carregamento.

### Calculadora de independência financeira

A calculadora é um assistente em etapas. Ele pergunta o prazo, o aporte, a inflação esperada e a renda desejada, e calcula a taxa necessária pelo método de Newton-Raphson. Nela, implementei a **máscara monetária** dos campos em reais e refiz o comportamento e a aparência dos botões de navegação entre as etapas.

## Back-end: carteiras, ativos e notícias

Desenvolvi esses três módulos no back-end, em NestJS. Não tenho mais acesso a esse código, então descrevo o que construí pelo contrato que o front consome.

**Carteiras.** Cada usuário autenticado gerencia as próprias carteiras.

| Rota | O que faz |
| --- | --- |
| `POST /wallets` | Cria uma carteira com um nome. |
| `GET /wallets` | Lista as carteiras do usuário, com os ativos de cada uma e o valor total. |
| `GET /wallets/:id` | Detalha uma carteira. |

**Ativos.** `POST /assets` registra uma posição numa carteira: código, quantidade e preço médio. O mesmo modelo atende a cinco classes de ativo:

- ações;
- BDRs;
- FIIs;
- criptomoedas;
- renda fixa, que tem campos próprios:
  - tipo (pré-fixado, pós-fixado ou híbrido);
  - indexador;
  - percentual contratado;
  - data de vencimento.

**Notícias.** Duas rotas atendem o portal de notícias e os destaques da home:

- `GET /news/search` faz a busca paginada:
  - filtra por título, categoria e descrição;
  - aceita ordenação configurável, por padrão as mais recentes primeiro;
  - devolve os itens junto com os metadados de paginação (total, página atual, tamanho e total de páginas).
- `GET /news/:id` traz a matéria completa, com conteúdo, categoria e imagem.

**Erros padronizados.** As três APIs seguem a mesma convenção:

- `400` traz a lista de erros de validação, que o front mostra campo a campo;
- `404` indica recurso inexistente.

Assim, as telas de cadastro reaproveitam um único tratamento de erro.

## Como era o trabalho

- O trabalho acontecia em branches de feature, e cada entrega passava por revisão em pull request antes do merge na `main`.
- O deploy era contínuo: cada push na branch de homologação gerava uma imagem Docker e a publicava no Azure, onde as entregas eram validadas antes de ir para produção no Firebase.
- As mudanças eram discutidas em reuniões periódicas com a equipe e ajustadas a partir dos retornos de revisão.

## O que eu aprendi

- **Finanças quantitativas na prática.** Aprendi a ler e a validar indicadores como Sharpe, Sortino, VaR e drawdown, e a perceber quando um número "estranho" era erro de índice e não do mercado. Algumas das minhas correções foram justamente de índices deslocados nas janelas da simulação.
- **Séries temporais na interface.** Alinhei séries com datas diferentes, como pregões, meses e a Selic diária, e reindexei tudo a uma base comum ao trocar o período.
- **Bibliotecas de gráficos.** Usei bibliotecas de gráficos com perfis diferentes, como o Lightweight Charts para dados de mercado e o ApexCharts e o Ant Design Charts para dashboards, e aprendi a escolher qual usar em cada caso.
- **Trabalho em equipe.** Trabalhei num código grande, compartilhado com outros cinco desenvolvedores: resolvi conflitos de merge e entreguei por PRs revisados.
