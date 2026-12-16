# Radar Financeiro V10 · Da movimentação à orientação

Registro textual da [apresentação interativa](../../APP_RADAR_V10.html) da
versão candidata para homologação em Modelagem.

## 1. Quem é avaliado

O Radar preserva uma linha por cliente e data de execução. A participação
exige pessoa física, conta corrente BB única, CPF único, macroperfil válido
e ciclo atualizado. O indicador Agro é informativo. A renda presumida foi
retirada desta versão.

O ciclo é fechado a partir da última sincronização e do dia cadastrado da
conta, com dia 1 como alternativa. A leitura financeira usa os limites
inclusivos do ciclo de cada participante.

## 2. Quais lançamentos entram

O lote existente lê produtos 6 e 9, efetivados, e seleciona os créditos e
os débitos visíveis no consumo. Em BRL, PIX de mesma titularidade
confirmada são neutralizados. As pontas com titularidade inconclusiva
seguem a regra vigente do Radar.

O [mapa](../../src/mapa_categorias.ipynb) cruza categoria original e natureza.
Uma flag determina o uso no orçamento. Outra determina o indicador
temático. Aplicações e resgates entram nas respectivas classes temáticas
e ficam fora dos totais orçamentários, conforme o mapa do Individual.

Uma transação sem correspondência ainda entra nos contadores elegíveis.
`QT_TRANS_SEM_CLASSIFICACAO` permite medir a cobertura do mapa. Os códigos
0 e 83 têm natureza nula no legado, portanto ficam sem correspondência
no cruzamento por igualdade com crédito ou débito.

## 3. Como ler o orçamento

O saldo observado é `VL_ENT_TOTAL − VL_SAI_TOTAL`. O comprometimento compara
as saídas orçamentárias com as entradas orçamentárias positivas. O
percentual e sua faixa ficam nulos quando a base é inválida. Os percentuais
são gravados como razões, por exemplo, 1,05 representa 105%.

| Código | Faixa | Saídas sobre entradas |
| --- | --- | --- |
| 4 | Superavitário acentuado | Abaixo de 75% |
| 3 | Superavitário moderado | De 75% inclusive até 95% exclusive |
| 0 | Neutro | De 95% a 105%, inclusive |
| 1 | Deficitário moderado | Acima de 105% até 125%, inclusive |
| 2 | Deficitário acentuado | Acima de 125% |

## 4. Como medir a composição dos gastos

Os cinco indicadores de saídas temáticas medem gastos indeterminados,
essenciais, não essenciais, para futuro e de obrigações. Cada proporção
divide o valor da classe pela soma das cinco classes temáticas do ciclo.
A base deve ser positiva e suas classes líquidas devem ser não negativas
para que as proporções sejam calculadas.

O denominador temático pode ser diferente das saídas orçamentárias. A
composição usa movimentos observados, conforme a ideia do
[pitch inicial](../../../RADAR0/apresentacao_pitching_inicial_aprovado.txt).
A régua histórica foi mantida como candidata para testar com essa base.

## 5. Como o Radar escolhe o tema

Categorização recebe 99 pontos quando a proporção de gastos indeterminados
supera 75%. Nos outros temas, o Radar soma concentração, orçamento e
macroperfil, de acordo com a
[régua histórica](../regras.md#regras-do-individual-e-seus-limites).

- **1 · Categorização dos Gastos.** Zero até 75% e 99 acima de 75%.
- **2 · Gestão de Orçamento.** Zero abaixo de 50%, um de 50% até abaixo
  de 75% e dois a partir de 75%.
- **3 · Consumo Planejado.** Zero abaixo de 30%, um de 30% até abaixo de
  45% e dois a partir de 45%.
- **4 · Formação de Reserva.** Dois abaixo de 20%, um de 20% até abaixo
  de 30% e zero a partir de 30%.
- **5 · Uso Consciente do Crédito.** Zero abaixo de 30%, um de 30% até
  abaixo de 45% e dois a partir de 45%.

Com as cinco pontuações válidas, a maior nota define o tema. Empate na
maior nota recebe código 9. Com pontuação incompleta, o tema fica nulo e
o indicador de completude recebe `N` para participantes. Fora da
participação, os campos financeiros e de orientação são nulos. Um
participante avaliado sem ocorrência recebe zero nos contadores e valores.

## 6. Dois casos de conferência

- **Orçamento deficitário e uso consciente do crédito.** Entradas de
  R$ 1.020,20 e saídas orçamentárias de R$ 1.100,00 dão saldo de R$ -79,80
  e comprometimento de 107,8220%. Com R$ 700,00 em essenciais, R$ 100,00
  em não essenciais, R$ 50,00 em futuro e R$ 300,00 em obrigações, o
  total temático é R$ 1.150,00. Para macroperfil 1, as notas dos temas
  de 1 a 5 são 0, 2, 2, 2 e 3. O tema é 5.
- **Limite da categorização.** Com R$ 100,00 de entradas e saídas,
  R$ 75,00 indeterminados e R$ 25,00 essenciais, a categorização fica
  com zero. No macroperfil 1, Reserva e Crédito empatam com três pontos.
  Com 80% de indeterminados no mesmo cenário, Categorização vence.

## 7. O que sai no lote e o que precisa de aceite

O [DDL manual](../../DDL_RADAR_MODELAGEM.ipynb) define 49 campos, entre
qualificação, contadores, valores, indicadores e orientação por cliente
e data. Os cinco resultados por tema e os indicadores financeiros
permitem reconstituir a decisão.

Na homologação, medir a cobertura do mapa e revisar os casos sem
classificação, a distribuição por tema e a calibração dos limiares para
a nova base observada. Confirmar o tratamento de empate e de pontuação
incompleta com o consumidor da tabela. O
[planejamento de homologação](PLANEJAMENTO_EVOLUCAO_NEGOCIAL.md)
organiza a comparação com a referência corporativa.
