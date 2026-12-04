# Direcionamento técnico — Aprimoramento, benchmark e consolidação definitiva do Radar

## 1. Objetivo principal

Utilizar todo o conhecimento adquirido sobre o Radar, juntamente com as evidências reais do ambiente corporativo e das execuções anteriores, para aprimorar o processamento e desenvolver um laboratório de desempenho inteligente, capaz de identificar as configurações e estratégias mais eficientes para a versão definitiva do Radar.

Nosso objetivo é alcançar o menor tempo de processamento sustentável, preservando a integridade dos resultados, as regras negociais, a estabilidade operacional e o uso eficiente dos recursos corporativos.

Precisamos explorar ao máximo as capacidades das tecnologias disponíveis, evitando complexidades desnecessárias e decisões fundamentadas exclusivamente em hipóteses.

## 2. Análise integrada das evidências anteriores

Você receberá como insumos:

- Resultado do `DIAGNOSTICO_TECNICO_V5.ipynb`.
- Resultados e logs das execuções anteriores do Radar.
- Código-fonte atual do projeto.
- `PLANOS_MELHORIAS.md`.
- Documentação e investigações técnicas já realizadas.
- Evidências disponíveis sobre Spark, PySpark, YARN, Db2, JDBC, HDFS, Hive, Parquet, BBMagic, Livy e demais componentes utilizados.

Realize uma análise integrada, aprofundada e crítica dessas informações.

Identifique:

- Limitações reais do ambiente.
- Recursos solicitados, concedidos e efetivamente utilizados.
- Configurações efetivas e restrições corporativas.
- Incompatibilidades entre componentes.
- Gargalos de processamento.
- Operações computacionais redundantes.
- Problemas de integridade e confiabilidade.
- Comportamentos inesperados.
- Oportunidades de simplificação.
- Capacidades tecnológicas ainda não aproveitadas.
- Possibilidades concretas de otimização.

Não descarte o conhecimento adquirido anteriormente. Consolide-o com as novas evidências.

Diferencie problemas comprovados, correções necessárias, otimizações fundamentadas e hipóteses que ainda precisam ser experimentadas.

**Os resultados anteriores devem servir como insumo para construir uma versão aprimorada do Radar, e não como objeto principal do benchmark.**

Não queremos reproduzir versões antigas, repetir investigações já concluídas ou realizar comparações históricas de resultados financeiros.

## 3. Aprimoramento do Radar antes do benchmark

Antes de desenvolver os experimentos, utilize as evidências disponíveis para consolidar uma nova versão de referência do Radar.

Avalie e incorpore, dentro do escopo autorizado:

- Correções de integridade comprovadamente necessárias.
- Adequações às características reais do ambiente corporativo.
- Melhorias de compatibilidade entre os componentes.
- Configurações sustentadas pelos resultados observados.
- Simplificações cuja correção possa ser demonstrada.
- Melhorias de estabilidade e tratamento de erros.
- Eliminação de processamento comprovadamente desnecessário.
- Melhorias de observabilidade.
- Aproveitamento mais eficiente dos recursos e mecanismos nativos das tecnologias utilizadas.

Considere os achados registrados no `PLANOS_MELHORIAS.md`, avaliando sua pertinência diante das evidências recebidas.

Não incorpore otimizações especulativas como se fossem conclusões comprovadas.

As alternativas cujo benefício ainda não estiver demonstrado deverão ser investigadas pelo benchmark.

Preserve:

- As regras negociais.
- O contrato estrutural e semântico dos 19 campos.
- A tabela definitiva única.
- O histórico existente.
- As restrições corporativas.
- As decisões arquiteturais estabelecidas.
- A simplicidade operacional.

Documente cada alteração, sua justificativa, seus impactos e as evidências que a sustentam.

**Essa versão aprimorada será a referência técnica utilizada pelo benchmark.**

## 4. Criação de um único notebook de benchmark

Crie um único notebook denominado:

`BENCHMARK_RADAR_V5.ipynb`

Esse notebook deverá funcionar como um laboratório de engenharia de desempenho do Radar.

Não crie diversos notebooks de benchmark separados por tecnologia, configuração ou cenário.

Organize os diferentes experimentos em células e etapas dentro do mesmo notebook.

