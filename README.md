[deteccao_fraude.ipynb](https://github.com/user-attachments/files/36618229/deteccao_fraude.ipynb)
# desafio_credit-card-fraud-detection
desafio dio Detecção de Anomalias em Transações em Python

# Detecção de Fraude em Cartões de Crédito

Projeto de classificação binária em cenário altamente desbalanceado sobre o dataset `creditcard.csv`, com comparação de modelos supervisionados, avaliação de curvas ROC e Precision-Recall, análise de limiares de decisão e diagnóstico de otimização de hiperparâmetros via `GridSearchCV`.

## Visão Geral e Dataset
- **Fonte:** `creditcard.csv` (**284.807** registros e **31** colunas).
- **Desbalanceamento:** classe positiva (`1`, fraude) corresponde a aproximadamente **0,17%** das transações.
- **Pré-processamento:** criação de `log_amount`, remoção de `Class` e `Amount`, padronização com `StandardScaler` e divisão estratificada **80/20** (`random_state=42`).
- **Conjunto de teste:** **56.962** transações, sendo **98** fraudes (`TP + FN = 98`) e **56.864** transações legítimas.

## Modelos Avaliados (Limiar `0.50`)
Todos os modelos foram avaliados no mesmo conjunto de teste estratificado (`n=56.962`), considerando desbalanceamento de classes (`class_weight="balanced"` para Regressão Logística e Random Forest; `scale_pos_weight` calculado no treino para o XGBoost):

| Modelo | Precisão | Recall | F1-Score | PR-AUC | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Regressão Logística | `0.0603` | `0.9184` | `0.1131` | `0.7113` | `0.9711` |
| Random Forest (`n_estimators=150`) | `0.9610` | `0.7551` | `0.8457` | `0.8555` | `0.9576` |
| **XGBoost (baseline)** | `0.5822` | `0.8673` | `0.6967` | `0.8564` | `0.9813` |

*Curvas ROC e Precision-Recall foram geradas no notebook para apoiar a comparação entre os modelos.*

## Otimização de Hiperparâmetros (`GridSearchCV`)
- **Melhores parâmetros:** `{'clf__learning_rate': 0.05, 'clf__max_depth': 3, 'clf__n_estimators': 100}`
- **Melhor score na validação cruzada (CV):** `0.8782`
- **Avaliação em teste (limiar `0.50`, `n=56.962`):**
  - **PR-AUC:** `0.6707` | **ROC-AUC:** `0.9699`
  - **Precisão:** `0.0958` | **Recall:** `0.8980` | **F1-Score:** `0.1731`
  - **Matriz de confusão:** `TN=56033`, `FP=831`, `FN=10`, `TP=88`
- **Comparativo direto (limiar `0.50`):**

| Métrica | XGBoost Baseline | XGBoost Tunado (`GridSearchCV`) | Diferença |
| :--- | :---: | :---: | :---: |
| **PR-AUC** | `0.8564` | `0.6707` | `-0.1857` |
| **ROC-AUC** | `0.9813` | `0.9699` | `-0.0114` |
| **Precisão** | `0.5822` | `0.0958` | `-0.4864` |
| **Recall** | `0.8673` | `0.8980` | `+0.0307` |
| **F1-Score** | `0.6967` | `0.1731` | `-0.5236` |

- **Diagnóstico:** O estimador tunado **não superou** o XGBoost baseline em PR-AUC nem em F1 no teste, sugerindo possível vazamento/desalinhamento entre validação cruzada e avaliação final (por exemplo, pré-processamento ou reamostragem fora do *fold* ou métrica de `refit`). Por isso, o **XGBoost baseline** permanece como referência principal, e o `GridSearchCV` fica documentado como registro de experimento.

## Decisão de Negócio e Limiar
- **Modelo selecionado:** XGBoost baseline.
- **Limiar adotado:** **`0.70`**.
- **Objetivo operacional:** reduzir **revisões manuais e bloqueios indevidos** (falsos positivos).
- **Resultados de referência no limiar `0.70`:** `TP=84`, `FP=32`, `FN=14` (recall aproximado de `0.8571` sobre as 98 fraudes), `F1=0.7850` (em comparação a `0.30` com `TP=88`, `FP=103`, `FN=10`, `F1=0.6090`).
- **Recomendação de evolução:** em produção, complementar o corte de `0.70` com autenticação em duas etapas para transações em faixa intermediária, evitando bloqueios definitivos em clientes legítimos.

## Estrutura do Repositório
```text
.
├── data/
│   └── creditcard.csv          # Dataset original (não versionar se houver restrição)
├── notebooks/
│   └── fraud_detection.ipynb   # EDA, pré-processamento, treino, curvas, limiares e GridSearchCV
├── models/                     # Artefatos persistidos (opcional, ex.: xgb_baseline.joblib)
├── requirements.txt
└── README.md
```

## Instalação e Execução
```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```
> Certifique-se de incluir no `requirements.txt` as dependências utilizadas no notebook (`numpy`, `pandas`, `scikit-learn`, `xgboost`, `matplotlib`, `seaborn`, `joblib`).

## Limitações e Próximos Passos
- **Anonimização:** as colunas `V1–V28` são componentes PCA, o que restringe explicações diretas de negócio sem camadas adicionais de monitoramento.
- **Validação temporal:** o split estratificado `80/20` não mede *data drift* ou sazonalidade ao longo do tempo.
- **Custo financeiro:** a escolha do limiar `0.70` priorizou redução de `FP`, mas ainda não pondera valores monetários específicos de perda por fraude (`FN`) vs. custo de atendimento (`FP`).
- **Auditoria do pipeline:** revisar a construção do `Pipeline` no `GridSearchCV` para eliminar qualquer risco de *data leakage* e persistir o modelo final (`joblib`).

## Licença
Defina a licença do código (ex.: MIT) e observe os termos de uso da fonte original do dataset `creditcard.csv`.

## Arquivos do repositório
- `deteccao_fraude.ipynb` — pipeline completo com saídas e gráficos salvos.
