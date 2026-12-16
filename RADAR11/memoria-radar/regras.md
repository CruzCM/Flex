# Catálogo negocial e casos de aceite

## Regras do individual e seus limites

As réguas abaixo foram extraídas de `calcular_motor_v8`, c35, e de sua chamada oficial na c39. Consideram os movimentos efetivos BRL. O mapa interno distingue participação temática e orçamentária. O orçamento oficial compara saída total a entrada total. As concentrações oficiais dividem a saída da classe pela renda presumida. O painel permite simular renda presumida e entradas realizadas. [Notebook individual](../RADAR0/radar_individual_novo.ipynb)

| Componente | Regra identificada no código |
| --- | --- |
| Resultado do período | Base orçamentária menos saídas, a centavos. Razão saída/base a seis casas com arredondamento HALF_UP. Sem razão se denominador ausente ou zero, ou total de transações zero. |
| Faixas da razão | Abaixo de 0,75 superávit acentuado. De 0,75 inclusive a 0,95 exclusive superávit moderado. De 0,95 a 1,05 inclusive neutro. Acima de 1,05 até 1,25 inclusive déficit moderado. Acima de 1,25 déficit acentuado. |
| Indeterminado | Proporção estritamente maior que 75% dá 99 pontos a categorização. No limite exato, zero. |
| Essenciais | 0 pontos abaixo de 50%, 1 de 50% até abaixo de 75%, 2 a partir de 75%. |
| Não essenciais e obrigações | 0 abaixo de 30%, 1 de 30% até abaixo de 45%, 2 a partir de 45%. |
| Futuro | 2 abaixo de 20%, 1 de 20% até abaixo de 30%, 0 a partir de 30%. |
| Pontos de orçamento | Para essenciais, flexíveis e obrigações, déficit acentuado soma 2, neutro ou déficit moderado soma 1, superávit soma 0. Para futuro, superávit acentuado soma 2, neutro ou superávit moderado soma 1, déficit soma 0. |
| Pontos de perfil | Na ordem essenciais, flexíveis, futuro e obrigações, perfil 1 agrega (0,1,0,2), perfil 2 agrega (1,0,1,0) e perfil 3 agrega (1,0,2,0). Perfil fora desses códigos torna essas parcelas indeterminadas. |
| Exceções | Sem transações ou base percentual ausente, concentração fica indefinida. Com movimentos e base percentual não positiva, o motor zera os pontos de concentração. A ausência de componentes de orçamento ou perfil pode continuar impedindo o vencedor. |
| Decisão | Para cada tema regular somam-se concentração, orçamento e perfil. Categorização usa só a própria concentração. Exigem-se cinco pontuações finais determinadas. O máximo único recebe código 1 a 5, empate recebe 9, pontuação incompleta produz nulo. |

## Qualificação e medição em lote

O [fluxo V6](V6.md) especifica as dependências por célula. O [contrato V5.5](../RADAR4/docs/investigacao-v5.5/dados-regras-contratos.md) contém a linhagem e a ordem dos campos. Esta matriz associa cada regra a uma borda verificável e à revisão que modifica seu alcance.

