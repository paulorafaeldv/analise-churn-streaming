# Análise de Churn e Comportamento de Clientes (Streaming)

## Visão Geral
Este projeto analisa a base de clientes de um serviço de **streaming por assinatura** (`clientes_base.csv`) para entender **quem cancela, por quê e em que momento da vida do cliente** o cancelamento (*churn*) acontece.

Foram utilizadas técnicas de análise exploratória de dados (limpeza, análise univariada e bivariada) e frameworks de negócio (**Cohort**, **RFM** e **Pareto**) para transformar uma base bruta em hipóteses acionáveis sobre retenção.

**[Veja a análise no Jupyter Notebook](https://github.com/paulorafaeldv/analise-churn-streaming/blob/main/notebooks/analise_de_dados%20(1).ipynb)**

---

## Entendimento do Negócio
Em um serviço de assinatura, reter um cliente custa muito menos do que adquirir um novo — por isso, entender o churn é uma das análises de maior impacto financeiro. A empresa precisa responder a três perguntas antes de qualquer modelo preditivo:
1. **Quem** cancela?
2. **Por que** cancela?
3. **Em que momento** da relação isso acontece?

**Tipos de Análise Realizados:**
- Análise univariada com limpeza e tratamento de dados
- Análise bivariada (relação de cada variável com o churn)
- Análise de retenção por **Cohort** (coorte)
- Segmentação de clientes com **RFM** adaptado para assinatura
- Análise de **Pareto (80/20)** dos motivos de cancelamento

**Principais Indicadores-Chave de Desempenho (KPIs):**
- Taxa de churn (geral e por segmento)
- Retenção por safra de assinatura (cohort)
- NPS por grupo de churn
- Tempo de vida do cliente (meses de assinatura)

---

## Análise do Modelo Atual e Cuidados Metodológicos
A base bruta chegou com problemas típicos de dados exportados de múltiplos sistemas: valores em escalas misturadas, categorias escritas de várias formas, ausências disfarçadas e datas armazenadas como texto. A primeira etapa do projeto foi diagnosticar e tratar esses problemas — porque nenhuma conclusão é confiável sobre um dado sujo.

**Considerações Importantes:**
1. **Vazamento de dados (*data leakage*):** Variáveis de engajamento (dias ativos, recência, horas assistidas) são contaminadas pelo próprio churn — quem cancelou parou de usar *porque* saiu, e não o contrário. Por isso, elas exigem leitura crítica e não devem ser usadas ingenuamente para explicar a causa do cancelamento.
2. **Viés de maturação:** Clientes muito recentes podem aparecer como "não churn" apenas porque ainda não tiveram tempo suficiente de cancelar. Uma comparação justa entre grupos exige atenção ao tempo mínimo de assinatura.

**Etapas do Pré-processamento (`df_novo`):**
1. Remoção de clientes duplicados e tratamento de valores impossíveis em `idade` (filtro entre 18 e 90 anos).
2. Conversão das colunas de data para o tipo `datetime` e remoção de diferenças temporais negativas.
3. Padronização de categorias de texto (ex.: coluna `plano`) e substituição de ausências disfarçadas (`"?"` → `NaN`).
4. Correção de escala em `valor_mensal` (valores em centavos divididos por 100).
5. Criação de variáveis derivadas (*feature engineering*): `recencia`, `meses_assinatura` e `receita_acumulada`.

---

## Insights e Conclusões
As principais descobertas da análise:
- **O NPS é o sinal mais forte de churn:** clientes que cancelaram apresentam NPS médio bem inferior aos que permaneceram (4,1 contra 7,4 no estudo de referência).
- **Retenção por safras (Cohort):** comparar o mesmo mês de vida entre coortes permite enxergar em qual exato momento da jornada acontece a queda e se as safras mais recentes retêm menos que as anteriores.
- **Perfil de cancelamento:** o plano Básico concentra a maior taxa de cancelamento, enquanto variáveis demográficas como idade, região e ciclo (mensal/anual) praticamente não separam os grupos.
- **Concentração de motivos (Pareto):** poucos motivos — após normalização de texto — concentram cerca de 80% dos cancelamentos, indicando onde os esforços de retenção devem se concentrar primeiro.

> **Nota importante:** Todas as conclusões são **hipóteses embasadas**, não relações causais provadas. Confirmar causalidade exigiria experimentação (ex.: testes A/B).

---

## Estrutura do Projeto
```text
├── notebooks/
│   └── analise_de_dados (1).ipynb   # Notebook completo com código, tabelas e gráficos
├── data/                            # (Opcional) Base clientes_base.csv
└── README.md                        # Documentação do projeto
