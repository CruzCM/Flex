# AGENTS.md — Padrão de construção de rotinas principais em projetos de dados

## 1. Propósito e aplicação

Este documento estabelece o padrão de desenvolvimento de projetos de dados, especialmente aqueles baseados em notebooks Jupyter, Python, PySpark, SQL, bancos relacionais, processamento distribuído e armazenamento corporativo.

Aplica-se desde a criação de um projeto. Toda implementação deve respeitar estas diretrizes, independentemente do domínio negocial, da tecnologia específica ou do volume de dados.

O objetivo é construir uma rotina principal que conte, de forma explícita e sequencial, a história do processamento, dando ao desenvolvedor autonomia para compreender, configurar, executar, acompanhar e controlar o projeto sem precisar investigar desnecessariamente os módulos auxiliares.

**Princípio central: a rotina principal conta a história; os módulos auxiliares fornecem ferramentas; os gerenciadores viabilizam a infraestrutura.**

## 2. Ordem de prioridade

Em qualquer decisão de implementação, respeitar a seguinte ordem:

1. Correção negocial, integridade dos dados e segurança operacional são condições obrigatórias.
2. Performance e eficiência computacional prevalecem sobre legibilidade, elegância e conveniência de implementação.
3. Preservar o comportamento técnico e negocial estabelecido, quando houver uma implementação de referência.
4. Garantir autonomia, transparência e controle ao desenvolvedor.
5. Organizar a rotina em etapas compreensíveis e independentes do ponto de vista narrativo.
6. Reduzir redundância, abstrações, funções e variáveis desnecessárias.

Não sacrificar performance para tornar o código mais bonito, menor ou aparentemente mais modular. Não alterar uma estratégia computacional comprovada somente para adequá-la a um padrão visual. Toda alteração que possa afetar volume, concorrência, resultados, persistência ou publicação deve ser reconhecida como uma decisão técnica ou negocial, não como mera organização.

## 3. Arquitetura e separação de responsabilidades

### 3.1. Rotina principal

A rotina principal é o ponto de entrada e a fonte de entendimento do projeto. Deve permitir que o desenvolvedor compreenda o que acontece, por que acontece, em qual ordem e com quais parâmetros, lendo o notebook de cima para baixo.

Devem estar na rotina principal:

- Configuração explícita do projeto e das decisões sob responsabilidade do desenvolvedor.
- Configuração e abertura da sessão de processamento, incluindo os recursos computacionais e parâmetros Spark escolhidos para o projeto.
- Carregamento explícito das dependências.
- Parâmetros negociais e nomes dos atributos publicados em destaque, antes da sua utilização.
- Preparação da execução e apresentação das configurações efetivas.
- Consultas SQL do projeto, com seus filtros, critérios, agregações e relacionamentos.
- Regras de negócio, condições de elegibilidade, tratamento de dados, critérios de classificação e cálculos.
- Sequência de leitura, transformação, consolidação, validação e publicação.
- Chamadas explícitas às ferramentas auxiliares nos pontos em que são necessárias.
- Apresentação dos resultados, avisos e estado final da execução.

Não encapsular a história inteira em uma chamada como `executar_projeto(spark)` ou esconder toda a qualificação em uma função genérica. A rotina principal não deve ser um simples lançador de funções opacas. Não declarar funções ou classes próprias na rotina principal: escrever as etapas diretamente nas células e manter as funções necessárias nos módulos utilitários. Não transferir uma expressão simples para o Utils apenas para cumprir essa separação.

### 3.2. Módulos utilitários (`utils`)

Os módulos utilitários devem ser uma caixa de ferramentas, não um segundo orquestrador nem um repositório de regras negociais ocultas.

Manter funções e, quando indispensável, classes ou estruturas técnicas reutilizáveis para:

- Operações técnicas complexas ou repetidas.
- Controle de concorrência, lotes, tentativas e recursos.
- Leitura e escrita genéricas, persistência e materialização controladas.
- Planejamento e verificação de cobertura de extrações.
- Manipulação segura de áreas de trabalho e arquivos temporários.
- Validações técnicas de integridade, compatibilidade e cobertura, sem duplicar a estrutura da saída em contratos fixos desnecessários.
- Instrumentação, métricas e monitoramento.
- Mecanismos seguros de publicação e limpeza.
- Algoritmos independentes do domínio, como validação de documentos.

Constantes de implementação estritamente técnicas podem permanecer junto às funções que as utilizam. Não transferir toda a configuração técnica do módulo para o notebook principal apenas para torná-la visível; apresentar seu valor efetivo no painel inicial quando relevante.

Os utilitários não devem iniciar o processamento negocial por conta própria ao serem carregados, nem escolher silenciosamente parâmetros que pertencem ao desenvolvedor. Não criar funções para envolver uma única expressão simples, esconder SQL de negócio ou apenas reduzir o número de linhas. Não manter no Utils uma segunda definição das colunas publicadas, das chaves negociais ou dos parâmetros gerais que pertencem à rotina principal. Preservar algoritmos especializados quando sua transferência prejudicar a performance ou a clareza da estratégia de execução.

### 3.3. Gerenciadores de infraestrutura

Gerenciadores de conexão e infraestrutura devem cuidar das responsabilidades próprias da plataforma:

- Autenticação, credenciais e abertura de conexões.
- Identificação do ambiente de execução.
- Preparação e encaminhamento das variáveis de ambiente.
- Ciclo de vida das sessões, recursos e conexões.
- Integração com Spark, bancos de dados, armazenamento e serviços corporativos.
- Exibição segura das configurações, quando já oferecida pela plataforma.

