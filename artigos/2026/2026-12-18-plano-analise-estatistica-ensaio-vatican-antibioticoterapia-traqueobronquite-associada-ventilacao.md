> ⚠️ **TRADUÇÃO NÃO OFICIAL.** Texto traduzido automaticamente por inteligência artificial (Claude, Anthropic). Não foi revisado nem endossado pela revista *Critical Care Science*, pelos autores do artigo ou pelo autor deste repositório. Podem existir erros de tradução. **Em caso de dúvida, consulte sempre a versão original em inglês.**

# Plano de análise estatística do ensaio VATICAN: antibioticoterapia para traqueobronquite associada à ventilação mecânica

*Título original: Statistical analysis plan for the VATICAN trial: antibiotic therapy for ventilator-associated tracheobronchitis*

| | |
|---|---|
| **Autores** | Bruno Martins Tomazini, Lucas Petri Damiani, Roberta Muriel Longo Roepke, Leandro Utino Taniguchi, Erika Christina Gouveia e Silva, Joana Pedrosa Gasque Cabrera, Debora Patricio de Lima, Adryan Silva de Melo, Mellyssa Martins Torres, Adriano José Pereira, Viviane Cordeiro Veiga, Alexandre Biasi Cavalcanti, Luciano Cesar Pontes de Azevedo, Bruno Adler Maccagnan Pinheiro Besen, em nome dos investigadores do IMPACTO-MR e do VATICAN e da BRICNet |
| **Revista** | Critical Care Science, 2027;39:e20270371 |
| **Tipo de artigo** | Plano de análise estatística (rotulado na revista como *Clinical Report*) |
| **Data de publicação** | 18/12/2026 |
| **DOI** | [10.62675/2965-2774.20270371](https://doi.org/10.62675/2965-2774.20270371) |
| **Artigo original** | [https://criticalcarescience.org/article/statistical-analysis-plan-for-the-vatican-trial-antibiotic-therapy-for-ventilator-associated-tracheobronchitis/](https://criticalcarescience.org/article/statistical-analysis-plan-for-the-vatican-trial-antibiotic-therapy-for-ventilator-associated-tracheobronchitis/) |
| **Licença do original** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

**Atribuição:** tradução de obra licenciada sob CC BY 4.0. Os direitos do texto original pertencem aos autores e à revista *Critical Care Science*. Foram feitas alterações (tradução para o português). Fonte: site da revista (PDF do artigo).

**Nota do tradutor:** (1) O texto-fonte foi extraído do PDF (não havia XML disponível). Na extração, o resumo estruturado saiu com as seções fora de ordem por causa do layout em duas colunas; a ordem foi reconstituída (Contexto, Objetivo, Métodos, Conclusão) com base no conteúdo. (2) A afiliação dos autores consta no original e não foi reproduzida aqui. (3) O texto do artigo faz referência a um Material Suplementar (critérios de elegibilidade, definições de desfechos, adjudicação de infecção e modificações em relação ao protocolo), que não faz parte desta tradução. (4) O conteúdo do quadro da Figura 1 foi traduzido a partir do texto extraído do PDF; a ordem dos itens e dos marcadores pode ter sido reconstituída. (5) Nomes de métodos, modelos e pacotes estatísticos (GAMLSS, BEINF0, MICE, Fine-Gray etc.) foram mantidos conforme o original.

---

## RESUMO

**Contexto:** O VATICAN é um ensaio clínico randomizado de iniciativa dos investigadores, aberto, multicêntrico, de grupos paralelos e de não inferioridade, delineado para avaliar se uma estratégia antibiótica de espera vigilante é não inferior ao tratamento antibiótico de rotina para a traqueobronquite associada à ventilação mecânica.

**Objetivo:** Descrever o plano de análise estatística e os procedimentos de gerenciamento de dados do ensaio VATICAN antes do fechamento do banco de dados.

**Métodos:** Descrevemos brevemente o delineamento do ensaio, as intervenções, os procedimentos de randomização, o tamanho amostral e os desfechos. Também detalhamos os procedimentos de gerenciamento de dados, as definições-chave e a análise estatística planejada para o desfecho primário de dias livres de ventilador, bem como para os desfechos secundários, os desfechos de segurança e as análises adicionais.

**Conclusão:** Seguindo as melhores práticas em ensaios clínicos, relatamos o plano de análise estatística e os procedimentos de gerenciamento de dados antes do fechamento do banco de dados. Esperamos que isso minimize o viés de análise e melhore a interpretação dos resultados futuros do ensaio.

**Palavras-chave:** Ventiladores mecânicos; Respiração artificial; Pneumonia associada à ventilação mecânica; Bronquite; Infecções respiratórias; Agentes antibacterianos; Cuidados críticos

**Registro no ClinicalTrials.gov:** NCT05266066

## INTRODUÇÃO

A *Ventilator-Associated Tracheobronchitis Initiative to Conduct Antibiotic Evaluation* (VATICAN) foi delineada para avaliar se uma estratégia de tratamento antibiótico de espera vigilante é não inferior ao tratamento antibiótico de rotina para a traqueobronquite associada à ventilação mecânica (TAV) [1].

Embora vários estudos tenham avaliado estratégias de prevenção da TAV [2], nenhum ensaio clínico com poder adequado avaliou se a TAV deve ser tratada com antibióticos. Estudos observacionais sugerem um possível benefício dos antibióticos na redução da progressão da TAV para pneumonia associada à ventilação mecânica (PAV) [3,4] e da mortalidade [5], mas uma metanálise não mostrou benefício do tratamento antibiótico sobre desfechos clínicos [2]. Por isso, as diretrizes da *Infectious Diseases Society of America* recomendam contra o tratamento antibiótico de rotina da TAV (recomendação fraca, baixa qualidade de evidência) [6]. Essa discrepância se reflete na prática clínica: uma pesquisa internacional constatou que 42% dos respondentes tratam todos os pacientes com TAV com antibióticos, 26% nunca o fazem e os demais tratam apenas em circunstâncias específicas (por exemplo, disfunção cardiovascular) [7]. Essa heterogeneidade evidencia a necessidade de mais estudos na área [6,8-11]. O ensaio VATICAN teve como objetivo preencher essa lacuna.

Este plano de análise estatística (SAP) descreve os objetivos e procedimentos analíticos do ensaio antes do fechamento do banco de dados, em conformidade com as boas práticas clínicas e para evitar o viés de relato de desfechos.

## MÉTODOS

### Delineamento do ensaio

O VATICAN é um ensaio clínico randomizado de iniciativa dos investigadores, aberto, multicêntrico, de grupos paralelos e de não inferioridade, delineado para avaliar se uma estratégia de tratamento antibiótico de espera vigilante é não inferior ao tratamento antibiótico de rotina para a TAV quanto aos dias livres de ventilação mecânica. O ensaio está sendo conduzido em 43 unidades de terapia intensiva (UTIs) brasileiras e está parcialmente aninhado na plataforma IMPACTO MR [12]. O ensaio foi aprovado pelo Comitê de Ética do centro coordenador, o Hospital Sírio-Libanês (CAAE 48749421.0.1001.5461), e pelos Comitês de Ética de todos os centros participantes. Os participantes não puderam fornecer consentimento informado em razão de sua condição clínica (ventilação mecânica); portanto, o consentimento foi obtido de seus familiares e/ou representantes legais. O ensaio está registrado no ClinicalTrials.gov (NCT05266066) e o protocolo do ensaio foi publicado anteriormente [1].

### Intervenções do ensaio

Os participantes do Grupo de Espera Vigilante não receberam antimicrobianos para a TAV, a menos que surgisse uma indicação não relacionada à TAV (por exemplo, progressão para PAV, choque ou nova disfunção orgânica). Em contraste, aqueles do grupo de tratamento antibiótico receberam 7 dias de antimicrobianos (5 dias se a melhora clínica fosse completa), de acordo com as recomendações de esquema empírico de cada unidade, a serem ajustados com base nos resultados microbiológicos (Figura 1). Antimicrobianos inalatórios não foram permitidos em nenhum dos grupos. Embora os centros tenham sido incentivados a seguir as melhores práticas e os protocolos de prevenção de PAV [13], o ensaio não influenciou diretamente nenhuma outra prática institucional.

**Figura 1.** Descrição dos procedimentos do estudo durante a janela do protocolo de tratamento de 7 dias. *(A figura está disponível no artigo original.)*

Conteúdo do quadro da figura (traduzido do texto extraído do PDF):

- **Espera vigilante:** Não prescrever antibióticos para a TAV. Garantir cobertura antibiótica adequada para infecção do trato respiratório inferior (ITRI) conforme a orientação local. Iniciar antibióticos se: instabilidade hemodinâmica por suspeita de infecção; progressão para PAV (piora da oxigenação e/ou novo infiltrado pulmonar); disfunção orgânica de início recente (por exemplo, ΔSOFA ≥ 2) sem explicação alternativa; diagnóstico de outra infecção. Não iniciar antibióticos se: culturas positivas do trato respiratório inferior (TRI) sem deterioração clínica; febre, leucocitose e/ou secreções traqueais nos primeiros 3 dias.
- **Tratamento antibiótico:** Prescrever antimicrobianos. Ajustar a terapia: amostra positiva do TRI: escalonar ou desescalonar a antibioticoterapia; amostra negativa do TRI: sem ajuste antibiótico. Duração do tratamento: 7 dias; reduzida para 5 dias se houver melhora clínica completa (resolução da febre e da leucocitose e melhora das secreções traqueais).
- Sempre avaliar causas infecciosas ou não infecciosas alternativas para a deterioração clínica.

TAV: traqueobronquite associada à ventilação mecânica; SOFA: *Sequential Organ Failure Assessment*; TRI: trato respiratório inferior; ITRI: infecção do trato respiratório inferior; PAV: pneumonia associada à ventilação mecânica.

### Randomização e cegamento

Os pacientes elegíveis (seção "Critérios de elegibilidade" no Material Suplementar) foram alocados aleatoriamente, na proporção de 1:1, a um de dois grupos. As sequências de randomização foram geradas por um estatístico independente usando o software R [14], com blocos permutados de tamanho não divulgado para preservar o sigilo da alocação, estratificadas por centro e por suspeita de pneumonia viral. A randomização foi realizada por meio de um formulário eletrônico de relato de caso (e-CRF) *online*, automatizado e disponível 24 horas, usando o REDCap® [15,16]. A designação do grupo só foi revelada depois de todas as informações de inclusão terem sido registradas no sistema *online*. Pela natureza da intervenção, pacientes e investigadores não foram cegados para a alocação do tratamento.

### Desfechos

O desfecho primário são os dias livres de ventilador (DLV) em 28 dias, definidos como ficar livre de ventilação mecânica invasiva por pelo menos 48 horas consecutivas (extubação bem-sucedida) [17].

Os desfechos secundários incluem a sobrevida livre de PAV em 28 dias (desfecho secundário-chave), a mortalidade por todas as causas em 28 dias, a incidência de PAV em 14 e 28 dias, os dias livres de UTI em 28 dias, os dias livres de antibióticos em 28 dias, a variação do escore *Sequential Organ Failure Assessment* (SOFA) entre a randomização e o dia 7 e a incidência cumulativa de isolamento de bactérias multirresistentes em 28 dias.

Os desfechos secundários de segurança incluem a incidência de infecções hospitalares com cultura positiva e de eventos adversos graves, ambos em 28 dias. As definições completas dos desfechos estão disponíveis no protocolo do ensaio publicado anteriormente [1] e na seção de definições e desfechos do estudo do Material Suplementar.

### Tamanho amostral

O tamanho amostral foi estimado com base na não inferioridade da estratégia de espera vigilante em comparação com 7 dias de antibióticos. Assumindo um DLV médio de 7,69 dias, um coeficiente de variação de 1,38, uma margem de não inferioridade correspondente a uma razão de médias de 0,80, uma taxa de erro tipo I unicaudal de 5% e poder de 80%, são necessários 295 pacientes por grupo (590 no total), considerando uma taxa antecipada de 10% de perda de seguimento ou desistências.

A margem de não inferioridade de 20%, considerada clinicamente aceitável pelo comitê diretivo, corresponde a uma diferença absoluta de 1,5 DLV em 28 dias, com base em uma média de 7,69 DLV (desvio padrão [DP] 10,67 dias) observada em pacientes com TAV em um estudo anterior [3].

## PLANO DE ANÁLISE ESTATÍSTICA

### Princípios gerais

A análise primária será conduzida na população por intenção de tratar (ITT), definida como todos os participantes que atendem aos critérios de inclusão e exclusão, são randomizados e para os quais se obtém consentimento para o uso dos dados [18]. Os pacientes serão analisados de acordo com o grupo para o qual foram randomizados, independentemente do tratamento recebido ou de qualquer desvio subsequente da estratégia designada.

Embora a análise por protocolo (PP) seja geralmente recomendada como estrutura analítica primária em ensaios de não inferioridade, a estrutura ITT pode levar a estimativas mais conservadoras em ensaios de antimicrobianos [19]. A população ITT será, portanto, usada para o desfecho primário e para todas as análises de desfechos secundários, salvo especificação em contrário. Como análise de sensibilidade primária para a comparação de não inferioridade, também será realizada uma análise PP tradicional, excluindo os participantes que não aderiram aos grupos de tratamento.

### Dados faltantes

Prevê-se um mínimo de dados faltantes para os componentes do desfecho primário, pois monitoramos 100% dos formulários de relato de caso durante a implantação do ensaio. Consultas ativas aos dados e monitoramento foram mantidos durante todo o ensaio para minimizar valores faltantes. Se houver dados faltantes para o desfecho primário (< 5%), será realizada uma análise de casos completos. Não está planejada imputação formal para pacientes com dados faltantes do desfecho primário. Como o estado de suporte ventilatório e o estado vital são coletados diariamente durante todo o seguimento, os pacientes com dados faltantes sobre o suporte ventilatório terão sua contagem de DLV carregada a partir da última avaliação diária válida. Isso pode ocorrer com participantes que não receberam alta, mas foram transferidos para outro hospital durante o seguimento de 28 dias do estudo. Se o número de pacientes transferidos para outro hospital exceder 5%, realizaremos análises de sensibilidade de pior e melhor cenário.

Se a ausência de dados de covariáveis exceder 5%, será empregada imputação múltipla por equações encadeadas (MICE) para tratar os valores faltantes nos modelos estatísticos. O modelo de imputação incluirá a designação do tratamento, idade, sexo, escore SOFA basal, centro, suspeita de pneumonia viral na randomização (os fatores de estratificação do ensaio) e tempo de permanência na UTI, também usado como variável-limite, se disponível.

Pode haver dados faltantes nas variáveis do SOFA. Manteremos a pontuação original do SOFA [20], mas seguiremos as regras do SOFA 2.0 para o cálculo do SOFA em caso de dados faltantes [21]. Especificamente, para participantes sem dados na randomização em determinado domínio, atribuiremos zero. Para participantes sem dados nos dias subsequentes, carregaremos o valor do dia anterior. Para participantes sedados, atribuiremos a última escala de Glasgow observada no domínio do sistema nervoso central. Para participantes sem medidas de gasometria arterial, atribuiremos o escore respiratório do SOFA com base na razão saturação de oxigênio/fração inspirada de oxigênio (SpO2/FiO2) se a SpO2 for ≤ 98%. As demais situações seguirão o SOFA 2.0.

Para participantes que foram a óbito, atribuiremos um escore SOFA de 20 – o maior SOFA observado no recente desenvolvimento e validação do SOFA 2.0 [21] – pois atualmente não há consenso sobre qual valor de SOFA atribuir nesses casos. Isso garante que o escore SOFA seja truncado em um valor observável fortemente associado à mortalidade. Para a análise secundária *post hoc* do escore SOFA cardiovascular, atribuiremos o valor 4 aos participantes que foram a óbito.

### Fluxo de pacientes

Um diagrama de fluxo da declaração *Consolidated Standards of Reporting Trials* (CONSORT) e de sua extensão para ensaios de não inferioridade [22] será apresentado para mostrar o número de pacientes triados, avaliados quanto à elegibilidade, randomizados, designados a cada intervenção e incluídos na análise ITT final. Serão fornecidos os motivos de exclusão em cada etapa.

### Desvios de protocolo

Como o ensaio é aberto, podem ocorrer desvios de protocolo. Além disso, dada sua natureza de não inferioridade e a necessidade de análises por protocolo (PP), o centro coordenador monitorou e avaliou de perto os desvios de protocolo de acordo com critérios predefinidos.

No grupo de tratamento antibiótico, considerou-se desvio de protocolo se o paciente não recebesse antimicrobianos nas 24 horas após a randomização ou recebesse menos de sete dias de tratamento antibiótico, exceto para os pacientes elegíveis a uma duração de tratamento menor (aqueles com melhora clínica completa), que devem receber pelo menos cinco dias de tratamento antibiótico.

No grupo de espera vigilante, o início de antimicrobianos para a TAV após a randomização, na ausência de outra indicação clara para tratamento antibiótico conforme descrito anteriormente, será considerado desvio de protocolo.

A população PP compreenderá todos os participantes da população ITT que não apresentarem desvios maiores de protocolo, conforme definido acima.

### Características basais

As características basais de todos os participantes serão apresentadas em forma de tabela. As variáveis categóricas serão apresentadas como frequências absolutas e relativas, enquanto as variáveis contínuas ou discretas serão resumidas por média e desvio padrão ou mediana e intervalo interquartil, conforme apropriado.

### Análises interinas

Planejamos análises interinas após a inclusão de 1/3 (196 sujeitos) e 2/3 (392 sujeitos) da amostra estimada com seguimento completo do desfecho primário, a serem conduzidas por um Comitê Independente de Monitoramento de Dados e Segurança (DSMB). Como o VATICAN é um ensaio de não inferioridade, não se previu, conforme o protocolo, interrupção por eficácia ou futilidade, e essas análises destinavam-se exclusivamente a avaliar se o ensaio deveria ser interrompido precocemente por segurança. A interrupção precoce seria considerada se o grupo de tratamento antibiótico fosse claramente superior no desfecho primário (DLV), avaliado com o limite de Haybittle-Peto [23] (p < 0,001) em cada análise interina, sem ajustar o valor de p final para testes sequenciais em grupo. Dado que se espera maior incidência de pneumonia no grupo de espera vigilante, esse desfecho isoladamente não seria considerado motivo de interrupção. Em vez disso, o DSMB ponderaria os DLV e a mortalidade por todas as causas em 28 dias como base primária para sua recomendação (Estatuto do Comitê de Monitoramento de Dados e Segurança [DSMB] NCT – NCT05266066).

### Análise do desfecho primário

A análise principal seguirá a estrutura de intenção de tratar, na qual a hipótese nula é que o número de DLV em 28 dias no grupo de espera vigilante é inferior ao número de DLV no grupo de tratamento antimicrobiano por 7 dias por uma margem de 20%, com a diferença apresentada como intervalo de confiança unicaudal de 95%.

O efeito da estratégia de espera vigilante em comparação com a estratégia de tratamento antimicrobiano sobre o desfecho primário será apresentado como razão de médias, calculada como:

Razão de médias = DLV médio na espera vigilante / DLV médio no tratamento antimicrobiano

A não inferioridade será estabelecida se o limite inferior do intervalo de confiança unicaudal de 95% para a razão de médias for maior que 0,80 (redução relativa de 20% nos DLV em 28 dias). Além da razão de médias e de seu intervalo de confiança de 90%, a diferença absoluta nos DLV em 28 dias entre os grupos (diferença de médias, com intervalo de confiança de 90%) será apresentada de forma descritiva, junto com os valores de mediana (percentis 25 – 75) por grupo. Independentemente da não inferioridade, será realizada uma análise secundária de superioridade do desfecho primário, pré-especificada, com significância estatística definida em p < 0,05 bicaudal.

Como os DLV são uma variável altamente assimétrica com um pico em zero, impulsionado principalmente pela alta mortalidade esperada em 28 dias [24], a razão de médias será estimada usando um Modelo Aditivo Generalizado para Localização, Escala e Forma (GAMLSS) com distribuição beta inflacionada de zeros (BEINF0) [25]. O modelo incluirá um efeito fixo para o grupo de tratamento e a idade, e o escore SOFA na randomização será incluído como covariável de efeito fixo, com intercepto aleatório para o centro em ambas as partes do modelo misto. O intervalo de confiança para a razão de médias e o valor de p unicaudal correspondente serão obtidos por reamostragem *bootstrap* com 1.000 réplicas. Todas as análises serão conduzidas no R (versão 4.4 ou posterior).

### Análise dos desfechos secundários

A sobrevida livre de pneumonia associada à ventilação mecânica será analisada por curvas de Kaplan-Meier e pelo teste de log-rank. O efeito do tratamento será estimado por um modelo de riscos proporcionais de Cox ajustado para a idade, com um termo de fragilidade compartilhado para o centro, expresso como razão de risco (HR) com intervalo de confiança de 95% (IC95%). A suposição de riscos proporcionais será avaliada pelo teste de Grambsch e Therneau [26] baseado nos resíduos de Schoenfeld, juntamente com a inspeção visual das curvas de Kaplan-Meier. Como análise de sensibilidade pré-especificada, dado que a alta hospitalar pode representar censura informativa em vez de puramente administrativa, será ajustado um modelo de risco de subdistribuição de Fine-Gray tratando a alta hospitalar como risco competitivo, para verificar a robustez da estimativa do modelo de Cox primário.

A mortalidade por todas as causas em 28 dias será analisada usando a mesma abordagem de riscos proporcionais de Cox descrita para a sobrevida livre de PAV. Os dias livres de UTI em 28 dias e os dias livres de antibióticos em 28 dias compartilham a mesma estrutura distribucional do desfecho primário e serão analisados usando a mesma abordagem de modelagem.

A variação do escore SOFA será analisada usando um modelo misto para medidas repetidas, com os escores SOFA nos dias D2, D3 e D7 como desfecho repetido, paciente e centro como interceptos aleatórios, grupo de tratamento e tempo (modelado como fator categórico, dado o espaçamento desigual entre D3 e D7) como efeitos fixos, com um termo de interação tratamento-por-tempo, e ajustado para o escore SOFA basal (D1). Será usada uma matriz de covariância não estruturada para considerar a correlação intrapaciente nos tempos de avaliação espaçados de forma desigual. O efeito do tratamento será apresentado como a diferença estimada entre os grupos no escore SOFA no dia 7 (diferença das médias de mínimos quadrados, IC95%), juntamente com o teste global de interação tratamento-por-tempo. O tratamento das avaliações de SOFA faltantes por óbito, alta hospitalar ou outras causas está detalhado anteriormente. Dados os possíveis problemas com as medidas do escore SOFA, apresentaremos duas análises de sensibilidade *post hoc*: uma medida modificada do SOFA (retirando o componente do sistema nervoso central do cálculo); e uma avaliação apenas do SOFA cardiovascular, pois ele pode prenunciar o risco de progressão para choque séptico.

A incidência de pneumonia associada à ventilação mecânica será estimada usando a função de incidência cumulativa (CIF), com o óbito tratado como risco competitivo e a alta hospitalar sem PAV censurada administrativamente. A incidência cumulativa (%) será relatada por grupo em 14 e 28 dias, com comparação entre os grupos pelo teste de Gray. O efeito do tratamento será estimado por um modelo de risco de subdistribuição de Fine-Gray ajustado para a idade, com erros-padrão robustos por conglomerado (centro), expresso como razão de risco de subdistribuição (SHR) com IC95%.

Para os desfechos que tenham a PAV como desfecho secundário, as análises de sensibilidade repetirão o modelo correspondente usando definições alternativas de caso de PAV com sensibilidade e especificidade variadas, incluindo casos possíveis de PAV e casos de PAV relatados pelo centro (Adjudicação de infecção e eficácia da antibioticoterapia no Material Suplementar). Além disso, relataremos tanto os casos confirmados microbiologicamente quanto os não confirmados microbiologicamente.

Analisaremos a incidência cumulativa de isolamento microbiológico de bactérias multirresistentes (MDR) em 28 dias usando a mesma estrutura de risco competitivo descrita acima, com o óbito tratado como risco competitivo e a alta hospitalar sem isolado MDR positivo censurada administrativamente. Não planejamos analisar eventos recorrentes, mas, se forem comuns (incidência > 10%), apresentaremos os resultados como razões de taxas usando um modelo de regressão de Poisson ou binomial negativa.

Todas as análises secundárias seguirão a estrutura usual de superioridade, com significância estatística definida em p < 0,05 bicaudal, sem ajustes para comparações múltiplas. Todas as especificações e modificações entre o protocolo do ensaio publicado e este SAP final estão detalhadas no suplemento.

### Desfechos de segurança

As infecções hospitalares com cultura positiva em 28 dias serão analisadas usando a mesma estrutura de risco competitivo descrita acima, com o óbito tratado como risco competitivo e a alta hospitalar sem infecção com cultura positiva censurada administrativamente.

Os eventos adversos graves em 28 dias serão relatados de forma descritiva como contagens e proporções por grupo de tratamento, tanto no geral quanto por categoria de evento.

### Análises de subgrupos

As seguintes análises de subgrupos pré-planejadas serão realizadas para o desfecho primário: idade ≤ 60 *versus* > 60 anos; diagnóstico de trauma na admissão; lesão cerebral aguda; duração da ventilação mecânica invasiva ≤ 5 *versus* > 5 dias na randomização; tratamento antimicrobiano empírico adequado *versus* inadequado para os patógenos isolados; e presença de qualquer alteração radiológica *versus* sua ausência na randomização. Planejávamos relatar uma análise de subgrupo para a presença *versus* ausência de doença por coronavírus 2019 (COVID-19) ou outro diagnóstico de pneumonia viral, mas sua baixa frequência desde a implantação do ensaio provavelmente impedirá sua apresentação. Avaliaremos cada subgrupo incluindo um termo de interação tratamento-por-subgrupo no modelo do desfecho primário. Os resultados serão apresentados como um gráfico em floresta (*forest plot*) das estimativas do efeito do tratamento dentro de cada nível de subgrupo, junto com o valor de p da interação. Nenhum ajuste para comparações múltiplas será aplicado entre os subgrupos.

### Análises acessórias

O ensaio tem duas análises secundárias pré-planejadas: restringir a análise a pacientes com TAV confirmada microbiologicamente e modelar o grupo de randomização como variável instrumental. Também planejamos duas análises secundárias *post hoc*: análises bayesiana e do efeito médio condicional do tratamento. Relataremos essas análises separadamente por ocasião da publicação da análise principal. Originalmente planejamos uma análise de custo-efetividade após a conclusão do ensaio. Mediante a demonstração, nesta análise primária, de não inferioridade do grupo de espera vigilante ou de eficácia do grupo de tratamento antibiótico, realizaremos a análise de custo-efetividade, que será relatada separadamente.

## CONCLUSÃO

Em conformidade com as melhores práticas, relatamos nosso plano de análise estatística e nosso plano de gerenciamento de dados antes de fechar o banco de dados do ensaio VATICAN. O recrutamento está concluído, com pacientes ainda em período de seguimento. O banco de dados do ensaio ainda não foi fechado. Este SAP é, portanto, finalizado antes de qualquer análise de dados pela equipe do estudo, e o momento de sua divulgação é declarado aqui por transparência. Essa prática evitará viés de análise e melhorará a utilidade dos resultados relatados do estudo.

## DECLARAÇÃO DE FINANCIAMENTO

O Ministério da Saúde brasileiro financia este estudo por meio do Programa de Apoio ao Desenvolvimento Institucional do Sistema Único de Saúde (PROADI-SUS), número de protocolo 25000.174336/2023-33, com patrocínio do Hospital Sírio-Libanês. L. C. P. Azevedo é financiado por uma Bolsa de Produtividade em Pesquisa do Conselho Nacional de Desenvolvimento Científico e Tecnológico (CNPq). B. A. M. P. Besen e L. U. Taniguchi são financiados por bolsas de desenvolvimento de carreira do Conselho Nacional de Desenvolvimento Científico e Tecnológico (CNPq), números 305682/2025-3 e 317314/2025-4, respectivamente.

## CONTRIBUIÇÕES DOS AUTORES

B. M. Tomazini e B. A. M. P. Besen redigiram o primeiro rascunho deste artigo de protocolo. Todos os autores aprovaram a versão final do manuscrito.

## DISPONIBILIDADE DE DADOS E MATERIAIS

Não se aplica, pois este manuscrito não relata dados originais.

## USO DE INTELIGÊNCIA ARTIFICIAL

Os autores declaram que nenhuma ferramenta de Inteligência Artificial foi utilizada na preparação deste manuscrito.

### Nota da editora

Conflitos de interesse: B. A. M. P. Besen, V. C. Veiga, L. U. Taniguchi, R. M. L. Roepke e A. B. Cavalcanti são/foram membros do conselho editorial da revista nos últimos dois anos e não estiveram envolvidos em nenhuma decisão editorial relacionada a este manuscrito. Os autores declaram não ter outros conflitos de interesse relacionados ao conteúdo deste manuscrito.

Submetido em 9 de setembro de 2026. Aceito em 2 de novembro de 2026. Autor correspondente: Bruno Martins Tomazini, Instituto de Ensino e Pesquisa, Hospital Sírio-Libanês, Rua Doma Adma Jafet, 91, CEP 01308-050, São Paulo (SP), Brasil. E-mail: bmtomazini@gmail.com. Editor responsável: Pedro Henrique Rigotti Soares.

## Referências (mantidas no idioma original)

1. IMPACTO-MR, VATICAN Trial Investigators and BRICNet; Tomazini BM, Besen BA, Dietrich C, Gandara AP, Silva DP, Pinheiro CC, et al. VATICAN (Ventilator-Associated Tracheobronchitis Initiative to Conduct Antibiotic Evaluation): protocol for a multicenter randomized open-label trial of watchful waiting versus antimicrobial therapy for ventilator-associated tracheobronchitis. Crit Care Sci. 2024;36:e20240029en.
2. Agrafiotis M, Siempos II, Falagas ME. Frequency, prevention, outcome and treatment of ventilator-associated tracheobronchitis: systematic review and meta-analysis. Respir Med. 2010;104(3):325-36.
3. Martin-Loeches I, Povoa P, Rodríguez A, Curcio D, Suarez D, Mira JP, et al.; TAVeM study. Incidence and prognosis of ventilator-associated tracheobronchitis (TAVeM): a multicentre, prospective, observational study. Lancet Respir Med. 2015;3(11):859-68.
4. Nseir S, Martin-Loeches I, Makris D, Jaillette E, Karvouniaris M, Valles J, et al. Impact of appropriate antimicrobial treatment on transition from ventilator-associated tracheobronchitis to ventilator-associated pneumonia. Crit Care. 2014;18(3):R129.
5. Nseir S, Favory R, Jozefowicz E, Decamps F, Dewavrin F, Brunin G, et al.; VAT Study Group. Antimicrobial treatment for ventilator-associated tracheobronchitis: a randomized, controlled, multicenter study. Crit Care. 2008;12(3):R62.
6. Kalil AC, Metersky ML, Klompas M, Muscedere J, Sweeney DA, Palmer LB, et al. Management of adults with hospital-acquired and ventilator-associated pneumonia: 2016 Clinical Practice Guidelines by the Infectious Diseases Society of America and the American Thoracic Society. Clin Infect Dis. 2016;63(5):e61-111.
7. Rodríguez A, Póvoa P, Nseir S, Salluh J, Curcio D, Martín-Loeches I; TAVeM group investigators. Incidence and diagnosis of ventilator-associated tracheobronchitis in the intensive care unit: an international online survey. Crit Care. 2014;18(1):R32.
8. Palmer LB. Ventilator-associated tracheobronchitis and pneumonia. Lancet Respir Med. 2015;3(11):826-7.
9. Koulenti D, Arvaniti K, Judd M, Lalos N, Tjoeng I, Xu E, et al. Ventilator-associated tracheobronchitis: to treat or not to treat? Antibiotics (Basel). 2020;9(2):51.
10. Salluh JI, Souza-Dantas VC, Martin-Loeches I, Lisboa TC, Rabello LS, Nseir S, et al. Ventilator-associated tracheobronchitis: an update. Rev Bras Ter Intensiva. 2019;31(4):541-7.
11. Martin-Loeches I, Coakley JD, Nseir S. Should we treat ventilator-associated tracheobronchitis with antibiotics? Semin Respir Crit Care Med. 2017;38(3):264-70.
12. Tomazini B, Nassar A, Lisboa T, Azevedo L, Veiga V, Catarino D, et al. IMPACTO-MR: um estudo brasileiro de plataforma nacional para avaliar infecções e multirresistência em unidades de terapia intensiva. Rev Bras Ter Intensiva. 2022;34(4):418-25.
13. Melo LS, Estevão TM, Chaves JS, Vieira JM, Siqueira MM, Alcoforado IL, et al. Success factors of a collaborative project to reduce healthcare-associated infections in intensive care units in Northeastern Brazil. Rev Bras Ter Intensiva. 2022;34(3):327-34.
14. R Core Team. R: A Language and Environment for Statistical Computing. Vienna, Austria: R Foundation for Statistical Computing; 2019.
15. Harris PA, Taylor R, Minor BL, Elliott V, Fernandez M, O'Neal L, et al.; REDCap Consortium. The REDCap consortium: building an international community of software platform partners. J Biomed Inform. 2019;95:103208.
16. Harris PA, Taylor R, Thielke R, Payne J, Gonzalez N, Conde JG. Research electronic data capture (REDCap)—a metadata-driven methodology and workflow process for providing translational research informatics support. J Biomed Inform. 2009;42(2):377-81.
17. Béduneau G, Pham T, Schortgen F, Piquilloud L, Zogheib E, Jonas M, et al.; WIND (Weaning according to a New Definition) Study Group and the REVA (Réseau Européen de Recherche en Ventilation Artificielle) Network. Epidemiology of Weaning Outcome according to a New Definition. The WIND Study. Am J Respir Crit Care Med. 2017;195(6):772-83.
18. Fergusson D, Aaron SD, Guyatt G, Hébert P. Post-randomisation exclusions: the intention to treat principle and excluding patients from analysis. BMJ. 2002;325(7365):652-4.
19. Bai AD, Komorowski AS, Lo CK, Tandon P, Li XX, Mokashi V, et al.; McMaster Infectious Diseases Fellow Research Group. Intention-to-treat analysis may be more conservative than per protocol analysis in antibiotic non-inferiority trials: a systematic review. BMC Med Res Methodol. 2021;21(1):75.
20. Lobo SM, Roepke RM, Myatra SN, Rezende E. Using the SOFA 2.0 score: a quick guide for clinicians and researchers. Crit Care Sci. 2025;37:e20250395.
21. Ranzani OT, Singer M, Salluh JI, Shankar-Hari M, Pilcher D, Berger-Estilita J, et al. Development and validation of the Sequential Organ Failure Assessment (SOFA)-2 Score. JAMA. 2025;334(23):2090-103.
22. Piaggio G, Elbourne DR, Pocock SJ, Evans SJ, Altman DG, CONSORT Group; CONSORT Group. Reporting of noninferiority and equivalence randomized trials: extension of the CONSORT 2010 statement. JAMA. 2012;308(24):2594-604.
23. Blenkinsop A, Parmar MK, Choodari-Oskooei B. Assessing the impact of efficacy stopping rules on the error rates under the multi-arm multi-stage framework. Clin Trials. 2019;16(2):132-41.
24. Tomazini BM, Maia IS, Bueno FR, Silva MV, Baldassare FP, Costa EL, et al.; em nome dos investigadores da COALIZÃO COVID-19 BRASIL III. COVID-19-associated ARDS treated with DEXamethasone (CoDEX): study design and rationale for a randomized trial. Rev Bras Ter Intensiva. 2020;32(3):354-62.
25. Rigby RA, Stasinopoulos DM. Generalized additive models for location, scale and shape. Appl Stat. 2005;54(3):507-54.
26. Grambsch PM, Therneau TM. Proportional hazards tests and diagnostics based on weighted residuals. Biometrika. 1994;81(3):515-26.

---

*Tradução não oficial gerada por IA. Consulte o artigo original: https://criticalcarescience.org/article/statistical-analysis-plan-for-the-vatican-trial-antibiotic-therapy-for-ventilator-associated-tracheobronchitis/*
