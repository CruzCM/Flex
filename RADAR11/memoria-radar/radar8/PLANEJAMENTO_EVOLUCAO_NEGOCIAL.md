# Evolução negocial e homologação do RADAR10

A versão candidata implementa o ciclo completo até o tema prioritário.
A decisão negocial está na [apresentação](../../APP_RADAR_V10.html),
o contrato material no [DDL manual](../../DDL_RADAR_MODELAGEM.ipynb) e o
fluxo operacional na [rotina principal](../../rotina-principal.ipynb).

## 1. Referência e escopo da revisão

A publicação de 09/12/2026 em Modelagem avaliou 8.450.029 clientes, com
3.173.902 participantes, 243.562.460 movimentos lidos e 3.615,062 segundos
de execução. Ela é a referência histórica. A revisão atual ainda precisa
de uma execução corporativa própria.
[Registro da rodada](rotina-principal-radar-v8-exec.ipynb)

A consulta à renda presumida e os dois campos associados foram retirados.
O CPF único prepara a leitura do macroperfil. A participação depende
também de pessoa física, conta BB única, macroperfil válido e ciclo
atualizado. A etapa de renda registrou 869 segundos na execução de
referência. Medir o tempo total após a mudança, pois o público que avança
para o macroperfil e a extração pode aumentar.

Os gerenciadores, a sessão BBMagic, as consultas Db2, o recorte por janela
e a estratégia de leitura por ondas são os da referência. A nova
classificação usa o mapa do Individual carregado na sessão. O CSV v1
serve à revisão das regras. A versão de mapa em uso está documentada no
[notebook auxiliar](../../src/mapa_categorias.ipynb).

## 2. Implementação candidata

| Bloco | Entrega |
| --- | --- |
| Movimentos | Contagens por natureza e sem correspondência no mapa |
| Valores | Totais orçamentários e valores das classes do ciclo |
| Diagnóstico | Saldo, comprometimento, faixa e composição temática |
| Orientação | Pontos por tema, completude e código e nome do resultado |

Os valores são agregados nas ondas e consolidados em decimal por cliente
e data. Orçamento, proporções e pontuação são calculados após essa
consolidação. A validação de cobertura da tabela e a publicação em
append continuam no fluxo de staging.

O DDL reúne 49 campos. A contagem por natureza permite conferir
`QT_TRANS_ENT + QT_TRANS_SAI = QT_TRANS_TOTAL`. A contagem sem
classificação informa a cobertura do mapa. Os valores, percentuais e
cinco resultados por tema permitem reconstituir a orientação.
As parcelas intermediárias de pontuação ficam no cálculo. O mapa
em uso tem classes de salário/renda, estorno e resgate. Ele não fornece
créditos elegíveis nas classes Outras Entradas e Crédito. Essas duas
colunas ficam fora do contrato até haver regras aplicáveis.

## 3. Aceite negocial

1. Conferir o orçamento, a composição e os temas com casos calculados
   independentemente e dados sanitizados. Incluir PIX próprio, moeda
   estrangeira, fatura, aplicações, resgates e categorias sem classificação.
2. Medir a cobertura da classificação na população de homologação,
   especialmente os códigos 0 e 83, e propor ajustes ao mapa se necessário.
   Registrar o efeito financeiro antes de alterar o mapa de referência.
3. Comparar a distribuição dos temas, dos empates e dos casos sem
   pontuação completa. Os limiares são candidatos, pois passam a usar
   a distribuição das saídas temáticas do ciclo.
4. Confirmar com o consumidor quais casos devem receber orientação e como
   interpretar empate e ausência de pontuação. O lote entrega o tema e
   seus indicadores.

## 4. Roteiro de homologação técnica

1. **Destino isolado.** Definir em Modelagem um nome de tabela e um
   caminho HDFS exclusivos da homologação. O operador executa o DDL
   manualmente nesse destino e confere o schema do catálogo. A célula de
   criação usa `DROP` seguido de `CREATE`.
2. **Comparação de população.** Com a mesma data e fontes comparáveis,
   medir público, participantes e chaves novas. Entre os novos
   participantes, conferir CPF único, macroperfil e ciclo atualizado.
   Para os clientes em comum, reconciliar janelas e contadores históricos.
3. **Conferência de valores e temas.** Reconciliar agregados com um
   recorte transacional controlado e conferir os casos de aceite da
   apresentação. Verificar os campos e os resultados pela tabela
   publicada, inclusive zero, nulo, empate e cobertura do mapa.
4. **Desempenho e recuperação.** Medir etapas completas, ondas, uso de HDFS
   e arquivos físicos do staging e da publicação. Conferir falhas e
   reexecução em destino isolado de acordo com a política de append.
   A capacidade do cluster e as permissões de Produção exigem validação
   no ambiente alvo.
5. **Liberação.** Registrar o aceite negocial, o schema, o destino, as
   permissões efetivas e a evidência da rodada antes de liberar o lote.

A validação local da versão candidata teve 33 testes aprovados. Ela cobriu
a estrutura dos notebooks, a publicação simulada e os cálculos por ondas e
por tema em Spark local com dados sintéticos. A suíte foi retirada do pacote
operacional. O caminho corporativo de ponta a ponta fica para a homologação.