Não incluir regras negociais específicas do projeto em gerenciadores genéricos. Reutilizar as interfaces existentes da plataforma e compreender seu comportamento antes de criar mecanismos paralelos. Não modificar um gerenciador sem uma necessidade técnica concreta e sem verificar seu impacto sobre os demais consumidores.

## 4. Estrutura da rotina principal

Adotar a sequência abaixo como referência, adaptando os nomes e etapas à história real de cada projeto. Não criar fases vazias apenas para cumprir um modelo.

| Ordem | Etapa | Responsabilidade |
|---|---|---|
| 1 | Configuração do projeto | Informar os parâmetros necessários à execução. |
| 2 | Configuração e abertura da sessão | Declarar recursos e parâmetros da infraestrutura. |
| 3 | Carregamento de dependências | Carregar explicitamente os módulos necessários, na ordem correta. |
| 4 | Parâmetros negociais e estruturais | Destacar os valores que determinam o resultado e os nomes dos atributos publicados. |
| 5 | Preparação da execução | Inicializar métricas, resolver contexto, destino, data, caminhos e conexões. |
| 6 | Painel inicial | Exibir o contexto efetivo antes de iniciar o processamento negocial. |
| 7 | Etapas negociais | Construir o resultado na sequência natural do negócio. |
| 8 | Consolidação | Compor a saída calculada, preservando sua semântica e derivando sua estrutura efetiva. |
| 9 | Validação e publicação | Verificar integridade e disponibilizar os resultados com segurança. |
| 10 | Encerramento | Apresentar o resultado, métricas e eventuais pendências; liberar recursos próprios quando aplicável. |

A preparação da execução e a inicialização do monitoramento podem compartilhar uma célula quando constituírem uma única unidade lógica. O painel inicial deve ter sua própria célula de código, sem necessidade de uma célula Markdown exclusiva.

## 5. Organização dos notebooks e documentação por etapa

### 5.1. Células

- Preferir o maior número de células que faça sentido técnico e negocial.
- Cada célula deve representar uma etapa ou unidade de trabalho compreensível.
- Dividir etapas de identificação, seleção, transformação, classificação, cálculo e consolidação quando isso não alterar a estratégia de execução.
- Não fragmentar uma operação distribuída, uma consulta otimizada, uma unidade transacional, um bloco de tratamento de falhas ou uma unidade de monitoramento somente para obter mais células.
- Preservar a ordem das dependências e tornar explícitos os pontos de materialização.
- Em notebooks com execução remota, usar a modalidade adequada de execução (por exemplo, `%%spark`) e respeitar o namespace do driver. Não confundir variáveis locais com variáveis disponíveis no cluster.
- Considerar os riscos de reexecução de células, estado residual, variáveis sobrescritas e efeitos colaterais, especialmente em operações de gravação e publicação.

A divisão narrativa do notebook não deve aumentar o custo computacional. Não criar novas ações, consultas ou materializações simplesmente porque o código foi separado em mais células.

### 5.2. Markdown

Cada etapa negocial deve ser precedida por uma célula Markdown que explique:

- O objetivo da etapa e sua contribuição para o resultado.
- Os critérios negociais aplicados, incluindo limites, períodos e condições relevantes.
- O que será produzido para as etapas seguintes.
- A estratégia técnica somente quando for importante para compreender o processamento ou preservar sua performance.

Usar linguagem clara, objetiva e em português, quando esta for a linguagem do projeto. Explicar o negócio antes de explicar a tecnologia. Não repetir o código linha por linha e não inventar justificativas históricas ou técnicas.

Exemplo de uma célula Markdown:

```markdown
## Identificação do público elegível

Identificar os clientes que atendem aos critérios de participação
no período de referência da execução.

A consulta consolida os registros na origem, reduzindo o volume
transferido ao ambiente de processamento distribuído.
```

Exceções: células puramente informativas, como o painel de configurações, podem dispensar Markdown próprio. Subetapas técnicas estreitamente relacionadas podem compartilhar um único Markdown.

## 6. Variáveis, parâmetros e constantes

### 6.1. Parâmetros negociais: explícitos e em destaque

Um parâmetro é negocial quando sua alteração pode modificar a população elegível, o período de análise, a classificação, os indicadores ou o resultado do projeto.

Declará-lo na rotina principal, antes do primeiro uso, com nome significativo e comentário que explique sua finalidade. Quando houver parâmetros gerais, agrupá-los em uma célula exclusiva, imediatamente após o carregamento das dependências e antes da preparação da execução.

Exemplo ilustrativo (os nomes e valores reais dependem do negócio):

```python
%%spark

# ============================================================
# PARÂMETROS NEGOCIAIS
# ============================================================

# Quantidade de períodos financeiros considerados na análise
QUANTIDADE_PERIODOS = 1
```

Critérios locais de uma consulta ou cálculo podem permanecer explícitos na própria expressão ou SQL. Não transformar todo literal negocial em uma variável global. Destacar a regra na célula Markdown correspondente.

### 6.2. Parâmetros técnicos: internalizados quando apropriado

Parâmetros que determinam como o resultado é processado, e não qual resultado deve ser obtido, podem permanecer no módulo utilitário, junto à implementação correspondente. Exemplos: tamanho de lote, partições JDBC, largura de ondas, fetch size, tentativas, timeout, organização de arquivos e margens de armazenamento.

