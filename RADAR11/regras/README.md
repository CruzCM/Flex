# Mapa de categorias do Radar

[mapa_categorias_radar_v1.csv](mapa_categorias_radar_v1.csv) é a primeira
proposta para revisão negocial. As 70 linhas foram extraídas do
[`LINHAS_CATEGORIAS` do Radar Individual](../../RADAR0/radar_individual_novo.ipynb)
na ordem original.

A referência inicial do processamento é o `df_categorias` do Individual,
isolado no [notebook auxiliar do RADAR10](../src/mapa_categorias.ipynb).
Ele mantém os dados e o schema originais. A rotina carrega o notebook para
calcular totais do orçamento, valores por classe e cobertura da classificação.

## Formato e finalidade

O CSV usa UTF-8 com BOM e separador `;`, para facilitar a abertura no Excel.
A chave é `CD_CTGR_TRAN_OGNL` mais `CD_NTZ_CTB_TRAN`. Os códigos determinam
a classificação. `TX_CATEGORIA` e `TX_CLASS_RADAR` permitem ler a regra durante
a revisão.

- `CD_CLASS_RADAR` identifica a classe financeira.
- `IN_PARTICIPA_CALCULO` indica se o valor compõe o indicador da classe.
- `IN_PARTICIPA_ORCAMENTO` indica se o valor compõe o total orçamentário.

## Versionamento

Enquanto a `v1` estiver em revisão, as correções ficam no mesmo arquivo.
Aprovada a revisão, preservar o arquivo aprovado. Mudanças posteriores geram
`mapa_categorias_radar_v2.csv`, `mapa_categorias_radar_v3.csv` e assim por diante.
Registrar a decisão das mudanças junto ao mapa e aprovar cada nova versão
antes de usá-la.

Em uma futura migração para CSV, selecionar explicitamente o arquivo aprovado
no notebook auxiliar. O carregamento deverá expor o mesmo `df_categorias` e
mapear `CD_CTGR_TRAN_OGNL` e `CD_NTZ_CTB_TRAN` para `CD_CATEGORIA` e `TIPO`,
respectivamente. Registrar o nome e o SHA-256 do CSV na execução para
rastrear a regra aplicada. O Excel pode ser usado para revisar o arquivo.

## Decisões em aberto na v1

- **Sem categoria, códigos 0 e 83.** A natureza em branco reproduz o legado.
  A junção antiga por igualdade fazia essas duas linhas ficarem sem
  correspondência. Revisar esse tratamento antes de alterar a regra de
  classificação.
  [Junção histórica](../../RADAR0/radar_individual_novo.ipynb)
- **Pagamento de fatura, código 111.** O legado exclui o movimento tanto do
  cálculo por classe quanto do orçamento. Confirmar como evitar a dupla
  contagem quando as compras já aparecem na base de consumo.
- **Agro, códigos 300, 310, 330, 350 e 370.** O legado exclui esses lançamentos
  das duas somas. Confirmar a regra transacional para o RADAR10, onde o indicador
  cadastral Agro é informativo.
- **Aplicação e resgate, códigos 448977 e 448978.** O legado inclui os valores
  nas respectivas classes e os exclui dos totais orçamentários. Confirmar se
  esse tratamento representa o objetivo do orçamento.
- **Entradas de crédito e outras entradas.** A classe 4 do Individual não
  possui linhas no mapa. A classe 0 possui apenas as duas chaves com
  natureza nula. Essas classes ficam fora dos valores temáticos
  publicados até haver regras que possam ser aplicadas.

Essas decisões ficam registradas para revisar o mapa e avaliar mudanças nas
classes ou nos indicadores de participação. O preparo do DataFrame é uma etapa
**sem alteração no DDL**.