**O benchmark é para otimizar o Radar aprimorado, não para testar novamente o diagnóstico técnico ou reproduzir versões anteriores.**

Utilize preferencialmente os mesmos componentes, conectores, funções, consultas e mecanismos do processamento operacional.

Evite duplicar grandes quantidades de código ou criar uma implementação paralela que possa divergir do Radar definitivo.

O benchmark e o Radar operacional devem compartilhar os componentes de processamento sempre que tecnicamente possível.

As conclusões experimentais precisam ser aplicáveis ao processamento real.

## 5. População experimental — restrição obrigatória

O Radar operacional poderá processar aproximadamente 10 milhões de clientes e centenas de milhões de movimentos financeiros, conforme os volumes efetivamente observados.

Entretanto, **em nenhuma hipótese o benchmark deverá executar o processamento sobre a população integral do Radar.**

O limite máximo da população experimental será de **3 milhões de clientes**.

Esse limite representa um teto, e não uma quantidade obrigatória de clientes para cada experimento.

Utilize preferencialmente amostras menores e progressivas.

| População sugerida | Finalidade |
| --- | --- |
| 50 mil clientes | Sondagens rápidas e avaliação inicial |
| 100 mil clientes | Triagem de alternativas |
| 250 mil clientes | Experimentos direcionados |
| 500 mil clientes | Avaliação de desempenho |
| 1 milhão de clientes | Investigação de escalabilidade |
| Até 3 milhões de clientes | Confirmação dos candidatos mais promissores |

Esses volumes são orientativos. Você deverá determinar o menor volume necessário para obter evidências tecnicamente úteis.

Não execute automaticamente todos os níveis de população.

Não utilize 3 milhões de clientes em todos os cenários.

Não inclua uma etapa final de benchmark com a população integral, mesmo que os experimentos anteriores apresentem resultados satisfatórios.

A execução integral será responsabilidade exclusiva do `RADAR_TODOS_V5.ipynb`, em uma operação posterior e independente do benchmark.

O limite deve ser aplicado efetivamente ao processamento experimental. Não queremos executar as etapas pesadas para toda a população e somente depois limitar o resultado.

Caso a identificação da população experimental exija alguma operação de descoberta sobre a origem, avalie seu custo, minimize seu impacto e não a confunda com autorização para processar integralmente todos os clientes.

A seleção da população deve ser determinística, reproduzível e suficientemente representativa.

Considere:

- Distribuição das janelas de ciclo.
- Proporção de participantes do Radar.
- Concentração de movimentos por cliente.
- Distribuição do volume de processamento.
- Características que possam influenciar o desempenho.

Cenários diretamente comparáveis deverão utilizar a mesma população experimental e as mesmas janelas de referência.

Registre separadamente a quantidade de clientes selecionados, participantes efetivos e movimentos processados.

## 6. Eficiência experimental e orçamento de tempo — requisito prioritário

Nesta etapa do projeto, não podemos consumir várias horas executando o benchmark.

Precisamos obter a maior quantidade possível de informações, evidências e resultados experimentais dentro de um tempo operacional plausível.

**O próprio benchmark precisa ser otimizado.**

Utilize as evidências anteriores para reduzir o espaço de investigação, descartar alternativas pouco promissoras e selecionar experimentos de alto valor informativo.

Como referência inicial de planejamento:

- Tempo desejável: 30 a 45 minutos.
- Orçamento padrão sugerido: 60 minutos.
- População experimental: adaptativa.
- Quantidade de cenários: adaptativa.
- População máxima: 3 milhões de clientes.
- Relatório parcial: obrigatório.

Esses tempos representam metas de planejamento, não garantias de duração. Avalie sua viabilidade considerando a vazão observada, o tempo de bootstrap e os mecanismos seguros de encerramento.

Implemente um orçamento global de tempo configurável, considerando:

- Criação das sessões.
- Preparação do ambiente.
- Seleção da população.
- Consultas às fontes.
- Processamento.
- Materializações.
- Experimentos.
- Consolidação dos resultados.
- Encerramento e limpeza.

Não inicie novos experimentos quando o tempo restante for insuficiente para sua conclusão segura.

Reserve tempo para encerramento, limpeza e geração do relatório.