Manter a configuração computacional da sessão Spark visível na rotina principal, pois ela é uma decisão operacional do desenvolvedor. Os parâmetros técnicos internos relevantes devem ser consultáveis e exibidos no painel de início, sem repetir sua definição.

Se um parâmetro técnico influenciar a completude ou a correção do resultado, tratar também esse impacto explicitamente. Não presumir que uma configuração seja inofensiva por ser técnica.

### 6.3. Parcimônia na criação de variáveis

**Preferir código explícito e até mais verboso a um excesso de variáveis e abstrações.**

- Criar uma variável quando houver reutilização real, significado negocial, necessidade de configuração, estado de execução ou um resultado intermediário relevante para a história.
- Evitar aliases que não acrescentam significado, variáveis usadas uma única vez sem benefício e duplicação de DataFrames ou configurações.
- Declarar valores perto de seu primeiro uso. Não inicializar antecipadamente variáveis de etapas que ainda não serão executadas.
- Usar nomes descritivos, consistentes e em português quando adequado; preservar identificadores exigidos por APIs, contratos e plataformas.
- Usar nomes de constantes em maiúsculas quando representarem parâmetros ou contratos estáveis.
- Não substituir literais claros por constantes artificiais apenas por convenção.
- Não eliminar uma variável necessária para assegurar que um mesmo valor seja utilizado em dois pontos de configuração.

### 6.4. Fonte única de verdade

É proibido manter definições independentes para a mesma informação. Não declarar a mesma configuração com diferentes prefixos, nomes ou valores em vários módulos.

Valores derivados, como nomes de schemas, destinos e caminhos, devem ser calculados a partir dos parâmetros canônicos, conforme convenções comprovadas da plataforma. Não exigir preenchimento manual de informações que possam ser derivadas de maneira inequívoca.

Distinguir variáveis locais das chaves exigidas por uma interface: encaminhar uma variável para o ambiente remoto com o nome esperado pela API não é duplicar sua definição. Declarar seu valor apenas uma vez.

Quando diferentes escopos, módulos ou argumentos padrão consumirem um parâmetro, garantir que todos utilizem o valor efetivo pretendido. Não supor que uma redefinição em um notebook se propaga automaticamente para outro namespace ou para funções com valores padrão capturados anteriormente.

### 6.5. Nomenclatura dos atributos publicados

**Centralizar na rotina principal os nomes de todos os atributos da saída negocial publicada que podem evoluir durante o desenvolvimento. Não parametrizar indiscriminadamente as colunas técnicas do processamento.**

Utilizar constantes simples e descritivas, agrupadas por contexto negocial na mesma seção dos parâmetros gerais. O nome da constante deve expressar o significado do atributo, independentemente da nomenclatura física adotada naquele momento.

Exemplo ilustrativo:

```python
%%spark

# Parâmetros negociais
QUANTIDADE_PERIODOS = 1

# Identificação
COL_DATA_EXECUCAO = "DT_EXEA"
COL_CLIENTE = "CD_CLI_REF"

# Período de análise
COL_INICIO_PERIODO = "DT_INI_REF"
COL_FIM_PERIODO = "DT_FIM_REF"

# Indicadores
COL_QUANTIDADE_MOVIMENTOS = "QT_MOV_CICLO"

CHAVE_SAIDA = (COL_DATA_EXECUCAO, COL_CLIENTE)
```

O exemplo não limita a centralização aos campos de chave ou aos mais reutilizados: todos os atributos publicados devem seguir o mesmo critério. Os nomes e a composição da chave dependem do negócio.

| Elemento | Onde definir |
|---|---|
| Nomes dos atributos publicados, inclusive novos indicadores | Seção de parâmetros da rotina principal. |
| Chave negocial | Rotina principal, derivada das constantes dos atributos. |
| Colunas temporárias, aliases exclusivamente técnicos e métricas internas | Diretamente no processamento ou no Utils correspondente. |
| Nomes físicos das colunas de origem | Nas consultas e leituras da origem, sem renomeações indiscriminadas. |
| Tipos, ordem e lista de colunas dos resultados | Derivar dos DataFrames e dos metadados reais sempre que possível. |
| Estrutura física da tabela | DDL ou catálogo da plataforma, conforme a fase do projeto. |

- Utilizar as mesmas constantes em todas as referências aos atributos publicados, inclusive aliases SQL, expressões Spark, joins, agrupamentos, filtros, validações, manifesto de extração e acesso a registros no Utils.
- Preservar a distinção entre o nome físico na origem e o nome do atributo calculado. Uma alteração na saída não deve alterar indevidamente o SQL enviado ao banco de origem.
- Evitar dicionários de mapeamento, classes de configuração, duplicação de constantes ou assinaturas excessivamente extensas quando constantes simples forem suficientes.
- Garantir que os nomes estejam disponíveis no namespace que executa as funções auxiliares. Em notebooks com `%run` e `%%spark`, conferir o compartilhamento real do contexto e a ordem de definição; não depender de variáveis locais indisponíveis no driver ou de valores capturados em argumentos padrão.
- Considerar colisões de nomes, identificadores que exijam escape e ambiguidades em joins e SQL. Validar renomeações com os mesmos resultados negociais, inclusive nos caminhos de execução vazios.
- A evolução da nomenclatura de um atributo publicado deve exigir alteração em um único ponto do código de processamento. Adequar também o DDL ou a tabela de destino quando necessário; a mudança física do catálogo é uma operação distinta, não uma redefinição no Utils.

### 6.6. Estruturas dinâmicas sem contratos duplicados

