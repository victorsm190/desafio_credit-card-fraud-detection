[deteccao_fraude.ipynb](https://github.com/user-attachments/files/36618229/deteccao_fraude.ipynb)
# desafio_credit-card-fraud-detection
desafio dio Detecção de Anomalias em Transações em Python

# Detecção de Fraude em Cartão de Crédito

Pipeline em Python para identificar transações fraudulentas em `creditcard.csv`, priorizando métricas da classe minoritária (~0,17% de fraude) e explicabilidade com SHAP.

## O problema e o desbalanceamento
A base tem forte desbalanceamento: a maioria das transações é legítima (`0`) e apenas uma fração mínima é fraude (`1`). Um modelo que chuta `0` para tudo passa de 99% de acurácia, mas não detecta fraudes.
- **Falso Negativo (FN):** fraude passa sem bloqueio (perda direta).
- **Falso Positivo (FP):** transação legítima é bloqueada (atrito e fila de revisão).

## Preparação dos dados
- Dataset carregado diretamente via URL no notebook (não versionado no repo devido ao limite de 100 MB do GitHub).
- Separação estratificada (`stratify=y`) antes de escalonamento/reamostragem para evitar vazamento de dados.
- Transformação `np.log1p` no valor e padronização dentro de `Pipeline`.

## Comparação de modelos (classe 1 — fraude)
| Modelo | Precisão | Recall | F1-score | PR-AUC | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Regressão Logística | - | - | - | - | - |
| Random Forest (`class_weight='balanced'`) | - | - | - | - | - |
| XGBoost | - | - | - | - | - |

## Limiar de decisão e SHAP
- **Limiar escolhido:** (ex.: `0,30` vs. `0,50`, com TP, FP e FN observados).
- **SHAP:** principais variáveis que puxaram o score e o que apareceu nos casos de FN e FP. *(Nota: `V1`–`V28` são componentes PCA sem rótulo semântico de negócio.)*

## O que mudei em relação à aula
- (Liste suas alterações: ex. comparação de reamostragem, grade de limiares ou features extras.)

## Arquivos do repositório
- `deteccao_fraude.ipynb` — pipeline completo com saídas e gráficos salvos.