Não utilize interrupções abruptas que possam deixar aplicações Spark, consultas JDBC ou operações de escrita ativas.

Se um experimento em andamento ultrapassar o tempo previsto, priorize seu encerramento seguro e registre a ocorrência.

O benchmark deverá produzir resultados úteis mesmo quando apenas parte dos cenários planejados for executada.

Não queremos centenas de combinações, força bruta ou uma sequência de execuções reduzidas completas do Radar.

Queremos uma investigação seletiva, progressiva, inteligente e eficiente.

**O sucesso do benchmark será medido pela qualidade das conclusões obtidas em relação ao tempo e aos recursos consumidos.**

## 7. Reutilização inteligente do processamento

Investigue oportunidades de reaproveitar resultados intermediários sem comprometer a validade dos experimentos.

Sempre que metodologicamente adequado:

- Reutilize a população experimental.
- Reutilize a qualificação dos clientes.
- Reutilize os enriquecimentos cadastrais.
- Reutilize o manifesto de clientes e janelas.
- Reutilize materializações intermediárias.
- Reaproveite sessões Spark.
- Evite consultas repetidas às mesmas fontes.
- Evite executar etapas que não fazem parte da hipótese investigada.

Se estivermos avaliando exclusivamente estratégias de JOIN, shuffle, particionamento ou agregação Spark, não devemos necessariamente consultar novamente o Db2.

Por outro lado, se estivermos avaliando concorrência JDBC, fetchsize, tamanho dos lotes ou eficiência das consultas SQL, será necessário utilizar o caminho real de leitura da origem.

Diferencie explicitamente:

1. Experimentos de extração real do Db2.
2. Experimentos isolados de processamento Spark.
3. Experimentos de armazenamento e materialização.
4. Experimentos integrados com amostra reduzida.

Não utilize resultados de testes isolados para afirmar ganhos integrais que ainda não foram demonstrados.

Considere o custo de criação e manutenção dos dados intermediários, incluindo espaço, cota de nomes e limpeza.

A reutilização deve reduzir o custo experimental, e não criar uma nova arquitetura excessivamente complexa.

## 8. Cenários experimentais

Você possui autonomia técnica para definir os experimentos mais relevantes, considerando as evidências recebidas e as características do Radar.

### 8.1. Recursos computacionais e YARN

Avalie, quando pertinente:

- Quantidade inicial, mínima e máxima de executores.
- Cores por executor.
- Memória e overhead.
- Alocação dinâmica.
- Recursos solicitados e efetivamente concedidos.
- Utilização de CPU e memória.
- Relação entre recursos computacionais e vazão.
- Aproveitamento da capacidade disponível.
- Eficiência computacional por fase.

Não confunda configurações solicitadas com recursos efetivamente disponibilizados.

### 8.2. Db2 e JDBC

Avalie:

- Concorrência JDBC.
- Quantidade de clientes por lote.
- Quantidade de lotes por onda.
- Fetchsize.
- Estratégias de leitura distribuída.
- Eficiência das consultas SQL.
- Seletividade dos filtros.
- Distribuição e concentração da carga.
- Tempo de preparação e execução das consultas.
- Transferência de dados.
- Comportamento da adaptação automática de concorrência.
- Identificação dos melhores patamares de vazão observados.

Diferencie partições JDBC admitidas, tarefas ativas e conexões físicas efetivamente observadas.

Não trate limites experimentais configurados no código como limites corporativos autorizados.

### 8.3. Spark e processamento distribuído

Avalie:

- Particionamento.
- Shuffle.
- Adaptive Query Execution.
- Estratégias de JOIN.
- Persistência e cache.
- Materializações intermediárias.
- Agregações redundantes.
- Ações Spark desnecessárias.
- Releituras dispensáveis.
- Distribuição desigual de carga.
- Spill.
- Garbage collection.
- Recomposição de dados e perda de cache.
- Aproveitamento das funcionalidades nativas do Spark.

### 8.4. HDFS e Parquet

Avalie:

- Quantidade e tamanho dos arquivos.
- Custo de materialização.
- Consumo de nomes HDFS.
- Consumo de armazenamento.
- Tempos de leitura e escrita.
- Consolidação dos resultados.
- Eficiência do particionamento físico.
- Estratégias de armazenamento compatíveis com as restrições existentes.

