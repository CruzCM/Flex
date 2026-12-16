# RADAR11

A RADAR11 parte da V3 atual do Radar Financeiro em Modelagem. A rotina usa os quatro critérios de qualificação vigentes e publica os 48 campos na tabela `ANL_RADAR_FNC_CLI_V3`.

## Executar a V3

1. Abra a pasta em um ambiente corporativo de Modelagem com Jupyter, BBMagic e acesso ao Spark, Db2 e HDFS. Disponibilize o `desenv.env` autorizado do ambiente na raiz. As credenciais são provisionadas pelo ambiente corporativo.
2. Execute o [DDL da V3](DDL_RADAR_MODELAGEM_V3.ipynb) para criar ou conferir a tabela.
3. Confira os parâmetros de data e destino na [rotina principal da V3](rotina-principal-v3-experimento.ipynb) e execute o notebook completo em um kernel dedicado. A publicação usa append.
4. Para alimentar a apresentação, guarde a saída entre `[RADAR_V3_ESTUDO_FINAL_INICIO]` e `[RADAR_V3_ESTUDO_FINAL_FIM]`.

## Apresentações e próxima revisão

- [Apresentação atual da RADAR11](APP_RADAR_V11.html)
- [Apresentação da V10](APP_RADAR_V10.html) e [template da V3](APP_RADAR_V3_TEMPLATE.html) como referências
- [Decisão pendente sobre participação e tema prioritário](PARTICIPACAO_RADAR11.md)