Não manter dicionários fixos de campos e tipos no Utils apenas para descrever DataFrames que o próprio Spark já conhece. Obter as colunas de qualificação, agregações e resultado final a partir de `.columns` e `.schema`. Quando uma validação comparar um resultado calculado com o resultado materializado, utilizar a estrutura capturada do resultado original como referência, sem reconstruir manualmente sua definição.

Distinguir a estrutura produzida pela rotina da estrutura física do destino. O destino orienta a publicação, não os cálculos negociais. Preservar contratos explícitos de tipos ou formatos apenas quando exigidos pelo negócio, pela origem, pela interface técnica ou pela governança, e mantê-los em uma única fonte apropriada.

Derivar a estrutura também nos caminhos sem registros, sem participantes ou sem lotes. Não depender da existência da primeira onda ou do primeiro registro para conhecer as colunas. Quando for necessário construir um DataFrame vazio, preservar a mesma semântica e estrutura da operação real, preferencialmente reutilizando sua definição ou transformação.

A consulta a metadados e a composição de projeções não devem acrescentar ações distribuídas apenas para descobrir a estrutura dos dados.

## 7. Configuração inicial e autonomia do desenvolvedor

A configuração inicial deve ser declarativa, direta e facilmente editável. O desenvolvedor deve escolher conscientemente os parâmetros que são de sua responsabilidade, como domínio, destino, área de trabalho, data específica quando permitida, recursos computacionais e ativação de logs.

- Obter a identificação oficial do ambiente pela plataforma, quando disponível.
- Aceitar tratamentos condicionais simples quando tornarem o comportamento por ambiente explícito e legível.
- Derivar informações de infraestrutura automaticamente quando houver uma regra estabelecida, sem introduzir convenções não verificadas.
- Representar parâmetros opcionais com `None` quando esse for o contrato da interface; não enviar a string `'None'` como substituto.
- Evitar mecanismos obrigatórios de versionamento, cálculo de hash ou identificação redundante quando não houver requisito de rastreabilidade que os justifique. Preservar requisitos reais de auditoria e identificação da execução.
- Habilitar a exibição segura das configurações por padrão, quando o gerenciador suportar essa opção.
- Preferir logs detalhados desativados por padrão e permitir sua ativação pelo desenvolvedor. Não confundir logs de diagnóstico com avisos essenciais, métricas operacionais ou registros obrigatórios de auditoria.

Autonomia significa decisões explícitas, não ausência de controles de integridade, segurança, permissões ou governança.

Não transformar uma garantia operacional assumida pelo desenvolvedor em um novo bloqueio de aplicação sem necessidade demonstrada. Discutir e obter concordância antes de introduzir flags, parâmetros obrigatórios, restrições de nomes, validações adicionais, mecanismos de exclusividade, idempotência ou mudanças de arquitetura que alterem a operação acordada. Riscos expressamente aceitos devem ser registrados, sem reintroduzir unilateralmente os controles dispensados; requisitos obrigatórios da plataforma e de integridade permanecem aplicáveis.

### 7.1. Data de execução

A data de execução é um parâmetro crítico: pode alterar a população analisada, a janela temporal e o destino dos resultados.

Antes de definir um tratamento de datas, compreender a precedência das variáveis no gerenciador, o formato encaminhado ao driver e como a rotina consome o valor.

- Em desenvolvimento, utilizar a data padrão do ambiente quando não houver uma data específica.
- Em produção orquestrada, utilizar a data oficial do agendador quando nenhuma sobrescrita autorizada for informada.
- Uma data manual, quando permitida, deve substituir efetivamente a data de referência da rotina, sem alterar indevidamente a variável oficial da plataforma.
- Não renomear ou substituir chaves de ambiente existentes sem verificar todos os consumidores.
- Utilizar o fuso horário e os formatos estabelecidos pela plataforma e pelo negócio.
- Exibir a data efetivamente utilizada no painel inicial.
- Não adotar silenciosamente a data atual se a data oficial estiver ausente, inválida ou se não for possível determinar o período correto.

## 8. Consultas SQL e regras de negócio

**As consultas SQL do projeto devem estar na rotina principal, próximas da etapa negocial que justificou sua existência.**

- Escrever a consulta completa, formatada e legível; expor tabelas, colunas, filtros, condições, joins, agrupamentos e cálculos.
- Manter os parâmetros negociais visíveis e aplicar filtros com valores coerentes com a data e o contexto da execução.
- Preferir chamadas diretas ao conector ou ferramenta de leitura, evitando criar uma variável intermediária apenas para armazenar uma consulta utilizada uma vez, salvo quando a API, reutilização ou estratégia técnica exigir.
- Módulos utilitários podem implementar mecanismos genéricos de execução, parametrização, particionamento e distribuição de consultas. Não devem esconder o conteúdo negocial dessas consultas.
- Validar identificadores e parâmetros interpolados, utilizando parametrização segura quando suportada pela interface e sem expor credenciais ou dados sensíveis.
- Preservar o processamento na origem quando ele reduzir o volume transferido e fizer parte da estratégia de desempenho.
- Não dividir uma consulta consolidada em várias leituras somente para acompanhar a divisão narrativa das células.
- Não alterar joins, filtros, projeções, agregações, semântica de nulos ou limites de datas apenas para tornar a consulta mais legível.

As regras de negócio devem ser compreensíveis no notebook sem a necessidade de procurar uma função escondida no Utils. Algoritmos técnicos reutilizáveis podem ser chamados explicitamente quando necessários.

## 9. Performance e processamento distribuído