| Regra | Critério e caso de aceite | Evolução |
| --- | --- | --- |
| Público | Uma linha por data/MCI. MCI ausente sai da seleção. Registro no instante inicial entra, no início da data de execução fica fora. O maior timestamp de inclusão determina a sincronização de referência. | Janela móvel em variantes antigas, primeiro dia do mês anterior nas tardias. |
| Produto e estado | Conta 6 ou cartão 9 com estado 0. Futuro 1 e cancelado 9 fora. Na V6, a seleção de pares agência/conta usa o conjunto pré-filtrado 6/9. Um cartão com conta preenchida pode influir na unicidade. | No individual a conta elegível exigia produto 6. Revisões da tabela inicial experimentam o escopo. |
| Agro | Nicho principal S nos códigos 31, 45, 59, 60, 61, 76, 88, 125, 133, 165 ou 210 produz flag textual falsa. Esse valor significa identificação nos nichos. | Restritivo na tabela inicial e V2 interno. Informativo desde o lote V3. Diferente de identificar categoria transacional Agro. |
| PF | Basta um movimento de tipo de pessoa 1 no universo do MCI. A próxima flag fica nula quando PF não foi alcançada. | Qualificação precede medição. |
| Conta | Marca BB 999999999, agência presente e conta preenchida. Mínimos e máximos de agência e conta precisam coincidir. Agência não negativa e conta numérica conversível. Zeros à esquerda são retirados na conversão. Extremos de texto são avaliados antes disso. | Uma conta permite um calendário. Múltiplas representações da conta requerem caso de homologação. |
| CPF | Uma única identidade não nula pelos extremos na PF e conta única. Vários registros do mesmo CPF permitem avançar. | Vincula renda. Validação formal dos dígitos ocorre no PIX. |
| Renda | Último registro de renda por CPF. Valor zero presente é disponível. Nulo reprova. Resultado do período multiplica a renda pela quantidade de ciclos. | Sem corte explícito pela data de execução na dimensão. |
| Macroperfil | Última data no intervalo inclusivo de seis meses até a execução. Um valor não nulo distinto no topo é aceito. Valores distintos invalidam a escolha. | No individual há tratamento distinto para ambiguidade. O lote decide existência de código, sem pontuar temas. |
| Ciclo | Cadastro mais recente da agência/conta. Ausência de dia cadastral assume 1 só no cálculo. Dias altos limitados ao fim do mês. Usa sincronização +1, calcula a véspera do ciclo aberto e recua os ciclos completos. | Nas revisões tardias separa-se o ciclo calculado do ciclo atualizado. |
| Participação | PF, conta, CPF, renda, macroperfil e fim no mês atual ou anterior. Falha de requisito conserva a linha na população e a exclui da leitura financeira. | Agro deixou a conjunção na V3. |
| Movimentos | Data de transação na janela oficial, crédito independente de CSM ou débito com CSM=S. Exclusão de outra moeda se dá na contagem, por movimento. CX, EVT, DVS, OCTR e IR ficam fora da conjunção. | O estudo mediu impacto por natureza e produto. V3 usava contexto adicional para reconciliar. |
| Titularidade | Igualdade de tipo e documento com complemento do PIX por chave. CPF 11 ou CNPJ 14 dígitos, domínio positivo, zeros iniciais restaurados, dois dígitos válidos e rejeição de repetição. Sem confirmação, mantém. | V3 usava evidência documental no produto 6 e heurística residual. V4 ampliou para 6/9 e retirou heurística. |
| Contagem e nulidade | Contagem bruta BRL inclui as pontas próprias. Líquida exclui todas as próprias. Envios contam apenas os débitos próprios. Cada quantidade entre zero e bruto. Envios ≤ bruto − líquido. Não participante tem três nulos. | Três campos a partir da integração V3. Zero exige avaliação concluída. |
| Publicação | Mesma chave de execução e MCI, população preservada após reintegrar os agregados. Data já publicada equivalente exige confirmação de equivalência. Divergência exige tratamento explícito. | Evoluiu da sobrescrita da tabela inicial à preservação das datas. |

As diferenças de calendário, produto, CPF e perfil têm evidência direta nas [revisões da tabela inicial](V2.md), [plano de integração](../RADAR3/radar_v3/PLANO_ETAPA2.md) e [notebook oficial, c12–40](../RADAR6/radar_todos_v8.ipynb).

## Dicionário da publicação oficial

| Campos na ordem do contrato | Significado |
| --- | --- |
| 1–3. `DT_EXEA`, `CD_CLI_REF`, `TS_INCL_TRAN_REF` | Data lógica, identificador do cliente e maior inclusão observada no público. |
| 4–6. `FLAG_AGRO`, `FLAG_PESSOA_FISICA`, `FLAG_CONTA_CORRENTE_BB_UNICA` | Nicho com convenção invertida, existência de PF e determinação da conta. |
| 7–10. `DD_INC_MM_CLC_BLC_REF`, `FLAG_CPF_UNICO`, `FLAG_RENDA_PRESUMIDA_DISPONIVEL`, `VL_REN_PRES_REF` | Dia como cadastrado, unicidade de identidade, disponibilidade e montante de renda de referência. |
| 11–12. `FLAG_MACROPERFIL_VALIDO`, `CD_MAC_PRFL_CLI_REF` | Possibilidade de determinar o perfil e o código encontrado. |
| 13–16. `DT_INI_REF`, `DT_FIM_REF`, `FLAG_CICLO_ATUALIZADO`, `FLAG_PARTICIPA_RADAR` | Limites inclusivos, atualidade e decisão final. |
| 17–19. `QT_MOV_CICLO`, `QT_TRANS_TOTAL`, `QT_PIX_PROPRIO_ENVIADO_CICLO` | Quantidades de movimentos brutos, mantidos e envios próprios, respectivamente, em BRL. |

Fonte do contrato: [DDL oficial](../RADAR6/DDL_RADAR_V8.ipynb) e [composição do resultado, c9 e c49](../RADAR6/radar_todos_v8.ipynb).