Não execute experimentos simplesmente porque são tecnicamente possíveis.

Selecione aqueles que apresentam potencial concreto de melhorar o desempenho global do Radar.

## 9. Estratégia experimental progressiva e adaptativa

Estabeleça inicialmente uma referência utilizando a versão aprimorada do Radar, suas configurações iniciais e uma população experimental adequada.

A partir dessa referência:

1. Identifique o componente que mais limita o desempenho.
2. Selecione uma hipótese relevante.
3. Determine o menor volume representativo necessário.
4. Execute cenários controlados.
5. Analise os resultados.
6. Identifique os candidatos mais promissores.
7. Descarte alternativas comprovadamente inferiores.
8. Utilize os resultados obtidos para selecionar os próximos experimentos.
9. Confirme os melhores candidatos em amostras maiores, respeitando o limite de 3 milhões de clientes.
10. Avalie combinações promissoras dentro do orçamento disponível.

Sempre que possível, altere uma variável relevante por vez para facilitar a atribuição dos ganhos.

Posteriormente, investigue interações entre configurações quando houver justificativa.

Utilize métricas intermediárias para tomar decisões antecipadas.

Interrompa de forma segura experimentos que demonstrem desempenho claramente inferior, instabilidade ou consumo inadequado de recursos.

Não insista em cenários que já forneceram evidências suficientes para serem descartados.

Considere possíveis interferências:

- Variação da carga corporativa.
- Recursos concedidos pelo YARN.
- Efeitos de cache.
- Aquecimento das sessões.
- Alterações nas fontes.
- Distribuição da população experimental.
- Diferenças no volume de movimentos.

Quando necessário e viável, repita os cenários mais relevantes para confirmar as observações.

O benchmark deve utilizar os resultados de cada etapa para orientar a seguinte, evitando uma sequência rígida e indiscriminada de testes.

## 10. Critério de melhor desempenho

Não confunda potência computacional com eficiência.

A maior quantidade de executores, cores, memória ou conexões JDBC não representa necessariamente a melhor configuração.

Por exemplo, se 128 partições JDBC apresentarem desempenho superior a 256, dentro de condições comparáveis, o patamar de 128 poderá ser mais adequado.

Avalie conjuntamente:

- Tempo de processamento.
- Vazão.
- Consumo de recursos.
- Estabilidade.
- Latência.
- Impacto sobre o Db2.
- Utilização do Spark.
- Consumo HDFS.
- Capacidade de escalabilidade.
- Integridade dos resultados.

Utilize os mecanismos adaptativos já existentes no Radar quando forem adequados.

Quando for necessário comparar configurações fixas, diferencie esse experimento da avaliação do controlador adaptativo.

Não declare determinada configuração como ótima em termos absolutos quando ela representar apenas a melhor alternativa dentre os cenários observados.

## 11. Organização do notebook

Organize o `BENCHMARK_RADAR_V5.ipynb` em etapas bem definidas:

1. Configurações gerais.
2. Orçamento de tempo.
3. Preparação do ambiente.
4. Definição da população experimental.
5. Cenário de referência.
6. Seleção dos experimentos prioritários.
7. Execução progressiva dos cenários.
8. Consolidação dos resultados.
9. Confirmação dos melhores candidatos.
10. Relatório técnico final.
11. Encerramento e limpeza.

Permita selecionar os grupos de experimentos que serão executados.

O Run All padrão deve respeitar o orçamento de tempo, executar somente cenários selecionados e jamais disparar automaticamente todos os experimentos possíveis.

Considere que determinadas configurações Spark exigem a criação de uma nova sessão.

Quando isso ocorrer, encerre corretamente a sessão anterior antes de criar outra.

Evite recriar sessões desnecessariamente.

Mantenha a operação simples, apesar da complexidade técnica interna.

## 12. Segurança e integridade operacional

O benchmark deverá respeitar rigorosamente as restrições corporativas.

É expressamente proibido:

- Processar a população integral do Radar.
- Ultrapassar 3 milhões de clientes na população experimental.
- Publicar na tabela definitiva.
- Alterar ou excluir resultados históricos.
- Modificar regras negociais.
- Criar tabelas definitivas adicionais.
- Interferir em outros projetos.
- Ultrapassar limites autorizados de recursos ou conexões.
- Executar testes indiscriminados de saturação.
- Executar múltiplas instâncias simultâneas.
- Manter dados temporários desnecessariamente.
- Excluir dados fora da área temporária autorizada.

Utilize a área exclusiva do Radar, com identificação e limpeza controladas dos artefatos experimentais.

Preserve a premissa de uma única execução Radar ou benchmark por vez.

Garanta que nenhuma operação de escrita permaneça ativa durante a limpeza.

A execução de experimentos com carga real depende das autorizações corporativas aplicáveis.

Não altere automaticamente parâmetros operacionais definitivos com base em resultados ainda inconclusivos.

## 13. Métricas e observabilidade

Cada cenário deverá produzir evidências suficientes para avaliar seu desempenho, estabilidade e eficiência.

Registre, quando disponíveis:

- Identificador do experimento.
- Hipótese investigada.
- Configuração solicitada.
- Configuração efetivamente utilizada.
- População selecionada e processada.
- Quantidade de participantes.
- Quantidade de movimentos processados.
- Tempo total.
- Tempo por etapa.
- Clientes por minuto.
- Movimentos por segundo.
- Latência mediana e p95.
- Executores solicitados e concedidos.
- Utilização de CPU e memória.
- Garbage collection.
- Shuffle e spill.
- Partições JDBC admitidas.
- Tarefas JDBC efetivamente ativas.
- Conexões Db2 observadas, quando acessíveis.
- Quantidade e tamanho dos arquivos.
- Consumo e saldo de cota HDFS.
- Falhas e retries.
- Causas de erros.
- Decisões adaptativas.
- Motivos de interrupção ou descarte.
- Tempo restante do orçamento experimental.

Diferencie bootstrap, espera por recursos, processamento, materialização, validação e encerramento.

Não apresente métricas estimadas como observações reais.

Quando determinada informação não estiver disponível, registre essa limitação.

Evite adicionar ações Spark dispendiosas exclusivamente para produzir métricas de pouca utilidade.

## 14. Validação técnica dos experimentos

As otimizações não podem comprometer a integridade dos resultados.

Utilize os controles internos existentes no Radar.

Quando necessário, compare cenários equivalentes da versão aprimorada utilizando entradas estáveis, para verificar se uma alteração de desempenho preservou os 19 campos.

Essa comparação possui finalidade exclusivamente técnica: verificar que uma otimização não alterou indevidamente o processamento.

Não se trata de:

- Comparação histórica com a V4.
- Reprodução de versões anteriores.
- Homologação de regras negociais.
- Investigação independente das regras de PIX.
- Redefinição dos contadores financeiros.
- Validação de negócio da qualificação dos clientes.

Quando as fontes puderem mudar entre execuções, registre essa limitação e não atribua automaticamente eventuais divergências à configuração experimental.

Não transforme o benchmark em outro notebook de homologação financeira.

## 15. Prints, relatórios e tratamento de erros

**Todo o resultado produzido pelo benchmark será enviado de volta a você para análise técnica aprofundada.**

Portanto, planeje antecipadamente quais informações precisará receber para interpretar os resultados, identificar gargalos, explicar comportamentos inesperados e orientar as próximas decisões.

Você conhece o código, a arquitetura, os conectores, as dependências e os resultados das investigações anteriores.

Utilize esse conhecimento para determinar exatamente quais evidências deverão ser coletadas.

Crie prints cirúrgicos, específicos, inteligentes e organizados.

Antes de implementar cada experimento, considere:

- Qual hipótese desejo investigar?
- Qual decisão poderei tomar com esse resultado?
- Qual é o menor volume representativo necessário?
- Quais métricas preciso receber?
- Quais evidências já existem?
- Posso investigar somente a etapa relevante?
- O conhecimento obtido justifica o tempo consumido?
- Se ocorrer uma falha, quais informações serão necessárias para compreendê-la?

Evite mensagens genéricas de sucesso ou falha.

Implemente tratamento de exceções individualizado por cenário, preservando:

- Classe da exceção.
- Mensagem original.
- Cadeia de causas relevantes.
- SQLSTATE e SQLCODE, quando disponíveis.
- Identificadores necessários à correlação.
- Contexto técnico.
- Configuração utilizada.
- Etapa em que ocorreu a falha.
- Impacto e decisão tomada.