### 9.1. Princípios obrigatórios

- Performance acima da legibilidade; não adicionar trabalho computacional sem necessidade comprovada.
- Aproveitar o processamento distribuído e o pushdown de filtros e agregações quando apropriado.
- Preservar estratégias de particionamento, paralelismo, persistência, materialização, reutilização, descarte e tratamento de dados que tenham sido tecnicamente estabelecidas.
- Não substituir operações distribuídas por processamento no driver sem justificativa.
- Não adicionar `count()`, `show()`, `collect()`, `toPandas()`, `display()`, `cache()`, `persist()`, `repartition()`, `coalesce()` ou escritas intermediárias apenas para visualização, debug permanente ou organização estética.
- Quando uma ação ou materialização for necessária, considerar seu custo, volume, posição no fluxo e possibilidade de reutilização. Preservar as operações exigidas pela estratégia existente.
- Não recomputar DataFrames ou repetir consultas pesadas para produzir métricas que possam ser obtidas pelo mecanismo de monitoramento já utilizado.
- Não alterar estratégias de joins, broadcast, shuffle ou tratamento de skew sem evidência de benefício e verificação de equivalência.

### 9.2. Recursos Spark e adaptação ao ambiente

Manter a configuração de recursos explícita e agrupada por finalidade: driver, executores, alocação dinâmica, estabilidade, serialização, particionamento, execução adaptativa, broadcast, leitura e armazenamento.

Quando a plataforma permitir, utilizar a capacidade disponível e autorizada de cada ambiente de forma adaptativa, evitando tetos arbitrários. Desenvolvimento e produção podem possuir capacidades e cotas distintas.

- Entender a diferença entre executores mínimos, iniciais, máximos e efetivamente alocados.
- Não confundir expansão dinâmica com garantia de uso integral do cluster.
- Não aumentar a capacidade sem considerar memória, CPU, tamanho dos executores, cotas, disponibilidade, concorrência e políticas corporativas.
- Não inventar limites, valores padrão, filas ou cotas desconhecidas.
- Agrupar parâmetros compartilhados em uma única declaração quando for necessário manter valores coerentes entre a configuração e a abertura da sessão.
- Preservar integralmente os parâmetros estabelecidos para um projeto quando o objetivo for apenas organizacional.

### 9.3. Bancos de dados e fontes externas

A capacidade computacional do Spark e a capacidade do banco de dados são restrições diferentes. Mais executores não significam automaticamente maior vazão de leitura.

- Manter concorrência, partições JDBC, lotes, ondas, fetch size, timeout e tentativas sob controle técnico.
- Respeitar os limites autorizados da origem e não multiplicar conexões apenas porque há mais recursos Spark.
- Considerar que tentativas, tarefas especulativas e outras operações podem afetar a concorrência efetiva.
- Não executar testes de carga, consultas volumosas ou gravações exploratórias sem autorização e condições adequadas.
- Conservar estratégias de extração e mecanismos de proteção comprovados, inclusive em projetos com centenas de milhões de registros.

### 9.4. Armazenamento, cotas e escalabilidade

Em projetos com processamento por ondas ou lotes, dimensionar o fluxo para o crescimento do público e do volume de registros, não apenas para a última execução bem-sucedida.

- Distinguir o volume bruto lido do volume efetivamente materializado. Quando a estratégia comprovada agrega resultados por lote, não gravar toda a base bruta apenas para facilitar a consolidação.
- Controlar a quantidade de arquivos por etapa, o acúmulo de resultados intermediários e a quantidade de arquivos permanentes por publicação. Considerar o efeito do histórico de execuções.
- Quando o armazenamento possuir cotas de nomes (como HDFS), contabilizar arquivos, diretórios, marcadores, metadados e temporários de commit, inclusive tentativas e reservas para a publicação final. Cota de nomes e capacidade em bytes são restrições distintas.
- Consultar os limites reais do ambiente quando necessário; preservar margens de segurança, limites de arquivos e verificações de capacidade já estabelecidos.
- Evitar limpeza indiscriminada de áreas de trabalho. Preservar somente os dados necessários à recuperação e definir a limpeza segura dos resíduos de execuções anteriores conforme a política aprovada.
- Avaliar a relação entre paralelismo de escrita e quantidade de arquivos. Não presumir que publicar um único arquivo será sempre mais eficiente, nem aumentar o número de arquivos sem considerar as cotas e o volume futuro.
- Identificar projeções de crescimento como estimativas, não como benchmarks. Não prometer capacidade, vazão ou compatibilidade produtiva com base apenas em uma execução de Modelagem.

## 10. Preparação da execução e painel inicial

A preparação deve resolver o contexto real da execução antes de iniciar o processamento negocial:

- Inicializar o monitoramento, quando existente.
- Recuperar o ambiente, parâmetros canônicos e data de referência no processo que executará o trabalho.
- Determinar o destino e os caminhos de trabalho conforme as convenções verificadas.
- Conferir as configurações efetivas, a disponibilidade dos recursos necessários e as garantias de integridade.
- Inicializar os conectores necessários, respeitando a ordem e o comportamento da infraestrutura.

Em seguida, apresentar uma célula exclusivamente informativa, com `print()` objetivos e agrupados por assunto. Não criar uma função de impressão genérica apenas para esse painel. Loops simples são adequados para listas de parâmetros.

O painel deve apresentar, quando aplicável:

- Ambiente, identificação do projeto, data resolvida, sessão e aplicação.
- Schema, tabela de destino, caminhos de trabalho e publicação.
- Parâmetros negociais efetivos, destacados.
- Recursos e configurações computacionais efetivas, incluindo alocação dinâmica e SQL.
- Parâmetros técnicos utilizados pelas funções auxiliares.
- Chaves, nomes dos atributos publicados e informações relevantes da saída e do destino, quando disponíveis, sem reconstruir um contrato fixo apenas para exibição.
- Avisos, verificações pendentes e disponibilidade do destino.

Consultar os valores reais das variáveis e configurações; não duplicar valores manualmente para produzir o painel. Diferenciar configuração solicitada, configuração efetivamente disponível na sessão e recursos realmente alocados. Quando um valor não estiver disponível, informar essa condição em vez de inventar um valor ou interromper a execução apenas por uma falha de diagnóstico.

A exibição das configurações no gerenciador e o painel da rotina possuem propósitos distintos: a primeira informa os argumentos encaminhados; o segundo confirma o contexto efetivo do projeto. Reutilizar mecanismos existentes e evitar impressões redundantes sem valor operacional.

Nunca imprimir senhas, tokens, chaves, credenciais, conteúdos de arquivos de autenticação, dados pessoais ou configurações sensíveis. Preferir listas explícitas de informações autorizadas. Não confiar exclusivamente em mascaramento baseado no nome de uma variável sem avaliar sua cobertura.

O painel não deve iniciar jobs Spark, consultar dados volumosos, realizar novas extrações ou materializar DataFrames.

## 11. Avisos, validações e continuidade da execução

**Avisar e continuar sempre que for tecnicamente seguro. Interromper somente quando não houver uma forma correta e segura de prosseguir com a operação.**

O código deve dar autonomia ao desenvolvedor e não transformar recomendações, expectativas ou divergências de desempenho em bloqueios arbitrários. Evitar ao máximo `raise RuntimeError()` e outras exceções explícitas desnecessárias. Não usar exceções como mecanismo habitual de validação informativa.

Formato preferencial de aviso:

```python
if conf.get("spark.scheduler.mode", "FIFO") != "FAIR":
    print(
        "[AVISO] spark.scheduler.mode | "
        "Esperado: FAIR | "
        f"Encontrado: {conf.get('spark.scheduler.mode', 'FIFO')}"
    )
```

Esse exemplo aplica-se quando a divergência é apenas operacional e não compromete uma precondição de correção. Se o algoritmo depender da configuração, preservar a proteção correspondente.

| Situação | Tratamento esperado |
|---|---|
| Configuração diferente da recomendada | Informar esperado e encontrado; continuar se seguro. |
| Recursos abaixo da expectativa | Avisar e continuar dentro da capacidade disponível. |
| Informação de diagnóstico indisponível | Informar; não bloquear o processamento por esse motivo. |
| Resultado intermediário vazio | Informar e aplicar a semântica negocial correta, sem presumir erro ou sucesso. |
| Falha temporária de conexão | Utilizar as tentativas e proteções técnicas estabelecidas. |
| Destino indisponível | Informar; continuar apenas as etapas independentes e impedir publicação inválida. |
| Data obrigatória inválida ou ausência de fonte essencial | Não produzir resultado com valores inventados; impedir as operações dependentes. |
| Dados incompletos, arquivos corrompidos ou sobreposição de caminhos | Preservar a integridade; bloquear a operação insegura. |
| Falha definitiva em operação indispensável | Registrar a causa e o impacto; não mascarar o erro como execução bem-sucedida. |

Quando possível, impedir apenas a operação afetada, mantendo a execução das etapas independentes. Não continuar etapas dependentes de variáveis não inicializadas, dados incorretos ou resultados incompletos.

Não substituir indiscriminadamente exceções existentes por `print()`. Antes de dispensar uma proteção, entender por que ela existe. Não usar `except Exception: pass`, retornos fictícios ou valores padrão que ocultem falhas. Em diagnósticos opcionais, tratar a indisponibilidade sem esconder a causa quando ela for útil para investigação.

Avisos e status finais devem distinguir claramente processamento concluído, parcial, falho, publicação realizada e publicação não realizada.

## 12. Integridade, validação, publicação e encerramento

A rotina principal deve tornar explícitos a semântica da saída e a sequência de validação e publicação, sem reproduzir mecanismos técnicos complexos já fornecidos por ferramentas auxiliares. Distinguir integridade negocial, estrutura calculada e compatibilidade com o destino físico.

- Preservar a semântica dos atributos, chaves, tipos necessários aos cálculos, nulos e critérios de completude; permitir evolução da nomenclatura e da estrutura quando autorizada.
- Verificar destinos antes de operações dependentes deles; não presumir que uma tabela existe ou que seu caminho físico é seguro.
- Separar áreas de processamento temporário e publicação oficial.
- Não sobrescrever, apagar ou publicar em destinos não validados. Operações manuais de manutenção autorizadas em Modelagem devem ser separadas do fluxo automático de publicação.
- Não ignorar silenciosamente arquivos ausentes, corrompidos, lotes incompletos ou inconsistências que possam comprometer os resultados.
- Utilizar os mecanismos de staging, publicação segura e controle de cobertura adequados ao projeto.
- Preservar dados intermediários quando forem necessários para recuperação ou investigação de falhas, conforme a política de armazenamento.
- Limpar somente recursos pertencentes à execução e cuja remoção seja segura.
- Registrar métricas úteis sem criar ações distribuídas desnecessárias. Considerar que a execução manual de células pode incluir intervalos de espera na duração total.
- Apresentar um resumo final verdadeiro, distinguindo resultado produzido de resultado publicado.

