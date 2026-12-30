# Análise de Churn e Comportamento de Clientes (Streaming)

Projeto prático de Análise de Dados aplicado a uma base de clientes de serviço de streaming (`clientes_base.csv`), percorrendo desde a limpeza e tratamento dos dados até técnicas de retenção, segmentação comportamental e priorização de causas de cancelamento.

## Objetivo
Identificar padrões de cancelamento (*churn*), mapear em qual momento da jornada os clientes desistem, segmentar a base ativa por engajamento e priorizar os principais motivos de saída.

## Etapas da Análise
1. **Limpeza e Preparação dos Dados (`df_novo`)**
   - Tratamento de valores ausentes e caracteres inválidos (`?` → `NaN`).
   - Padronização de categorias de texto (ex.: coluna `plano`).
   - Conversão de datas e checagem de consistência (remoção de diferenças temporais negativas e filtro de idades entre 18 e 90 anos).
   - Correção de escala em `valor_mensal` e criação de variáveis derivadas (`recencia`, `meses_assinatura`, `receita_acumulada`).

2. **Análise Exploratória (Univariada e Bivariada)**
   - Comparação de distribuições usando **histogramas de densidade** (normalizados na mesma escala).
   - Identificação de risco de *data leakage* (ex.: clientes que cancelam têm a data de último acesso congelada, gerando falsa causalidade se interpretado sem cuidado).

3. **Análise de Coorte (*Cohort*)**
   - Agrupamento dos clientes por período de entrada para acompanhar a retenção ao longo do tempo de vida e identificar o ponto crítico de queda na jornada.

4. **Segmentação RFM Adaptada**
   - Como o modelo é de assinatura (e não compra avulsa), as dimensões foram adaptadas para clientes ativos (`churn = 0`):
     - **R (Recência):** `recencia` (dias desde o último acesso — menor é melhor).
     - **F (Frequência):** `dias_ativos_ult_mes` (intensidade de uso — maior é melhor).
     - **M (Monetário):** `valor_mensal` (valor do plano — maior é melhor).
   - Classificação por quintis (notas de 1 a 5) e agrupamento nos segmentos: *Engajados*, *Em risco*, *Novos/Ativos recentes*, *Adormecidos* e *Regulares*.

5. **Análise de Pareto (80/20)**
   - Normalização de texto da coluna `motivo_cancelamento` (minúsculas, sem acentos e sem espaços extras).
   - Tabela de frequência absoluta, percentual e acumulado, destacando os poucos motivos responsáveis por ~80% dos cancelamentos.

## Tecnologias Utilizadas
- **Python** (Google Colab)
- **Pandas & NumPy** (manipulação e limpeza de dados)
- **Matplotlib & Seaborn** (visualização de dados)

## Estrutura do Repositório
```text
├── data/          # Base de dados utilizada
├── images/        # Gráficos exportados
├── notebooks/     # Notebook completo com código e análises
└── README.md      # Documentação do projeto