Não permita que uma falha no próprio mecanismo de registro masque o erro original.

O relatório deverá começar a ser produzido antes das operações remotas e ser atualizado progressivamente.

Garanta, na medida do possível, a geração de relatórios parciais mesmo diante de falhas de bootstrap, transporte, JDBC, Spark ou HDFS.

Uma falha em determinado cenário não deverá invalidar automaticamente os resultados dos cenários anteriores.

Entretanto, falhas que comprometam a segurança, a integridade ou a estabilidade do ambiente deverão impedir o prosseguimento.

Não exponha credenciais, tokens, senhas, documentos pessoais ou dados financeiros sensíveis.

Não queremos precisar executar novamente o benchmark porque uma informação técnica previsivelmente necessária deixou de ser registrada.

**Você precisa saber antecipadamente o que deseja receber.**

## 16. Relatório consolidado e recomendações

Ao final, produza um relatório Markdown consolidado contendo:

- Resumo executivo.
- Evidências anteriores aproveitadas.
- Melhorias incorporadas antes do benchmark.
- Identidade da versão utilizada.
- Tempo total consumido.
- População experimental utilizada.
- Cenários planejados e executados.
- Configurações avaliadas.
- Resultados observados.
- Ganhos e perdas de desempenho.
- Gargalos identificados.
- Melhor configuração observada por componente.
- Melhor configuração global observada.
- Consumo de recursos.
- Comportamento da escalabilidade.
- Alternativas descartadas e respectivas justificativas.
- Experimentos interrompidos.
- Experimentos não executados e seus motivos.
- Hipóteses ainda inconclusivas.
- Limitações das evidências.
- Recomendações fundamentadas para o Radar definitivo.

O relatório deverá permitir compreender claramente o que aprendemos e quais decisões podemos tomar, mesmo que o orçamento de tempo impeça a execução de todos os cenários.

Não apresente extrapolações para a população integral como resultados comprovados.

Quando houver estimativas, identifique suas premissas e limitações.

## 17. Consolidação definitiva do Radar

Os resultados do benchmark deverão orientar a evolução final do `RADAR_TODOS_V5.ipynb` e de seus componentes.

Incorpore, mediante validação e autorização, somente as melhorias que demonstrarem benefícios concretos.

Preserve a integridade, a estabilidade e as características operacionais do processamento.

A versão definitiva deverá aproveitar o conhecimento adquirido sem carregar desnecessariamente toda a complexidade experimental do benchmark.

O Radar operacional deve continuar simples de executar.

O benchmark deverá permanecer como uma ferramenta independente de investigação e evolução de desempenho.

A confirmação do comportamento sobre a população integral acontecerá exclusivamente na execução operacional do Radar, fora do benchmark.

## 18. Entregáveis esperados

Mantenha a estrutura do projeto organizada e simples.

Os principais entregáveis são:

- Código do Radar aprimorado.
- Um único `BENCHMARK_RADAR_V5.ipynb`.
- Componentes compartilhados necessários.
- Documentação objetiva das alterações.
- Guia rápido de utilização do benchmark.
- Mecanismo de geração do relatório consolidado e parcial.

Não crie diversos notebooks auxiliares, frameworks ou documentos desnecessários.

Valide localmente a sintaxe, a integração dos componentes e os mecanismos que possam ser testados sem acesso ao ambiente corporativo.

Não declare como homologado no cluster aquilo que foi validado apenas localmente.

## Diretriz final

A sequência de trabalho deverá ser:

**Evidências anteriores → análise integrada → aprimoramento do Radar → benchmark inteligente da versão aprimorada → seleção das melhores estratégias → consolidação do Radar definitivo.**

Não queremos repetir o passado. Queremos utilizar todo o conhecimento adquirido para construir uma solução melhor.

Você possui autonomia técnica para investigar alternativas, propor simplificações e estruturar experimentos relevantes, respeitando os objetivos, as regras negociais e as restrições corporativas.

Tenha sempre em mente:

- O benchmark deve ser um único notebook.
- O benchmark deve utilizar a versão aprimorada do Radar.
- O benchmark jamais deverá processar a população integral.
- O limite máximo experimental é de 3 milhões de clientes.
- Amostras menores devem ser priorizadas.
- Não podemos consumir várias horas com experimentos indiscriminados.
- Precisamos maximizar a informação obtida por minuto de execução.
- Os resultados serão enviados de volta para sua própria análise.
- As melhorias comprovadas deverão alimentar o Radar definitivo.

**Priorize inteligência experimental, máxima eficiência computacional, profundidade técnica, simplicidade operacional e resultados concretos dentro de um tempo plausível.**

## 15. Observabilidade estratégica, tratamento de erros e preservação dos resultados — requisito obrigatório

Mantenha e aprimore o mesmo padrão de observabilidade, prints estratégicos e tratamento de exceções desenvolvido no `DIAGNOSTICO_TECNICO_V5.ipynb`.

**Todo o resultado produzido pelo benchmark será enviado de volta a você para uma análise técnica aprofundada.**

Você será responsável por interpretar essas evidências, identificar as melhores estratégias, explicar os comportamentos observados e utilizar esse conhecimento para consolidar a versão definitiva do Radar.

Portanto, antes de desenvolver o benchmark, determine estrategicamente quais informações você precisará receber posteriormente.

### 15.1. Planejamento estratégico da coleta

Você conhece profundamente:

- O código-fonte do Radar.
- Sua arquitetura e seus componentes.
- As tecnologias utilizadas.
- Os conectores corporativos.
- As limitações identificadas no ambiente.
- Os resultados das execuções anteriores.
- As oportunidades registradas no `PLANOS_MELHORIAS.md`.
- As hipóteses e alternativas que serão investigadas.

Utilize esse conhecimento para projetar antecipadamente a coleta de evidências.

Para cada experimento, determine:

- O que exatamente deseja descobrir?
- Quais informações permitirão responder à hipótese investigada?
- Quais métricas serão necessárias para comparar os cenários?
- Quais evidências permitirão identificar a origem de um gargalo?
- Quais informações serão necessárias se ocorrer uma falha?
- Como distinguir um problema no Db2, Spark, YARN, HDFS, JDBC ou Livy?
- Quais dados permitirão escolher a melhor configuração?
- Quais informações permitirão incorporar uma melhoria ao Radar definitivo?

**Você precisa saber antecipadamente o que deseja receber, por que deseja receber e como utilizará cada informação.**

Não desenvolva experimentos cujos resultados não permitam tomar decisões técnicas concretas.

### 15.2. Prints cirúrgicos, específicos e inteligentes

Implemente prints estratégicos em todas as etapas relevantes do benchmark.

Não se limite a mensagens genéricas de início, sucesso ou falha.

Registre o máximo possível de informações tecnicamente úteis, incluindo, quando disponíveis:

- Identificação do cenário experimental.
- Hipótese investigada.
- Configurações solicitadas e efetivas.
- Identificadores da sessão e aplicação Spark.
- Horários de início e término.
- Tempo acumulado e orçamento restante.
- População selecionada e efetivamente processada.
- Quantidade de participantes e movimentos.
- Progresso do processamento.
- Vazão instantânea e acumulada.
- Comportamento da concorrência.
- Recursos solicitados, concedidos e utilizados.
- Métricas de CPU, memória, GC, shuffle e spill.
- Tempos de preparação, leitura, tratamento e materialização.
- Latência das ondas JDBC.
- Consumo de armazenamento e cotas HDFS.
- Decisões adaptativas.
- Configurações descartadas e respectivos motivos.
- Gargalos observados ou suspeitos.
- Falhas, retries e recuperações.
- Comparações com os demais cenários aplicáveis.
- Conclusões preliminares.
- Evidências que justificam a seleção do próximo experimento.

Os prints devem permitir acompanhar o comportamento do benchmark durante sua execução, sem depender exclusivamente do relatório final.

Busque máxima riqueza informacional com baixo custo de coleta.

Não introduza operações distribuídas dispendiosas apenas para produzir métricas que poderiam ser obtidas por mecanismos existentes.

### 15.3. Resiliência e continuidade da execução

O benchmark deve ser projetado para não interromper toda a investigação devido a uma falha isolada.

Implemente tratamento de exceções individualizado