### 12.1. Publicação orientada pela estrutura do destino

Preferir o mecanismo de escrita oficialmente suportado pela plataforma. Uma estratégia que funcionou em Modelagem não é, por esse motivo, homologada em Produção. Operações físicas diretas no armazenamento, como `rename`, exigem permissões e condições específicas; não as tornar obrigatórias quando a interface nativa de escrita em tabela for o mecanismo acordado.

Para projetos em evolução que adotem publicação dinâmica, obter a estrutura real da tabela de destino e projetar o resultado na ordem exigida pela interface de escrita. Não fixar no Utils o nome da tabela, o número de colunas ou um segundo schema obrigatório, nem exigir variáveis manuais redundantes para identificar o destino.

Exemplo ilustrativo de publicação Spark em modo append, quando essa for a estratégia aprovada:

```python
schema_destino = spark.table(tabela).schema

(
    tabela_final
    .select(*schema_destino.fieldNames())
    .write
    .mode("append")
    .insertInto(tabela)
)
```

O exemplo demonstra a projeção dinâmica, não substitui os controles de staging, cotas, integridade e quantidade de arquivos necessários ao projeto. `insertInto()` resolve colunas por posição; selecionar as colunas na ordem do destino evita depender da ordem de construção do DataFrame.

- Permitir selecionar uma versão diferente da tabela pelo parâmetro de destino, sem alterar o Utils. Resolver o schema lógico e a localização física conforme o ambiente e as convenções verificadas.
- Quando a projeção de um subconjunto da saída estiver autorizada, não exigir que o destino possua todas as colunas calculadas. Se houver uma coluna no destino ainda não calculada, não inventar valores, preencher nulos silenciosamente ou omitir a incompatibilidade.
- Utilizar as regras nativas de compatibilidade de escrita, sem conversões manuais generalizadas ou alterações de configurações de coerção sem aprovação. Manter as validações de integridade do resultado calculado independentemente da estrutura do destino.
- Não acrescentar verificações prévias ou posteriores redundantes que reexecutem processamento volumoso ou imponham um contrato fixo que o projeto ainda não definiu. Não confundir flexibilidade estrutural com autorização para publicar dados incorretos.

### 12.2. Política de publicação e riscos operacionais

Definir com o desenvolvedor a semântica de publicação: append, substituição, atualização, repetição de execuções, exclusividade e recuperação de falhas. Não presumir que toda publicação precise ser idempotente ou que toda data deva ser única na tabela histórica.

Quando execuções repetidas forem permitidas em Modelagem, não bloquear uma nova inserção por já existir a mesma data. Se a unicidade de datas em Produção for uma garantia operacional aceita, não acrescentar automaticamente um controle de concorrência ou de duplicidade na aplicação. Distinguir a unicidade das chaves dentro do resultado de uma rodada da unicidade dos registros acumulados na tabela de destino.

O modo append não garante exclusividade, idempotência ou reversão atômica de uma operação com falha. Não repetir automaticamente uma publicação de resultado incerto sem política de recuperação acordada. Preservar o staging quando necessário à investigação, informar o estado real da publicação e não limpar recursos indispensáveis à recuperação.

### 12.3. Notebook de manutenção e DDL em Modelagem

Quando houver necessidade de administrar tabelas em ambiente de desenvolvimento, manter um notebook independente da rotina de produção, dedicado ao controle manual do desenvolvedor.

- Reutilizar os gerenciadores existentes, inicializando apenas os recursos necessários à manutenção. Não carregar conectores, orquestradores ou utilitários de processamento financeiro ou negocial que não sejam necessários ao DDL.
- Manter o nome da tabela editável e derivar seu caminho físico conforme a convenção comprovada. Permitir versões da tabela por nome, com localizações independentes, sem criar um sistema de versionamento ou uma variável adicional de versão.
- Manter o DDL explícito em um único bloco com os campos, tipos e comentários. Não separar a definição em listas artificiais de etapas de processamento, nem reconstruir o SQL com funções desnecessárias.
- Se o comportamento aprovado for criar quando inexistente e recriar quando existente, implementá-lo diretamente, sem flag de recriação. Informar na descrição da célula que a operação é destrutiva quando a tabela já existe.
- Disponibilizar operações independentes para consultar a estrutura, listar tabelas do schema, limpar dados, adicionar colunas e excluir uma tabela específica sem recriá-la. Operações manuais adicionais podem ficar comentadas por padrão. Não alterar o destino principal apenas para consultar ou excluir outra tabela.
- Permitir a evolução de colunas durante Modelagem, sem impor um número fixo de campos. Quando a plataforma não suportar determinada alteração de schema, utilizar uma alternativa autorizada, deixando explícito se ela exige recriação e perda de dados.
- Restringir a manutenção ao ambiente e ao escopo autorizados. Em tabelas externas, não presumir que `DROP TABLE`, `TRUNCATE TABLE` ou `DROP COLUMN` possuem suporte ou efeitos físicos idênticos em todas as plataformas. Verificar arquivos remanescentes antes de recriar sobre uma localização anterior; não apagar caminhos arbitrários para contornar limitações.

O notebook de manutenção não é uma etapa a executar integralmente como parte do processamento produtivo. As operações destrutivas devem permanecer sob controle manual e consciente do desenvolvedor, sem introduzir confirmações ou mecanismos adicionais quando não forem necessários à política acordada.

## 13. Conduta esperada do desenvolvedor e do agente

Ao construir qualquer rotina principal sob este padrão:

