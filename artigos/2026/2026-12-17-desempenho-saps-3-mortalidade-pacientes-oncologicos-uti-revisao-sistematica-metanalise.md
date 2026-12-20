> ⚠️ **TRADUÇÃO NÃO OFICIAL.** Texto traduzido automaticamente por inteligência artificial (Claude, Anthropic). Não foi revisado nem endossado pela revista *Critical Care Science*, pelos autores do artigo ou pelo autor deste repositório. Podem existir erros de tradução. **Em caso de dúvida, consulte sempre a versão original em inglês.**

# Desempenho do SAPS 3 na predição de mortalidade em pacientes adultos com câncer admitidos à unidade de terapia intensiva: uma revisão sistemática e metanálise

*Título original: Performance of SAPS 3 for predicting mortality in adult cancer patients admitted to the intensive care unit: a systematic review and meta-analysis*

| | |
|---|---|
| **Autores** | Hilario de Sousa Francelino, Monaly da Silva Ribeiro, Eduardo Lucas Vicentini Pereira, Vinicius Venturini, Eduardo José Domingues, Erika Bushatsky Andrade de Alencar |
| **Revista** | Critical Care Science, 2027;39:e20270266-2 |
| **Tipo de artigo** | Artigo original (*Original Article*) |
| **Data de publicação** | 17/12/2026 |
| **DOI** | [10.62675/2965-2774.20270266-2](https://doi.org/10.62675/2965-2774.20270266-2) |
| **Artigo original** | [https://criticalcarescience.org/article/performance-of-saps-3-for-predicting-mortality-in-adult-cancer-patients-admitted-to-the-intensive-care-unit-a-systematic-review-and-meta-analysis/](https://criticalcarescience.org/article/performance-of-saps-3-for-predicting-mortality-in-adult-cancer-patients-admitted-to-the-intensive-care-unit-a-systematic-review-and-meta-analysis/) |
| **Licença do original** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

**Atribuição:** tradução de obra licenciada sob CC BY 4.0. Os direitos do texto original pertencem aos autores e à revista *Critical Care Science*. Foram feitas alterações (tradução para o português). Fonte: PDF do artigo.

---

**Afiliações (como no original):** Hilario de Sousa Francelino (1,2): (1) Department of Medicine, Hospital São Vicente - Iguatu (CE), Brazil; (2) Centro de Ciências da Saúde, Universidade Estadual do Ceará - Fortaleza (CE), Brazil. Monaly da Silva Ribeiro: Department of Medicine, Instituto Superior de Medicina - São Paulo (SP), Brazil. Eduardo Lucas Vicentini Pereira e Eduardo José Domingues: Department of Medicine, Universidade de Santo Amaro - São Paulo (SP), Brazil. Vinicius Venturini: Department of Medicine, Universidade de São Paulo - São Paulo (SP), Brazil. Erika Bushatsky Andrade de Alencar: Division of Oncology, Jewish General Hospital - Montréal, Québec, Canada.

*Nota do tradutor: a atribuição das afiliações numeradas aos autores foi inferida a partir da ordem dos números sobrescritos no PDF (que se perderam na extração do texto).*

## RESUMO

**Objetivo:** Avaliar o desempenho do SAPS 3 na predição de mortalidade em pacientes adultos com câncer admitidos a unidades de terapia intensiva, com foco em discriminação, calibração e acurácia global.

**Métodos:** Esta revisão sistemática e metanálise seguiu o PRISMA 2020 e foi registrada prospectivamente no PROSPERO. Foram pesquisados PubMed®, EMBASE e Cochrane desde o início até 3 de março de 2026. Foram elegíveis estudos observacionais que avaliaram o SAPS 3 em pacientes adultos com câncer em unidade de terapia intensiva. A seleção dos estudos e a extração dos dados foram realizadas de forma independente. O risco de viés foi avaliado com o PROBAST. Os valores da área sob a curva *Receiver Operating Characteristic* foram agrupados por modelo de efeitos aleatórios após transformação logit.

**Resultados:** Dez estudos foram incluídos qualitativamente, e nove contribuíram para a metanálise primária. Os valores relatados da área sob a curva *Receiver Operating Characteristic* variaram de 0,56 a 0,95. Os achados de calibração e as razões de mortalidade padronizadas foram heterogêneos. A área sob a curva *Receiver Operating Characteristic* agrupada foi de 0,82 (IC95% 0,73 - 0,88), com heterogeneidade substancial (I² = 97,4%, τ² = 0,594, Q = 181,45, p < 0,001). As análises de sensibilidade produziram áreas sob a curva *Receiver Operating Characteristic* agrupadas de 0,82 (IC95% 0,75 - 0,88) nos estudos com baixo risco de viés e de 0,89 (IC95% 0,80 - 0,95) para a equação customizada da América do Sul.

**Conclusão:** O SAPS 3 apresentou discriminação de aceitável a boa para mortalidade hospitalar em pacientes adultos oncológicos de unidades de terapia intensiva, mas a calibração foi inconsistente e a heterogeneidade entre os estudos, considerável. A estimativa agrupada reflete principalmente populações oncológicas mistas. O SAPS 3 pode apoiar aplicações em nível de grupo validadas localmente, incluindo *benchmarking* e ajuste de risco, mas não deve ser usado isoladamente para decisões em nível de paciente individual.

**Palavras-chave:** Escore Fisiológico Agudo Simplificado; Neoplasias; Prognóstico; Mortalidade hospitalar; Calibração; Unidades de terapia intensiva

**Registro PROSPERO:** CRD420261332256

## INTRODUÇÃO

Pacientes críticos com câncer representam uma população altamente heterogênea, que inclui indivíduos com tumores sólidos e neoplasias hematológicas, diferentes estágios da doença, diferentes exposições a tratamentos e diversos motivos para a admissão à unidade de terapia intensiva (UTI). Nesse contexto, a avaliação prognóstica precoce é clinicamente relevante para a estratificação de risco, o *benchmarking*, a comunicação e a interpretação dos desfechos. No entanto, não se pode presumir que os modelos prognósticos tenham desempenho uniforme entre populações e cenários, e a validação externa é, portanto, essencial antes de aplicá-los a subgrupos específicos, como pacientes com câncer [1,2].

O *Simplified Acute Physiology Score 3* (SAPS 3) foi desenvolvido para estimar a mortalidade usando variáveis coletadas na admissão à UTI, o que o torna particularmente atraente para a avaliação prognóstica precoce em populações de pacientes críticos [3]. Não obstante, estudos que avaliaram o SAPS 3 em cenários oncológicos relataram resultados heterogêneos, com discriminação variando de moderada a excelente e calibração variando substancialmente entre as coortes. Essa variabilidade sugere que o perfil de casos (*case-mix*), o perfil da neoplasia, as características locais da UTI e a escolha da equação podem influenciar o desempenho do modelo em pacientes adultos com câncer [2-4].

Embora os escores prognósticos sejam frequentemente usados em cuidados intensivos oncológicos, a literatura disponível não estabeleceu claramente se o SAPS 3 tem desempenho consistente entre populações adultas com câncer admitidas à UTI. Uma síntese focada no SAPS 3 é necessária porque a evidência específica de um modelo é mais informativa do que comparações amplas entre vários instrumentos prognósticos quando o objetivo é determinar se um escore é suficientemente robusto para uma população clínica definida.

Portanto, esta revisão sistemática e metanálise teve como objetivo avaliar o desempenho do SAPS 3 na predição de mortalidade em pacientes adultos com câncer admitidos à UTI, com ênfase em discriminação, calibração e acurácia global. Além disso, foram conduzidas análises de sensibilidade segundo o risco de viés e a variante da equação, para explorar a robustez dos achados.

## MÉTODOS

### Delineamento do estudo e registro

Esta revisão sistemática e metanálise de desempenho de modelos prognósticos foi conduzida e relatada de acordo com a declaração *Preferred Reporting Items for Systematic Reviews and Meta-Analyses* (PRISMA 2020) [5]. A revisão seguiu um protocolo pré-especificado registrado no PROSPERO (CRD420261332256).

### Critérios de elegibilidade

Foram elegíveis estudos observacionais que avaliaram o desempenho do SAPS 3 em pacientes adultos com câncer admitidos a uma unidade de terapia intensiva. Os estudos elegíveis podiam incluir coortes compostas exclusivamente por pacientes com câncer ou subgrupos de câncer extraíveis separadamente de coortes mais amplas de UTI. Os estudos foram excluídos quando as medidas de desempenho do SAPS 3 não puderam ser isoladas para o subgrupo com câncer.

Para esta revisão, câncer foi operacionalizado como um tumor sólido maligno ou uma neoplasia hematológica maligna, conforme definido pelo estudo original e classificado por seus pesquisadores como parte da coorte oncológica. Não foram impostas restrições adicionais de elegibilidade quanto ao estágio da doença, doença recém-diagnosticada versus previamente tratada, status de remissão, tratamento anticâncer atual, intenção paliativa ou transplante de células-tronco hematopoéticas. Essas características foram extraídas quando relatadas. Foram considerados elegíveis estudos que avaliaram tumores sólidos, neoplasias hematológicas ou populações oncológicas mistas.

Os estudos elegíveis deveriam relatar pelo menos uma medida de desempenho prognóstico, incluindo discriminação, calibração ou acurácia global. Foram elegíveis estudos que avaliaram a equação original do SAPS 3 ou equações regionais customizadas. Quando mais de uma equação do SAPS 3 foi relatada no mesmo estudo, todas as avaliações do modelo foram extraídas para fins descritivos. Para o agrupamento quantitativo, apenas uma estimativa pré-especificada por estudo foi incluída na metanálise primária, a fim de evitar dupla contagem. Na análise primária, deu-se preferência à equação global, ao passo que as estimativas da equação customizada da América do Sul foram examinadas separadamente na análise de sensibilidade.

Os estudos foram excluídos se não avaliassem o SAPS 3, incluíssem populações pediátricas, não envolvessem pacientes de UTI ou não relatassem informações suficientes sobre o desempenho do modelo. Resumos de congressos, revisões, editoriais e estudos não originais também foram excluídos.

### Fontes de informação e estratégia de busca

Foi desenvolvida uma estratégia de busca abrangente para identificar estudos que avaliaram o SAPS 3 em pacientes adultos com câncer admitidos à UTI. As seguintes bases de dados foram pesquisadas desde o início até 3 de março de 2026: PubMed®/MEDLINE, Embase e Cochrane. A estratégia de busca combinou termos relacionados a SAPS 3, câncer, cuidados intensivos e desempenho prognóstico. Não foram aplicadas restrições de idioma ou de data. As estratégias completas de busca eletrônica para todas as bases de dados são apresentadas na tabela 1S (Material Suplementar).

Além disso, as listas de referências dos estudos incluídos e de revisões relevantes foram examinadas manualmente para identificar outros registros elegíveis.

### Seleção dos estudos

Todos os registros foram importados para o Rayyan para triagem e gerenciamento de duplicatas. A triagem de títulos e resumos foi realizada de forma independente por dois revisores usando o Rayyan [6]. A avaliação do texto completo dos registros potencialmente elegíveis foi então realizada de forma independente pelos mesmos revisores. As discordâncias foram resolvidas por discussão e, quando necessário, por consulta a um terceiro revisor. O processo de seleção dos estudos foi documentado por meio de um diagrama de fluxo do PRISMA 2020.

### Extração de dados

Dois revisores extraíram os dados de forma independente, usando um formulário padronizado de coleta de dados desenvolvido no Google Planilhas. As seguintes informações foram coletadas de cada estudo: primeiro autor, ano de publicação, país, delineamento do estudo, cenário da UTI, tamanho da amostra, população oncológica, desfecho de mortalidade, equação do SAPS 3 avaliada, valores relatados da área sob a curva *Receiver Operating Characteristic* (AUROC) e respectivas medidas de precisão, resultados de calibração, razão de mortalidade padronizada (SMR) e outros indicadores relevantes de desempenho prognóstico. Quando os estudos relataram mais de uma equação do SAPS 3 ou mais de uma estimativa de desempenho, todas as informações relevantes foram registradas de forma descritiva. Características adicionais dos estudos consideradas importantes para a interpretação incluíram a origem da coorte oncológica – isto é, coorte exclusiva de câncer ou subgrupo de câncer extraível separadamente –, período de recrutamento, perfil das neoplasias, estágio da doença e status de tratamento, transplante de células-tronco hematopoéticas, status paliativo, tipo de UTI, admissão clínica versus cirúrgica, admissão eletiva versus de emergência e principal motivo da admissão à UTI, quando relatados.

Para a discriminação, extraímos a área sob a AUROC, juntamente com o respectivo erro padrão (EP) ou intervalo de confiança de 95% (IC95%), quando disponíveis. Para a calibração, extraímos os valores de SMR e seus IC95%, as estatísticas de qualidade de ajuste de Hosmer-Lemeshow e os valores de p, e outras medidas de calibração, como o escore de Brier ou os resultados do *calibration belt*, quando relatados. As discordâncias nos dados extraídos foram resolvidas por discussão.

### Avaliação do risco de viés

O risco de viés e as preocupações quanto à aplicabilidade foram avaliados com a *Prediction Model Risk of Bias Assessment Tool* (PROBAST) [7]. O PROBAST avalia quatro domínios: Participantes, Preditores, Desfecho e Análise. Cada domínio foi classificado como de risco de viés baixo, alto ou incerto, e um julgamento global foi derivado das avaliações por domínio. A avaliação foi realizada de forma independente por dois revisores, com as discordâncias resolvidas por consenso.

### Desfechos

O desfecho primário de interesse foi o desempenho prognóstico do SAPS 3 para a predição de mortalidade em pacientes adultos com câncer admitidos à UTI. O desempenho foi avaliado principalmente em termos de discriminação, calibração e acurácia global. A discriminação foi avaliada principalmente pela AUROC, enquanto a calibração foi avaliada por meio da concordância relatada entre a mortalidade prevista e a observada, incluindo as estatísticas de Hosmer-Lemeshow quando disponíveis. A razão de mortalidade padronizada foi considerada um indicador adicional da acurácia global do modelo.

### Síntese quantitativa e análise estatística

Foi realizada uma síntese quantitativa da discriminação usando a AUROC como a medida de desempenho relatada de forma mais consistente entre os estudos [1]. Como o SAPS 3 foi originalmente desenvolvido para estimar a mortalidade hospitalar, a síntese quantitativa primária foi restrita às estimativas de AUROC que avaliaram a mortalidade hospitalar. Os estudos que relataram apenas mortalidade na UTI ou mortalidade em tempo fixo foram mantidos na síntese qualitativa, mas não foram combinados com as estimativas de mortalidade hospitalar [3]. Quando disponíveis, os valores de AUROC e seus EPs foram extraídos diretamente. Quando os EPs não foram relatados, mas havia intervalos de confiança disponíveis, os EPs foram derivados dos limites do intervalo relatado. Quando os EPs permaneciam indisponíveis e os números de eventos e não eventos foram relatados, a variância da AUROC foi aproximada pelo método de Hanley-McNeil, a partir do qual se derivou o EP correspondente [8]. Estudos sem informações suficientes para estimar a precisão da AUROC não foram incluídos na análise agrupada de discriminação.

Para considerar a natureza limitada dos valores de AUROC e estabilizar as variâncias, as AUROC foram transformadas para a escala logit antes do agrupamento. As estimativas específicas dos estudos foram sintetizadas por metanálise de efeitos aleatórios com ponderação pelo inverso da variância. O efeito agrupado foi então retransformado para a escala original da AUROC para interpretação [1].

A heterogeneidade entre os estudos foi avaliada por meio do Q de Cochran, da estatística I² e de τ². Dada a heterogeneidade clínica e metodológica esperada entre os estudos, considerou-se a abordagem de efeitos aleatórios mais apropriada do que um modelo de efeito fixo. As análises foram conduzidas em R [9] usando o pacote metafor, com readxl e dplyr usados para importação e gerenciamento dos dados.

### Análises de sensibilidade e de subgrupos

As análises de sensibilidade foram pré-especificadas para explorar a robustez da estimativa agrupada da AUROC. Uma análise de sensibilidade foi restrita aos estudos classificados como de baixo risco global de viés segundo o PROBAST. Uma segunda análise de sensibilidade foi restrita aos estudos que usaram a equação do SAPS 3 da América Central e do Sul (CSA). Também foi planejada uma análise de subgrupos segundo a variante da equação do SAPS 3, para examinar se a discriminação diferia conforme o uso da equação global padrão ou de equações regionais customizadas.

## RESULTADOS

### Seleção dos estudos

A busca identificou 896 registros. Após a remoção das duplicatas, 665 registros foram triados por título e resumo, e 20 artigos foram recuperados para avaliação do texto completo. Destes, dez estudos preencheram os critérios de elegibilidade e foram incluídos na revisão sistemática. A figura 1 apresenta o processo de seleção dos estudos.

**Figura 1 - Diagrama de fluxo PRISMA 2020 da seleção dos estudos.**
O diagrama resume a identificação dos registros, a remoção de duplicatas, a triagem, a avaliação do texto completo, as exclusões e a inclusão final de estudos que avaliaram o desempenho do *Simplified Acute Physiology Score 3* em pacientes adultos com câncer admitidos à unidade de terapia intensiva. (A figura está disponível no artigo original.)

*Nota do tradutor: o texto interno do diagrama, extraído do PDF, informa: Identificação – registros identificados em bases de dados (n = 896): PubMed® (n = 243), EMBASE (n = 636), Cochrane (n = 17); registros removidos antes da triagem: duplicatas (n = 231); registros triados (n = 665); registros excluídos (n = 645); relatos buscados para recuperação (n = 20); relatos não recuperados (n = 0); relatos avaliados para elegibilidade (n = 20); relatos excluídos: delineamento de estudo inadequado (n = 6), ausência de medida de desempenho do modelo de predição (n = 4); novos estudos incluídos na revisão (n = 10).*

### Características dos estudos

Os dez estudos incluídos [4,10-18] foram publicados entre 2006 e 2025 e compreenderam 8.488 pacientes adultos críticos com câncer. Os tamanhos amostrais variaram de 91 a 3.008 participantes. Seis estudos tinham delineamento retrospectivo e quatro eram prospectivos. A maioria dos estudos incluiu populações mistas de câncer, enquanto um se concentrou em neoplasias hematológicas, um em tumores sólidos e um em pacientes com acometimento respiratório. Os estudos foram conduzidos predominantemente no Brasil, com coortes adicionais da Índia, China, Colômbia, Turquia e Cuba, além de um estudo multicêntrico EUA/Brasil. A tabela 1 resume as principais características dos estudos incluídos.

Todas as avaliações de modelo incluídas basearam-se em coortes compostas exclusivamente por pacientes com câncer ou em subgrupos de câncer para os quais o desempenho do SAPS 3 pôde ser extraído separadamente; não foram incluídas estimativas agregadas de populações mistas de UTI com e sem câncer. A maioria dos estudos avaliou populações oncológicas heterogêneas. Apenas um estudo foi restrito a neoplasias hematológicas, um a tumores sólidos e um a neoplasias respiratórias, o que impediu uma metanálise comparativa significativa segundo a categoria de neoplasia.

Nove estudos avaliaram a mortalidade hospitalar, enquanto um estudo avaliou a mortalidade em 28 dias na UTI e foi mantido apenas na síntese qualitativa. Os perfis de admissão incluíram populações clínicas, pós-operatórias programadas, cirúrgicas de emergência e clínico-cirúrgicas mistas. No entanto, os estudos não relataram de forma consistente as proporções dessas categorias nem os principais motivos da admissão à UTI. Os estudos também descreveram de forma incompleta o estágio da doença, o tratamento anticâncer atual, o status de remissão, o status paliativo e o transplante de células-tronco hematopoéticas, de modo que esses dados não puderam ser sintetizados de forma confiável.

**Tabela 1 - Características dos estudos incluídos que avaliaram o *Simplified Acute Physiology Score 3* em pacientes adultos críticos com câncer**

| Estudo | País | Delineamento | Tipo de UTI (população) | Período | Amostra (n) | Idade (anos)* | Sexo masculino (%) | População com câncer | Perfil de admissão |
|---|---|---|---|---|---|---|---|---|---|
| Beniwal et al. [4] | Índia | Retrospectivo | Onco-clínica | 2018-2020 | 400 | 52,0 ± 13,9 | 60,0 | Câncer misto | Clínica |
| Xing et al. [10] | China | Retrospectivo | Onco-mista | 2008-2010 | 981 | 64,8 ± 12,1 | 53,9 | Câncer misto | Clínica; cirurgia programada; cirurgia de emergência |
| Martos-Benítez et al. [11] | Cuba | Prospectivo | Mista | 2016-2019 | 414 | 65 (56 - 71) | 70,8 | Câncer misto | Clínica; cirurgia programada; cirurgia de emergência |
| Gil-Tamayo et al. [12] | Colômbia | Retrospectivo | Mista | 2018-2023 | 273 | 59 (44 - 68) | 59,3 | Hematológico | NR |
| Soares et al. [13] | Brasil | Prospectivo | Onco-mista | 2003-2005 | 952 | 58,3 ± 23,1 | 54,7 | Câncer misto | Clínica; cirurgia programada; cirurgia de emergência |
| Soares et al. [14] | Brasil | Prospectivo | Mista | 2007 | 717 | 61,2 ± 15,4 | 49,0 | Câncer misto | Clínica; cirurgia programada; cirurgia de emergência |
| Taniguchi et al. [15] | Brasil | Retrospectivo | Onco-mista | 2012-2016 | 3.008 | 62,6 ± 16,6 | 56,9 | Tumores sólidos | Clínica; cirurgia programada; cirurgia de emergência |
| Kolay et al. [16] | Turquia | Retrospectivo | Mista | 2023 | 91 | 60,3 ± 14,3 | 58,2 | Câncer misto | NR |
| Nistal-Nuño et al. [17] | EUA/Brasil | Retrospectivo | Mista | 2001-2012 | 1.221 | NR | NR | Respiratório | NR |
| Siddiqui et al. [18] | Índia | Prospectivo | Mista | 2014-2015 | 431 | 50,9 ± 15,4 | 59,2 | Câncer misto | Clínica; cirurgia programada; cirurgia de emergência |

UTI - unidade de terapia intensiva; NR - não relatado. Esta tabela resume país, distribuição por sexo, população com câncer, equação do *Simplified Acute Physiology Score 3*, escore do *Simplified Acute Physiology Score 3* e desfecho primário de mortalidade de cada estudo incluído. * Os dados são apresentados como média ± desvio padrão ou mediana (intervalo interquartil), conforme apresentados nos estudos originais. O perfil de admissão lista as categorias de admissão à unidade de terapia intensiva (clínica, cirúrgica programada, cirúrgica de emergência) relatadas por cada estudo.

*Nota do tradutor: a Tabela 1 foi reconstruída a partir da extração do PDF; a associação entre as células foi conferida pela ordem dos estudos e pelas colunas do original. A legenda original menciona colunas (equação do SAPS 3, escore do SAPS 3, desfecho primário) que não constam na tabela impressa; foi mantida como no original.*

### Avaliação do risco de viés

A avaliação do risco de viés mostrou variabilidade entre os estudos incluídos. Segundo o PROBAST, quatro estudos foram julgados como de baixo risco global de viés e seis como de alto risco global de viés, com preocupações decorrentes predominantemente do domínio de análise. O domínio dos participantes também mostrou variabilidade entre os estudos, enquanto os domínios dos preditores e do desfecho foram, em geral, classificados de forma mais favorável.

Os julgamentos de baixo risco foram consistentes nos domínios dos preditores e do desfecho. Especificamente, três estudos foram classificados como de alto risco no domínio dos participantes, enquanto cinco estudos foram classificados como de alto risco no domínio da análise. As principais preocupações analíticas incluíram relato incompleto das métricas de desempenho do modelo, tratamento limitado das medidas de precisão e detalhamento metodológico insuficiente em alguns estudos. A tabela 2 apresenta a avaliação completa pelo PROBAST.

A tabela 3 resume a distribuição dos julgamentos de risco de viés do PROBAST nos domínios de participantes, preditores, desfecho e análise, bem como o julgamento global.

**Tabela 2 - Classificação do risco de viés dos estudos incluídos segundo os domínios do PROBAST**

| Estudo | Participantes | Preditores | Desfecho | Análise | Risco global |
|---|---|---|---|---|---|
| Beniwal et al. [4] | Baixo | Baixo | Baixo | Alto | Alto |
| Xing et al. [10] | Baixo | Baixo | Baixo | Alto | Alto |
| Martos-Benítez et al. [11] | Alto | Baixo | Baixo | Baixo | Alto |
| Gil-Tamayo et al. [12] | Alto | Baixo | Baixo | Alto | Alto |
| Soares et al. [13] | Baixo | Baixo | Baixo | Baixo | Baixo |
| Soares et al. [14] | Baixo | Baixo | Baixo | Baixo | Baixo |
| Taniguchi et al. [15] | Baixo | Baixo | Baixo | Baixo | Baixo |
| Kolay et al. [16] | Alto | Baixo | Baixo | Alto | Alto |
| Nistal-Nuño et al. [17] | Baixo | Baixo | Baixo | Alto | Alto |
| Siddiqui et al. [18] | Baixo | Baixo | Baixo | Baixo | Baixo |

**Tabela 3 - Frequência das classificações de risco de viés por domínio e julgamento global segundo o PROBAST**

| Domínio | Baixo | Alto | % Alto |
|---|---|---|---|
| Participantes | 7 | 3 | 30 |
| Preditores | 10 | 0 | 0 |
| Desfecho | 10 | 0 | 0 |
| Análise | 5 | 5 | 50 |
| Global | 4 | 6 | 60 |

### Medidas de desempenho relatadas

Os valores relatados de AUROC variaram de 0,56 a 0,95, indicando desempenho discriminativo variável entre os estudos. Os achados de calibração foram mais inconsistentes, com heterogeneidade nos resultados de Hosmer-Lemeshow, nas razões observado/esperado e nas SMR. A tabela 4 e as tabelas 2S - 3S (Material Suplementar) apresentam as métricas detalhadas de desempenho por estudo.

**Tabela 4 - Métricas relatadas de discriminação, calibração e acurácia global do *Simplified Acute Physiology Score 3* para a predição de mortalidade em pacientes adultos críticos com câncer**

| Estudo | Desfecho primário | Mortalidade observada n (%) | SMR (IC95%) | AUROC (IC95%) | Calibração (valor de p) |
|---|---|---|---|---|---|
| Beniwal et al. [4] | Mortalidade hospitalar | 231/400 (57,8) | 2,083 (1,917 - 2,26) | 0,762 (0,715 - 0,808) | p = 0,214 |
| Xing et al. [10] | Mortalidade hospitalar | 44/981 (4,5) | 1,50 (1,09 - 2,01) | 0,948 (0,914 - 0,982) | p = 0,759 |
| Martos-Benítez et al. [11] | Mortalidade hospitalar | 135 (32,6) | 0,85 - 1,08 | 0,91 - 0,95 | p = 0,003/0,082 |
| Gil-Tamayo et al. [12] | Mortalidade hospitalar | 119/273 (43,6) | 0,67 (0,56 - 0,80) | 0,56 - 0,63 | p = 0,0635 |
| Soares et al. [13] | Mortalidade hospitalar | 319/952 (33,5) | 0,95 - 1,19 | 0,87 - 0,90 | p = 0,092/0,331 |
| Soares et al. [14] | Mortalidade hospitalar | 218/717 (30,4) | 1,02 - 1,29 | 0,84 - 0,87 | p = 0,045/0,126 |
| Taniguchi et al. [15] | Mortalidade hospitalar | 424/3008 (14,1) | 1,09 (1,01 - 1,17) | 0,85 (0,83 - 0,86) | Sem desvio significativo |
| Kolay et al. [16] | Mortalidade em 28 dias (UTI) | 54/91 (59,3) | 0,868 (0,75 - 0,99) | 0,857 (0,781 - 0,933) | p = 0,694 |
| Nistal-Nuño et al. [17] | Mortalidade hospitalar | 262/1221 (21,5) | NR | 0,699 (0,615 - 0,784) | NR |
| Siddiqui et al. [18] | Mortalidade hospitalar | 177/431 (41,1) | 1,121 (0,96 - 1,30) | 0,70 (0,655 - 0,754) | p = 0,319 |

SMR - razão de mortalidade padronizada; IC95% - intervalo de confiança de 95%; AUROC - área sob a curva *Receiver Operating Characteristic*; UTI - unidade de terapia intensiva; NR - não relatado. A calibração foi relatada como valores de p da qualidade de ajuste de Hosmer-Lemeshow ou conforme descrito nos estudos originais. Não incluímos Kolay et al. [16] na análise agrupada da AUROC porque esse estudo avaliou a mortalidade em 28 dias na unidade de terapia intensiva, e não a mortalidade hospitalar.

*Nota do tradutor: as Tabelas 2 e 4 foram reconstruídas a partir da extração do PDF (texto desordenado em colunas); as linhas foram associadas aos estudos pela ordem de apresentação e conferidas com o texto.*

### Síntese quantitativa

#### Análise primária

Sintetizamos quantitativamente os valores de AUROC dos estudos com dados de precisão suficientes. Nove estudos foram elegíveis para a metanálise primária da discriminação. A AUROC agrupada do SAPS 3 foi de 0,82 (IC95% 0,73 - 0,88). A heterogeneidade entre os estudos foi substancial (I² = 97,4%, τ² = 0,594, Q = 181,45, p < 0,001) (Figura 2).

**Figura 2 - Área sob a curva *Receiver Operating Characteristic* agrupada para a predição de mortalidade pelo *Simplified Acute Physiology Score 3* em pacientes adultos oncológicos de unidade de terapia intensiva.**
*Forest plot* mostrando as estimativas da área sob a curva *Receiver Operating Characteristic* por estudo, com intervalos de confiança de 95%, e a estimativa agrupada de efeitos aleatórios para a discriminação do *Simplified Acute Physiology Score 3*. AUROC - área sob a curva *Receiver Operating Characteristic*; IC95% - intervalo de confiança de 95%. (A figura está disponível no artigo original.)

#### Análise de sensibilidade

Na análise de sensibilidade restrita aos estudos com baixo risco global de viés, a AUROC agrupada foi de 0,82 (IC95% 0,75 - 0,88), com heterogeneidade persistente (I² = 95,6%, τ² = 0,205, Q = 51,22; p < 0,001). Na análise de sensibilidade que incluiu apenas estudos que avaliaram a equação customizada da América do Sul, a AUROC agrupada foi de 0,89 (IC95% 0,80 - 0,95), com heterogeneidade substancial (I² = 95,0%, τ² = 0,396, Q = 19,54; p < 0,001). As figuras 3 e 4 apresentam essas análises.

**Figura 3 - Análise de sensibilidade restrita aos estudos com baixo risco de viés.**
*Forest plot* mostrando as estimativas da área sob a curva *Receiver Operating Characteristic* com intervalos de confiança de 95% para os estudos classificados como de baixo risco global de viés segundo o PROBAST, juntamente com a estimativa agrupada de efeitos aleatórios. AUROC - área sob a curva *Receiver Operating Characteristic*; IC95% - intervalo de confiança de 95%; PROBAST - *Prediction model Risk Of Bias ASsessment Tool*. I² representa a proporção da heterogeneidade entre os estudos, τ² a variância entre os estudos, Q a estatística de heterogeneidade de Cochran e p o valor de p associado. (A figura está disponível no artigo original.)

**Figura 4 - Análise de sensibilidade restrita aos estudos que avaliaram a equação customizada da América do Sul.**
Análise de sensibilidade restrita à equação customizada da América do Sul do *Simplified Acute Physiology Score 3*. *Forest plot* mostrando as estimativas da área sob a curva *Receiver Operating Characteristic* com intervalos de confiança de 95% para os estudos que avaliaram a equação customizada da América do Sul, juntamente com a estimativa agrupada de efeitos aleatórios. AUROC - área sob a curva *Receiver Operating Characteristic*; IC95% - intervalo de confiança de 95%. (A figura está disponível no artigo original.)

### Integração do risco de viés e do desempenho

Os julgamentos de sinalização por domínio e os julgamentos finais do PROBAST para cada estudo são detalhados nas tabelas 4S - 8S (Material Suplementar). A tabela 9S (Material Suplementar) resume o alinhamento, por estudo, entre o julgamento global do PROBAST e as métricas de desempenho relatadas.

## DISCUSSÃO

Nesta revisão sistemática e metanálise, o SAPS 3 mostrou discriminação de aceitável a boa para a mortalidade hospitalar em pacientes adultos com câncer admitidos à UTI, acompanhada de heterogeneidade substancial entre os estudos. Os achados de calibração e as estimativas de SMR foram mais variáveis, indicando que, embora o SAPS 3 possa ordenar razoavelmente bem os pacientes segundo o risco, sua concordância entre a mortalidade prevista e a observada não é uniforme entre os cenários de UTI oncológica.

Essa distinção é importante. No nível dos estudos, as estimativas de discriminação variaram amplamente, tendo Xing et al. relatado um dos maiores valores de AUROC, o que reforça a extensão da heterogeneidade entre os estudos [10]. Discriminação e calibração refletem dimensões diferentes do desempenho prognóstico: um modelo pode separar adequadamente sobreviventes de não sobreviventes e, ainda assim, subestimar ou superestimar o risco absoluto de mortalidade [19]. Por essa razão, os estudos de validação externa não devem se basear apenas na AUROC, particularmente quando o modelo é aplicado a populações clinicamente distintas, como pacientes críticos com câncer [1,2]. Na presente revisão, a discriminação foi a medida relatada de forma mais consistente e, portanto, permitiu o agrupamento quantitativo. Em contraste, a calibração foi relatada de forma menos uniforme e foi mais difícil de sintetizar de maneira padronizada. Esse padrão reforça a necessidade de interpretar a AUROC em conjunto com a calibração sempre que possível. Esse ponto é ilustrado por Martos-Benítez et al., que relataram discriminação muito boa juntamente com achados de calibração menos uniformemente tranquilizadores, destacando que valores elevados de AUROC não implicam necessariamente concordância consistente entre a mortalidade prevista e a observada [11].

A heterogeneidade substancial observada nesta revisão é clinicamente plausível e provavelmente reflete diferenças importantes no perfil de casos (*case-mix*), e não um padrão único e uniforme de desempenho do SAPS 3. A maioria dos estudos incluiu populações oncológicas mistas, ao passo que apenas um estudo foi restrito a neoplasias hematológicas [12], um a tumores sólidos [15] e um a neoplasias respiratórias [17]. Essas populações podem diferir quanto ao prognóstico basal, à imunossupressão, às complicações relacionadas ao tratamento, aos padrões de disfunção orgânica e à mortalidade de curto prazo. Consequentemente, interprete-se a AUROC agrupada como uma estimativa média entre coortes oncológicas heterogêneas, e não como uma estimativa específica de subgrupo aplicável a toda neoplasia. O pequeno número de estudos em cada categoria de neoplasia impediu uma metanálise de subgrupos ou uma metarregressão significativa.

O perfil de casos nas admissões pode ter contribuído ainda mais para a variabilidade observada. As coortes incluídas diferiram nas proporções de admissões clínicas, pós-operatórias programadas e cirúrgicas de emergência e nas condições agudas que motivaram a admissão à UTI. Esses perfis de admissão estão associados a diferentes riscos basais de mortalidade e podem influenciar tanto a discriminação quanto, particularmente, a calibração. Como as categorias de admissão e os motivos da admissão à UTI foram relatados de forma inconsistente, não foi possível quantificar sua contribuição para a heterogeneidade. Estudos futuros de validação devem relatar o desempenho do SAPS 3 separadamente para pacientes clínicos, cirúrgicos programados e cirúrgicos de emergência sempre que o tamanho da amostra permitir [2,13,14].

A definição do desfecho é outra consideração metodológica importante. O SAPS 3 foi desenvolvido para predizer a mortalidade hospitalar, de modo que esta síntese quantitativa foi restrita a estudos que avaliaram esse desfecho. O único estudo que relatou mortalidade em 28 dias na UTI foi resumido qualitativamente, mas não foi agrupado com os estudos de mortalidade hospitalar. A mortalidade na UTI, a mortalidade hospitalar e a mortalidade em tempo fixo refletem diferentes períodos de seguimento e também podem ser influenciadas de maneiras distintas pelas práticas de alta e de transferência; esses desfechos, portanto, não devem ser tratados como intercambiáveis na validação de modelos prognósticos [1,3].

Os estudos também cobriram um período prolongado, com publicações entre 2006 e 2025 e períodos de recrutamento subjacentes que se estenderam de 2001 a 2023. Nesse intervalo, os avanços no tratamento anticâncer, nos cuidados de suporte, nas estratégias de suporte orgânico, no manejo da sepse e nas práticas de encaminhamento à UTI podem ter alterado tanto o prognóstico quanto o perfil clínico dos pacientes com câncer admitidos aos cuidados intensivos. Tais mudanças temporais podem afetar a calibração do modelo mesmo quando a discriminação parece amplamente semelhante. A aparente semelhança das estimativas de AUROC em diferentes períodos não deve, portanto, ser interpretada como evidência de estabilidade temporal, porque mudanças na seleção dos pacientes e na gravidade na admissão à UTI podem ocultar, compensar ou de outra forma modificar as mudanças temporais no desempenho do modelo. Não realizamos análises formais por período calendário porque o pequeno número de estudos, os intervalos de recrutamento sobrepostos e as diferenças substanciais no perfil de casos tornariam tais estimativas pouco confiáveis [20].

As características institucionais e do sistema de saúde condicionam adicionalmente a validade externa. A disponibilidade de leitos de UTI, as vias de encaminhamento, os limiares de admissão, o acesso a cuidados oncológicos especializados e as práticas locais quanto às limitações de tratamento podem influenciar quais pacientes com câncer são admitidos e sua mortalidade observada. Consequentemente, as estimativas agrupadas de desempenho não devem ser transferidas de forma acrítica entre países ou instituições. A validação local e, quando necessário, a recalibração periódica continuam importantes antes de usar o SAPS 3 para comparações institucionais ou avaliação de desfechos ajustados por risco [21].

Quando as estimativas de desempenho foram consideradas em conjunto com os julgamentos do PROBAST, os estudos com alto risco global de viés tenderam a mostrar estimativas de discriminação mais extremas ou perfis de calibração menos consistentes [4,10-12,16,17]. Em contraste, os estudos com baixo risco global de viés mostraram padrões de desempenho mais estáveis e clinicamente plausíveis [13-15,18]. Essa interpretação integrada reforça a importância de avaliar o desempenho do SAPS 3 à luz da qualidade metodológica, em vez de depender apenas de métricas de discriminação. Os julgamentos completos por domínio e globais do PROBAST são fornecidos nas tabelas 4S - 8S (Material Suplementar). A tabela 9S (Material Suplementar) fornece uma integração, por estudo, entre risco de viés e desempenho do SAPS 3.

As análises de sensibilidade também são informativas. A análise de baixo risco de viés produziu uma estimativa agrupada semelhante à da análise primária, o que apoia a robustez do achado geral de discriminação. Em contraste, a análise restrita à CSA mostrou uma AUROC agrupada numericamente maior. Isso pode sugerir melhor ajuste contextual quando se usa uma equação adaptada regionalmente. No entanto, esse resultado deve ser interpretado com cautela, pois se baseou em um pequeno subconjunto de estudos e permaneceu heterogeneidade substancial. Em outras palavras, o achado é compatível com maior transportabilidade local, mas por si só não estabelece a superioridade de uma equação em todas as populações oncológicas de UTI [2,3].

A semelhança da análise de baixo risco de viés com a análise primária e a estimativa numericamente maior observada na análise restrita à CSA devem ser interpretadas à luz do pequeno número de estudos em cada subconjunto.

Do ponto de vista prático, o SAPS 3 pode ser mais útil em UTIs oncológicas de adultos para aplicações em nível de grupo, incluindo ajuste de *case-mix*, *benchmarking* institucional, avaliação da qualidade, comparação entre mortalidade observada e esperada, avaliação do desempenho da UTI e ajuste por covariáveis em pesquisas observacionais. Mesmo para essas finalidades, são necessárias validação local e avaliação periódica da calibração [2,19]. Como as estimativas de risco absoluto não foram consistentemente calibradas e o SAPS 3 não incorpora vários fatores prognósticos específicos do câncer, ele não deve ser usado isoladamente para orientar a admissão à UTI, a limitação de tratamento, decisões sobre metas de cuidado ou outras decisões em nível de paciente individual. Estudos futuros devem relatar a calibração de forma mais abrangente, identificar a equação aplicada e fornecer resultados específicos por subgrupo para tumores sólidos, neoplasias hematológicas, admissões clínicas e admissões cirúrgicas sempre que viável.

### Limitações

Esta revisão tem várias limitações. Primeiro, o número de estudos elegíveis para a síntese quantitativa foi relativamente pequeno, e as análises secundárias se basearam em subconjuntos limitados, reduzindo a precisão e a generalização das estimativas agrupadas. Segundo, houve heterogeneidade clínica substancial decorrente de diferenças no tipo de neoplasia, no cenário da UTI, no perfil de admissão, no status de tratamento e na mortalidade basal. Várias dessas características foram relatadas de forma incompleta, impedindo análises de subgrupos por categoria oncológica, estágio da doença, status de tratamento ou admissão clínica versus cirúrgica. Terceiro, os estudos primários abrangeram períodos de recrutamento de 2001 a 2023, durante os quais o tratamento oncológico, os cuidados de suporte, a prática de cuidados intensivos e os limiares de admissão à UTI mudaram, afetando potencialmente a transportabilidade temporal. Quarto, embora a síntese quantitativa tenha sido restrita à mortalidade hospitalar, um estudo incluído na síntese qualitativa avaliou a mortalidade em 28 dias na UTI, ilustrando a ausência de definições uniformes de desfecho na literatura de validação. Quinto, a calibração foi relatada de forma inconsistente, o que impediu a síntese quantitativa padronizada e limitou sua avaliação à comparação narrativa e à avaliação descritiva da SMR e dos resultados de qualidade de ajuste. Sexto, a metanálise concentrou-se principalmente na AUROC por ser a medida relatada de forma mais consistente, ao passo que outras dimensões do desempenho prognóstico estavam menos uniformemente disponíveis. Por fim, não avaliamos formalmente o viés de publicação. Dado o pequeno número de estudos incluídos e as limitações dos métodos convencionais de efeitos de estudos pequenos em metanálises de desempenho de modelos de predição, tais análises teriam interpretabilidade limitada [1].

## CONCLUSÃO

O *Simplified Acute Physiology Score 3* demonstrou discriminação de aceitável a boa para a mortalidade hospitalar em coortes heterogêneas de unidades de terapia intensiva oncológicas de adultos, mas as estimativas de calibração e de razão de mortalidade padronizada foram substancialmente menos consistentes. A discriminação isoladamente, portanto, não deve ser interpretada como evidência de desempenho prognóstico global adequado. Como a estimativa agrupada reflete principalmente populações oncológicas mistas, ela não deve ser extrapolada diretamente para subgrupos individuais de neoplasias. O *Simplified Acute Physiology Score 3* é mais defensável para aplicações em nível de grupo validadas localmente, incluindo *benchmarking*, avaliação da qualidade, avaliação do desempenho da unidade de terapia intensiva e ajuste de risco, e não como instrumento isolado para decisões prognósticas ou terapêuticas individuais.

## DECLARAÇÃO DE ÉTICA

As declarações de Ética em Seres Humanos e de Consentimento para Participar não se aplicam. Esta revisão sistemática e metanálise usou dados de estudos previamente publicados. Não envolveu contato direto com participantes humanos, coleta de novos dados de pacientes nem acesso a informações individuais identificáveis.

## CONTRIBUIÇÕES DOS AUTORES

H. S. Francelino: conceitualização, metodologia, busca na literatura, seleção dos estudos, extração de dados, avaliação do risco de viés, análise formal, visualização, redação - rascunho original; M. S. Ribeiro: extração de dados, metodologia, análise formal, avaliação do risco de viés, redação - rascunho original; E. L. V. Pereira: busca na literatura, seleção dos estudos, redação - rascunho original; V. Venturini: supervisão, apoio metodológico; E. J. Domingues: seleção dos estudos; E. B. A. Alencar: supervisão, apoio metodológico, redação - revisão e edição.

## DISPONIBILIDADE DE DADOS E MATERIAIS

Os dados que sustentam os achados deste estudo estão disponíveis com o autor correspondente mediante solicitação razoável. O material suplementar, incluindo a estratégia completa de busca, é fornecido com o manuscrito.

## USO DE INTELIGÊNCIA ARTIFICIAL

Durante a preparação deste trabalho, os autores usaram o Google NotebookLM e o ChatGPT para auxiliar na organização do manuscrito, no refinamento da linguagem e no planejamento conceitual do resumo gráfico. Nenhuma ferramenta de IA generativa ou assistida por IA foi usada para criar, gerar ou alterar qualquer figura, imagem, arte ou resumo gráfico submetido com o manuscrito. Após usar essas ferramentas, os autores revisaram e editaram todo o conteúdo e assumiram total responsabilidade pela publicação final.

## CONFLITOS DE INTERESSE

Nenhum.

## INFORMAÇÕES ADICIONAIS

Nota do editor (*Publisher's note*). Submetido em 24 de junho de 2026. Aceito em 14 de agosto de 2026. Editor responsável: Antonio Paulo Nassar Jr.

Autor correspondente: Hilario de Sousa Francelino, Centro de Ciências da Saúde, Universidade Estadual do Ceará, Avenida Dr. Silas Munguba, 1.700 - Itaperi, CEP 60714-903 - Fortaleza (CE), Brasil. E-mail: hilario.francelino@gmail.com

## Referências (mantidas no idioma original)

1. Debray TP, Damen JA, Snell KI, Ensor J, Hooft L, Reitsma JB, et al. A guide to systematic review and meta-analysis of prediction model performance. BMJ. 2017;356:i6460.
2. Nassar AP, Malbouisson LM, Moreno R. Evaluation of Simplified Acute Physiology Score 3 performance: a systematic review of external validation studies. Crit Care. 2014;18(3):R117.
3. Moreno RP, Metnitz PG, Almeida E, Jordan B, Bauer P, Campos RA, et al.; SAPS 3 Investigators. SAPS 3—From evaluation of the patient to evaluation of the intensive care unit. Part 2: development of a prognostic model for hospital mortality at ICU admission. Intensive Care Med. 2005;31(10):1345-55.
4. Beniwal A, Juneja D, Singh O, Goel A, Singh A, Beniwal HK. Scoring systems in critically ill: which one to use in cancer patients? World J Crit Care Med. 2022;11(6):364-74.
5. Page MJ, McKenzie JE, Bossuyt PM, Boutron I, Hoffmann TC, Mulrow CD, et al. The PRISMA 2020 statement: an updated guideline for reporting systematic reviews. BMJ. 2021;372:n71.
6. Ouzzani M, Hammady H, Fedorowicz Z, Elmagarmid A. Rayyan-a web and mobile app for systematic reviews. Syst Rev. 2016;5(1):210.
7. Wolff RF, Moons KG, Riley RD, Whiting PF, Westwood M, Collins GS, et al.; PROBAST Group. PROBAST: a tool to assess the risk of bias and applicability of prediction model studies. Ann Intern Med. 2019;170(1):51-8.
8. Hanley JA, McNeil BJ. The meaning and use of the area under a receiver operating characteristic (ROC) curve. Radiology. 1982;143(1):29-36.
9. R Core Team. R: A Language and Environment for Statistical Computing. Vienna, Austria: R Foundation for Statistical Computing. Available from: https://www.R-project.org
10. Xing X, Gao Y, Wang H, Huang C, Qu S, Zhang H, et al. Performance of three prognostic models in patients with cancer in need of intensive care in a medical center in China. PLoS One. 2015;10(6):e0131329.
11. Martos-Benítez FD, Larrondo-Muguercia H, León-Pérez D, Rivero-López JC, Orama-Requejo V, Martínez-Alfonso JL. Performance of three prognostic models in critically ill patients with cancer: a prospective study. Int J Clin Oncol. 2020;25(7):1242-9.
12. Gil-Tamayo S, Díaz-Brochero C, Solano J, Contreras Ó, Arenas L, García S, et al. Validation of SAPS 3 for predicting in-hospital mortality in patients with haematological malignancy requiring ICU management. Leuk Lymphoma. 2025;66(3):451-7.
13. Soares M, Salluh JI. Validation of the SAPS 3 admission prognostic model in patients with cancer in need of intensive care. Intensive Care Med. 2006;32(11):1839-44.
14. Soares M, Silva UV, Teles JM, Silva E, Caruso P, Lobo SM, et al. Validation of four prognostic scores in patients with cancer admitted to Brazilian intensive care units: results from a prospective multicenter study. Intensive Care Med. 2010;36(7):1188 -95.
15. Taniguchi LU, Siqueira EM. Comparação do desempenho do SAPS 3 em pacientes com e sem tumor sólido admitidos a uma unidade de terapia intensiva no Brasil: um estudo de coorte retrospectiva. Rev Bras Ter Intensiva. 2020;32(4):521-7.
16. Kolay F, Gülen D, Kahvecioğlu A, Turan G. Evaluation of mortality prediction models for oncology patients in intensive care unit. Signa Vitae. 2025;21(3):46-52.
17. Nistal-Nuño B. Outcome prediction for critical care patients with respiratory neoplasms using a multilayer perceptron neural network. Einstein (Sao Paulo). 2023;21:eAO0071.
18. Siddiqui SS, Narkhede AM, Kulkarni AP, Prabu NR, Chaudhari HK, Sarode SV, et al. Evaluation and validation of four scoring systems: the APACHE IV, SAPS III, MPM0 II, and ICMM IN CRITICALLY ILL CANCER PATIENTS. Indian J Crit Care Med. 2020;24(4):263-9.
19. Van Calster B, McLernon DJ, van Smeden M, Wynants L, Steyerberg EW; Topic Group ‘Evaluating diagnostic tests and prediction models’ of the STRATOS initiative. Calibration: the Achilles heel of predictive analytics. BMC Med. 2019;17(1):230.
20. Azoulay E, Soares M, Darmon M, Benoit D, Pastores S, Afessa B. Intensive care of the cancer patient: recent achievements and remaining challenges. Ann Intensive Care. 2011;1(1):5.
21. Nates JL, Nunnally M, Kleinpell R, Blosser S, Goldner J, Birriel B, et al. ICU admission, discharge, and triage guidelines: a framework to enhance clinical operations, development of institutional policies, and further research. Crit Care Med. 2016;44(8):1553-602.

---

*Tradução não oficial gerada por IA. Consulte o artigo original: https://criticalcarescience.org/article/performance-of-saps-3-for-predicting-mortality-in-adult-cancer-patients-admitted-to-the-intensive-care-unit-a-systematic-review-and-meta-analysis/*