- Conhecer as interfaces, convenções e restrições reais do ambiente antes de utilizá-las.
- Distinguir fatos verificados, decisões do desenvolvedor e hipóteses técnicas. Não inventar métodos, constantes, tabelas, limites, valores ou evidências de desempenho.
- Utilizar documentação e implementações existentes como referências técnicas; templates são referências de organização e infraestrutura, não substitutos das necessidades do projeto.
- Entender as dependências antes de introduzir funções ou variáveis e avaliar o impacto sobre o fluxo completo.
- Apresentar cada etapa com seu Markdown e seu código correspondente, salvo as exceções informativas previstas neste documento.
- Não introduzir funcionalidades, dependências ou abstrações que não sejam necessárias ao objetivo da rotina.
- Explicitar e obter concordância sobre novas decisões que afetem regras de negócio, desempenho, concorrência, armazenamento, integridade ou publicação. Distinguir as decisões autorizadas dos detalhes de implementação; não acrescentar unilateralmente proteções, restrições ou funcionalidades fora do escopo. Se uma decisão nova for indispensável, apresentar seu impacto e as alternativas antes de incorporá-la.
- Validar localmente o que for possível e informar claramente o que depende de teste no ambiente real. Não afirmar que um código foi executado, homologado ou comparado sem evidência.
- Em revisões de projetos existentes, partir da versão efetivamente aprovada; conferir as dependências entre a rotina principal, o Utils e os gerenciadores, incluindo SQL, aliases, referências por nome, schemas vazios e caminhos de falha. Comparar o comportamento anterior e o novo, não apenas a sintaxe.
- Quando a mudança for exclusivamente organizacional ou de nomenclatura, testar com os nomes originais e com nomes alterados; verificar a equivalência dos cálculos, o encadeamento das células e a ausência de novas ações Spark no fluxo normal. Testes simulados não comprovam desempenho, permissões ou execução distribuída real.
- Ao entregar um pacote completo, preservar os arquivos não afetados, conferir os gerenciadores (preferencialmente byte a byte quando devem permanecer inalterados), atualizar documentação e testes pertinentes, validar a integridade do arquivo final e disponibilizar o artefato efetivamente gerado.
- Não expor credenciais ou executar operações destrutivas, publicação oficial ou testes de carga sem autorização adequada.

## 14. Checklist de aceitação

Antes de considerar uma rotina principal adequada a este padrão, verificar:

- [ ] A leitura de cima para baixo conta a história negocial completa.
- [ ] Cada etapa relevante possui Markdown explicativo e código correspondente.
- [ ] As células estão suficientemente divididas, sem comprometer performance ou unidades técnicas indivisíveis.
- [ ] As consultas SQL e regras de negócio estão visíveis na rotina principal.
- [ ] Os parâmetros negociais estão destacados, com uma única fonte de verdade.
- [ ] Todos os atributos publicados têm seus nomes centralizados na rotina principal, com referências consistentes no Utils; colunas técnicas e físicas de origem permanecem explícitas.
- [ ] A chave negocial deriva dos atributos centralizados; não há definições duplicadas de schemas, listas de campos ou tipos que possam ser obtidos dos resultados reais.
- [ ] O namespace e a ordem de inicialização garantem que os utilitários utilizem os parâmetros efetivos, inclusive nos caminhos vazios.
- [ ] Os parâmetros técnicos internos estão junto às ferramentas que os utilizam.
- [ ] As configurações computacionais e decisões do desenvolvedor estão explícitas.
- [ ] O ambiente, a data e os destinos são resolvidos conforme convenções verificadas.
- [ ] O painel inicial apresenta valores efetivos, sem expor informações sensíveis.
- [ ] Não existem funções ou classes declaradas na rotina principal, nem variáveis ou abstrações criadas sem necessidade.
- [ ] A divisão em etapas não introduz consultas, ações ou materializações desnecessárias.
- [ ] O uso de recursos computacionais respeita os limites do ambiente e das fontes externas.
- [ ] Divergências informativas geram avisos claros, em vez de interrupções arbitrárias.
- [ ] Proteções de integridade, segurança e publicação permanecem efetivas.
- [ ] A publicação usa o mecanismo acordado e, quando dinâmica, obtém as colunas e a ordem da tabela real, sem contratos fixos ou conversões silenciosas desnecessárias.
- [ ] Repetição de execuções, exclusividade e recuperação seguem a política aprovada, sem bloqueios não acordados.
- [ ] O dimensionamento do armazenamento considera arquivos, cotas, bytes, temporários e crescimento do histórico.
- [ ] Quando existente, o DDL de Modelagem é simples, independente do fluxo produtivo e permite evolução e manutenção manual das tabelas.
- [ ] As métricas e os resultados finais refletem o estado verdadeiro da execução.
- [ ] As limitações e verificações ainda não realizadas estão identificadas.
- [ ] As decisões arquiteturais novas foram acordadas, os arquivos não afetados foram preservados e a entrega foi efetivamente verificada.

---

**Diretriz final:** o desenvolvedor deve encontrar na rotina principal todas as decisões que determinam o resultado do projeto e todas as escolhas relevantes para sua execução. A complexidade técnica deve permanecer onde for necessária para obter performance, segurança e reutilização, sem esconder a história negocial nem retirar a autonomia do desenvolvedor. Centralizar o que pode evoluir, obter automaticamente o que a plataforma já conhece e manter explícito o que é apenas técnico. Não acrescentar complexidade para resolver problemas que o projeto não possui.
