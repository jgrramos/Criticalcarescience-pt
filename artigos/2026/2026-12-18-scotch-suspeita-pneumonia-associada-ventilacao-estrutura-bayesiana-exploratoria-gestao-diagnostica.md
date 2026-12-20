> ⚠️ **TRADUÇÃO NÃO OFICIAL.** Texto traduzido automaticamente por inteligência artificial (Claude, Anthropic). Não foi revisado nem endossado pela revista *Critical Care Science*, pelos autores do artigo ou pelo autor deste repositório. Podem existir erros de tradução. **Em caso de dúvida, consulte sempre a versão original em inglês.**

# SCOTCH para suspeita de pneumonia associada à ventilação mecânica: uma estrutura bayesiana exploratória de gestão diagnóstica

*Título original: SCOTCH for suspected ventilator-associated pneumonia: an exploratory Bayesian diagnostic-stewardship framework*

| | |
|---|---|
| **Autores** | Marcelo Carminati, Yulsef Moura Ferreira, Felipe Monteiro Ayres de Oliveira, Mauro Shosuka Asato, Géssica Ribeiro da Silva, Rafaela Maranhão Ribeiro |
| **Revista** | Critical Care Science, 2027;39:e20270234 |
| **Tipo de artigo** | Artigo original (*Original Article*) |
| **Data de publicação** | 18/12/2026 |
| **DOI** | [10.62675/2965-2774.20270234](https://doi.org/10.62675/2965-2774.20270234) |
| **Artigo original** | [https://criticalcarescience.org/article/scotch-for-suspected-ventilator-associated-pneumonia-an-exploratory-bayesian-diagnostic-stewardship-framework/](https://criticalcarescience.org/article/scotch-for-suspected-ventilator-associated-pneumonia-an-exploratory-bayesian-diagnostic-stewardship-framework/) |
| **Licença do original** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

**Atribuição:** tradução de obra licenciada sob CC BY 4.0. Os direitos do texto original pertencem aos autores e à revista *Critical Care Science*. Foram feitas alterações (tradução para o português). Fonte: site da revista.

**Afiliações:** Hospital Geral de Roraima, Universidade Federal de Roraima - Boa Vista (RR), Brasil; Hospital Ville Roy - Boa Vista (RR), Brasil.

---

**Mensagem principal:** O SCOTCH é uma estrutura bayesiana exploratória e auditável que tornou explícita a probabilidade de pneumonia associada à ventilação mecânica e, neste estudo retrospectivo, preservou a sensibilidade no nível do *Clinical Pulmonary Infection Score* ao mesmo tempo que reduziu as classificações falso-positivas. É necessária validação prospectiva externa, e recomenda-se recalibração local antes da implementação clínica.

## RESUMO

**Objetivo:** Avaliar o SCOTCH como uma estrutura bayesiana exploratória e transparente de gestão diagnóstica para suspeita de pneumonia associada à ventilação mecânica, usando a microbiologia respaldada por lavado broncoalveolar como referência para comparação com o *Clinical Pulmonary Infection Score* reconstruído.

**Métodos:** Realizamos um estudo diagnóstico retrospectivo de prova de conceito usando o MIMIC-IV 3.1 e o MIMIC-IV-Note; o AmsterdamUMCdb foi usado apenas para triagem de viabilidade. Os episódios elegíveis envolveram lavado broncoalveolar, mini-lavado broncoalveolar ou cultura de líquido de lavado broncoalveolar após pelo menos 48 horas de ventilação invasiva. O desfecho baseado no lavado broncoalveolar permitiu a comparação com definições microbiológicas semelhantes às do *Clinical Pulmonary Infection Score*, não um padrão-ouro absoluto. O SCOTCH converte um prior baseado na duração da ventilação em *odds*, aplica razões de verossimilhança para seis domínios e retorna a probabilidade; domínios ausentes foram neutros (razão de verossimilhança = 1,0). O *Clinical Pulmonary Infection Score* ≥ 6 foi o comparador. O desfecho conservador serviu como referência primária, e o desfecho expandido foi usado para análise de sensibilidade.

**Resultados:** Entre 3.200 episódios avaliáveis por lavado broncoalveolar de 2.147 pacientes, 350 atenderam ao desfecho conservador e 603 atenderam ao desfecho expandido. No subconjunto interno de validação (*holdout*), usando um par de limiares exploratório selecionado *post hoc* para igualar a sensibilidade do *Clinical Pulmonary Infection Score*, o SCOTCH e o *Clinical Pulmonary Infection Score* ≥ 6 mostraram sensibilidade idêntica para o desfecho expandido (54,4%; IC95% 47,2 - 61,6), enquanto o SCOTCH melhorou a especificidade (70,4%; IC95% 67,0 - 73,5 *versus* 57,0%; IC95% 53,5 - 60,5) e reduziu as classificações falso-positivas de 326 para 225. A discriminação contínua foi modesta (área sob a curva característica de operação do receptor, 0,597 para o desfecho expandido e 0,535 para o desfecho conservador). Considerando todos os episódios, a regra binária exploratória do SCOTCH teve sensibilidade de 58,0%, especificidade de 70,8%, valor preditivo positivo de 31,6% e valor preditivo negativo de 87,9% para o desfecho expandido.

**Conclusão:** O SCOTCH preservou a sensibilidade no nível do *Clinical Pulmonary Infection Score* ao mesmo tempo que melhorou a especificidade e reduziu as classificações falso-positivas. Esses achados apoiam a validação externa prospectiva do SCOTCH como uma estrutura transparente de gestão diagnóstica.

**Palavras-chave:** Diagnóstico bayesiano; Gerenciamento de antimicrobianos; Estado terminal; Respiração artificial; Pneumonia associada à ventilação mecânica; Lavado broncoalveolar

## INTRODUÇÃO

A pneumonia associada à ventilação mecânica (PAV) é de difícil diagnóstico porque sinais clínicos, radiográficos, inflamatórios, de oxigenação e microbiológicos inespecíficos podem refletir pneumonia ou outras doenças críticas. As diretrizes enfatizam a coleta microbiológica e o gerenciamento de antimicrobianos, ao mesmo tempo que reconhecem a certeza diagnóstica incompleta no momento em que as decisões de tratamento são tomadas [1,2].

O diagnóstico de PAV é complicado por várias condições infecciosas e não infecciosas que a mimetizam, incluindo síndrome do desconforto respiratório agudo (SDRA), pneumonite aspirativa, edema pulmonar, atelectasia e infecção extrapulmonar. A nova definição global de SDRA ilustra ainda mais essa sobreposição, pois agressões pulmonares e não pulmonares podem produzir hipoxemia e alterações de imagem semelhantes às consideradas na avaliação da PAV [3]. O SCOTCH foi concebido para tornar explícita a probabilidade estimada de PAV antes do início ou do escalonamento de antibióticos, alinhando-se aos esforços de gestão diagnóstica para enfrentar o uso persistente de antimicrobianos inadequado ou subótimo em cuidados críticos [4,5].

O *Clinical Pulmonary Infection Score* (CPIS) combina de forma pragmática temperatura, contagem de leucócitos, secreções, oxigenação, radiologia e microbiologia [6]. Seu desempenho varia conforme a população e o padrão de referência [7]: o CPIS modificado apresentou sensibilidade e especificidade próximas de 60% em uma coorte com referência em lavado broncoalveolar (LBA) [8], Schurink *et al.* relataram sensibilidade maior, mas baixa especificidade, quando o LBA quantitativo foi usado como padrão de referência [9], e uma metanálise relatou sensibilidade agregada de 65% e especificidade de 64% [10]. O *Clinical Pulmonary Infection Score* é, portanto, uma estrutura ampla de suspeita, e não uma regra de ação antibiótica altamente específica [11].

O apoio bayesiano à decisão para PAV tem um importante predecessor: Schurink *et al.* desenvolveram um sistema automatizado com forte discriminação [12]. O SCOTCH pertence a essa linhagem. No entanto, ele aborda um problema diferente de implementação: uma estrutura inspecionável, utilizável sem um sistema eletrônico maduro de unidade de terapia intensiva (UTI) ou como uma camada leve dentro de um deles. Priors e razões de verossimilhança explícitos mantêm sua saída auditável e potencialmente adaptável à epidemiologia local após recalibração prospectiva, com requisitos limitados de processamento. Avaliamos se essa abordagem poderia melhorar a especificidade em episódios de suspeita de PAV, com o papel clínico pretendido de reduzir o início ou o escalonamento desnecessário de antibióticos empíricos em episódios de baixo risco, ao mesmo tempo que apoia o tratamento oportuno, guiado por cultura e antibiograma, quando o risco estimado é maior.

## MÉTODOS

### Delineamento do estudo e fontes de dados

Este estudo diagnóstico retrospectivo concluído, de prova de conceito, usou o MIMIC-IV versão 3.1 e notas desidentificadas vinculadas [13-16]. Não envolveu recrutamento prospectivo, intervenção, alerta, implementação à beira do leito nem reidentificação. O AmsterdamUMCdb foi triado quanto à viabilidade externa [17], mas sua documentação de cultura bacteriana relacionada ao LBA não pôde ser operacionalizada de forma confiável; portanto, ele não contribuiu para as estimativas de desempenho diagnóstico.

### População do estudo

Triamos registros de microbiologia e de procedimentos quanto a LBA, mini-LBA e cultura de líquido de LBA. Os episódios elegíveis ocorreram durante a ventilação mecânica invasiva ou imediatamente após um curso de ventilação qualificador, com pelo menos 48 horas de ventilação antes do LBA. Para registros de LBA do mesmo paciente no mesmo dia com classificações conflitantes, o registro negativo foi descartado e o positivo foi mantido; isso afetou um conflito. A construção detalhada da coorte, as características basais e os diagnósticos de admissão são fornecidos nas tabelas 1SA - 1SD (Material Suplementar).

### Padrões de referência

Foram usados dois padrões de referência respaldados por LBA. O desfecho conservador exigia um patógeno provável de PAV com forte respaldo microbiológico quantitativo ou semiquantitativo. O desfecho provável expandido acrescentou episódios com um patógeno típico e respaldo inflamatório de coloração de Gram ou citológico quando a carga quantitativa não estava disponível. Leveduras isoladas, flora mista/normal e prováveis colonizadores foram excluídos.

### Estrutura do modelo SCOTCH

O SCOTCH é um modelo de predição diagnóstica em nível de episódio que estima a probabilidade atual de PAV em um episódio suspeito; aqui, as predições foram avaliadas em relação a padrões de referência respaldados por LBA. Seu mnemônico designa seis domínios familiares: *Secretion* (secreção), *Culture* (cultura), *Oxygenation* (oxigenação), *Temperature* (temperatura), *Consolidation or recent pulmonary imaging abnormality* (consolidação ou alteração recente de imagem pulmonar) e *Hemogram* (hemograma). Diferentemente de um escore por pontos, ele é um calculador bayesiano de razões de verossimilhança, destinado a tornar a probabilidade explícita e auditável.

A probabilidade pré-teste (p) foi convertida em *odds* como p/(1-p) [18,19], multiplicada pelas razões de verossimilhança (RVs) dos domínios aplicáveis e convertida em probabilidade posterior como *odds* posteriores/(1 + *odds* posteriores). Domínios não mensurados, não documentados ou não realizados receberam RV = 1,0 e, portanto, não alteraram a probabilidade. O *prior* em nível de episódio pré-LBA foi pré-especificado antes do relato final do desempenho e não foi estimado a partir do MIMIC-IV: 20% até o dia 3 de ventilação, 25% após o dia 3 até o dia 5, 30% após o dia 5 até o dia 7, 35% após o dia 7 até o dia 10 e 40% depois disso. Esses valores conservadores, informados pela literatura, foram selecionados para representar episódios clinicamente suspeitos de PAV; seu aumento monotônico reflete a associação entre o risco de PAV e a duração da ventilação descrita por Cook *et al.* [20]. Eles não devem ser interpretados como estimativas de probabilidade derivadas diretamente dessa coorte. Para melhorar a ferramenta, recomenda-se a calibração para probabilidades locais durante o uso.

Os domínios à beira do leito, laboratoriais e de oxigenação usaram as 72 horas anteriores ao LBA; imagem e culturas não obtidas por LBA usaram até 96 horas. O vetor de RVs surgiu de uma busca restrita no subconjunto de treinamento e permaneceu inalterado após o refinamento do desfecho. Os detalhes da busca e os valores retidos aparecem nas tabelas 2SA - 2SC (Material Suplementar); a Figura 1 mostra o fluxo de trabalho.

**Figura 1 - Fluxo de trabalho conceitual do SCOTCH.** PAV - pneumonia associada à ventilação mecânica; LBA - lavado broncoalveolar; VM - ventilação mecânica; RV - razão de verossimilhança. O SCOTCH destina-se a episódios de suspeita de pneumonia associada à ventilação mecânica em pacientes ventilados invasivamente nos quais a investigação microbiológica do trato respiratório inferior está sendo considerada ou realizada. A ferramenta combina um *prior* pré-lavado broncoalveolar independente, seis domínios de evidência de razão de verossimilhança inspecionáveis e uma probabilidade pós-teste contínua mapeada em estratos de gestão de risco baixo, moderado e alto. (A figura está disponível no artigo original.)

### Estratos de risco e regra binária exploratória

Esta estrutura retorna uma probabilidade posterior contínua e estratos descritivos de risco baixo (< 20%), moderado (20% a < 45%) e alto (≥ 45%). Conceitualmente, o risco baixo favorece a reavaliação sem antibióticos empíricos desnecessários quando o paciente está estável; o risco moderado favorece nova coleta respiratória e tratamento quando ocorrem deterioração ou instabilidade hemodinâmica; e o risco alto exige uma escolha mais cuidadosa do tratamento empírico, considerando os grupos microbianos identificados com maior frequência, guiada pela microbiologia local e acompanhada de coleta respiratória.

Apenas para a comparação binária retrospectiva com o CPIS, o SCOTCH classificou um episódio como positivo com probabilidade posterior ≥ 7% quando nenhum antibiótico sistêmico estava ativo no LBA e ≥ 47% quando havia antibióticos ativos. Essa regra de comparação binária selecionada internamente é distinta dos estratos descritivos e não é uma recomendação de tratamento à beira do leito.

### Derivação das razões de verossimilhança, dados ausentes e seleção de limiares

As RVs empíricas do subconjunto de treinamento foram RV+ = sensibilidade/(1-especificidade) e RV- = (1-sensibilidade)/especificidade [18]. Uma busca log-uniforme exploratória reteve um vetor restrito a RV+ ≥ 1 e RV- ≤ 1, sem reestimação após o refinamento do desfecho. Essa aproximação *naive* Bayes pressupõe independência condicional, de modo que domínios correlacionados podem contar o sinal em duplicidade. Os limites da busca, o número de candidatos, as sementes e as RVs retidas aparecem nas tabelas 2SB e 2SC (Material Suplementar).

Para a comparação binária retrospectiva relatada na tabela 1 e na figura 2, limiares de 5% a 80% foram examinados separadamente conforme o status de antibiótico. O par 7%/47% foi a regra final de comparação binária exploratória porque maximizou a especificidade entre os pares examinados que mantinham a sensibilidade do desfecho expandido pelo menos igual à do CPIS ≥ 6. Maximizar a especificidade refletiu o objetivo de gestão diagnóstica de reduzir as classificações falso-positivas preservando a sensibilidade no nível do CPIS. Esses limiares *post hoc* não substituem a probabilidade contínua do SCOTCH nem os estratos de risco descritivos de 20%/45% e não são recomendações de tratamento à beira do leito. Qualquer ponto de operação clínico futuro precisaria ser pré-especificado, recalibrado localmente e validado prospectivamente de acordo com seu uso pretendido.

**Tabela 1 - Desempenho interno no subconjunto de validação (*holdout*) da regra binária de comparação exploratória do SCOTCH e do *Clinical Pulmonary Infection Score* nos desfechos conservador e expandido respaldados por lavado broncoalveolar**

| Análise | n | VP | FP | VN | FN | Sensibilidade | Especificidade | VPP | VPN |
|---|---|---|---|---|---|---|---|---|---|
| Regra binária de comparação do SCOTCH, *holdout* expandido | 939 | 98 | 225 | 534 | 82 | 54,4% (47,2 - 61,6) | 70,4% (67,0 - 73,5) | 30,3% (25,6 - 35,6) | 86,7% (83,8 - 89,1) |
| CPIS ≥ 6, *holdout* expandido | 939 | 98 | 326 | 433 | 82 | 54,4% (47,2 - 61,6) | 57,0% (53,5 - 60,5) | 23,1% (19,4 - 27,4) | 84,1% (80,7 - 87,0) |
| Regra binária de comparação do SCOTCH, *holdout* conservador | 939 | 63 | 260 | 564 | 52 | 54,8% (45,7 - 63,6) | 68,4% (65,2 - 71,5) | 19,5% (15,5 - 24,2) | 91,6% (89,0 - 93,7) |
| CPIS ≥ 6, *holdout* conservador | 939 | 60 | 364 | 460 | 55 | 52,2% (43,1 - 61,1) | 55,8% (52,4 - 59,2) | 14,2% (11,1 - 17,8) | 89,3% (86,4 - 91,7) |

VP - verdadeiro positivo; FP - falso positivo; VN - verdadeiro negativo; FN - falso negativo; VPP - valor preditivo positivo; VPN - valor preditivo negativo; CPIS - *Clinical Pulmonary Infection Score*. Os valores nas colunas de sensibilidade, especificidade, valor preditivo positivo e valor preditivo negativo são estimativas pontuais com intervalos de confiança de 95% de Wilson. A AUROC da probabilidade contínua do SCOTCH foi de 0,597 (IC95% de *bootstrap* por agrupamento de pacientes 0,548 - 0,645) para o desfecho expandido e de 0,535 (0,472-0,596) para o desfecho conservador.

**Figura 2 - Comparação interna do desempenho diagnóstico entre a regra binária exploratória do SCOTCH e o CPIS ≥ 6.** CPIS - *Clinical Pulmonary Infection Score*; IC95% - intervalo de confiança de 95%; VPP - valor preditivo positivo; VPN - valor preditivo negativo; VP - verdadeiro positivo. As barras mostram sensibilidade, especificidade, valor preditivo positivo e valor preditivo negativo para o desfecho expandido respaldado por lavado broncoalveolar no subconjunto de validação (*holdout*) designado internamente; as barras de erro mostram os intervalos de confiança de 95% de Wilson. A busca de limiares foi conduzida no conjunto de *holdout*; portanto, esta figura é um resumo interno, e não uma validação independente. (A figura está disponível no artigo original.)

Domínios ausentes do SCOTCH receberam RV = 1,0 em vez de uma classificação negativa; supôs-se que a ausência de dados não era completamente aleatória. Componentes ausentes do CPIS não contribuíram com pontos. As análises de sensibilidade trataram cada domínio ausente do SCOTCH como positivo ou negativo e, separadamente, restringiram a análise a episódios com os seis domínios documentados.

### Elementos pré-especificados e exploratórios

Os elementos pré-especificados foram a população-alvo, os seis domínios, a ausência neutra de dados, o *prior* baseado na duração da ventilação, os três estratos descritivos, o comparador CPIS ≥ 6 e os desfechos conservador e expandido. O vetor numérico de RVs veio de uma busca exploratória no subconjunto de treinamento, e a regra específica por status de antibiótico foi selecionada *post hoc* após a inspeção do *holdout*. Não restou nenhum conjunto de teste externo intocado; as estimativas são geradoras de hipóteses, e não pontos de corte diagnósticos ou terapêuticos validados.

### Comparador e variáveis exploratórias adicionais

O comparador foi o CPIS ≥ 6 reconstruído, usando temperatura, contagem de leucócitos, secreções, pressão parcial de oxigênio/fração inspirada de oxigênio (PaO<sub>2</sub>/FiO<sub>2</sub>), imagem e cultura respiratória não obtida por LBA dentro do mesmo quadro centrado no episódio, quando possível. Os componentes à beira do leito, laboratoriais e de oxigenação foram avaliados nas 72 horas anteriores ao LBA; as culturas respiratórias de imagem e não obtidas por LBA foram avaliadas nas 96 horas anteriores ao LBA. Componentes ausentes não contribuíram com pontos, possivelmente subestimando o CPIS, mas evitando a atribuição de anormalidades não observadas. O recurso online (Material Suplementar) fornece as regras detalhadas.

Análises exploratórias avaliaram variáveis hemodinâmicas, ventilatórias, laboratoriais e de contexto de admissão adicionais que não foram incluídas no cálculo final do SCOTCH. No entanto, elas poderiam contribuir com dados importantes para a classificação epidemiológica de fenótipos inflamatórios e bacterianos e para variações conforme a duração da ventilação mecânica. Suas definições e resultados completos são fornecidos no recurso online (Material Suplementar).

### Análise estatística

Uma divisão 70:30 reprodutível em nível de sujeito definiu os subconjuntos de treinamento e de *holdout*. Relatamos sensibilidade, especificidade, valor preditivo positivo (VPP), valor preditivo negativo (VPN), contagens de erros e intervalos de confiança de 95% (IC95%) de Wilson; a área sob a curva característica de operação do receptor (AUROC) resumiu a discriminação. A calibração usou a prevalência por estrato de risco, o escore de Brier, a calibração geral (*calibration-in-the-large*), o intercepto e a inclinação de recalibração e gráficos por decil de predição. A análise de curva de decisão comparou o SCOTCH com o CPIS ≥ 6 [21]. A inspeção do *holdout* durante a seleção de limiares impediu a validação independente.

A sensibilidade por classe de patógeno foi examinada. A abordagem AUCReshaping descrita por Bhat *et al.* [22] orientou a seleção do ponto de operação porque a AUC global pode ocultar regiões clinicamente prioritárias. A seleção das razões de verossimilhança e dos limiares permaneceu exploratória. Análises suplementares detalhadas são fornecidas no Material Suplementar.

## RESULTADOS

### Características da coorte

A coorte incluiu 3.200 episódios avaliáveis por LBA de 2.147 pacientes, 2.188 internações hospitalares e 2.205 permanências em UTI. A idade mediana foi de 61,0 (49,0 - 71,0) anos, 66,9% dos episódios ocorreram em pacientes do sexo masculino, e a duração mediana da ventilação mecânica antes do LBA foi de 6,1 (3,7 - 10,0) dias. Antibióticos sistêmicos estavam ativos no LBA em 2.576 episódios (80,5%). A mortalidade hospitalar geral foi de 28,1%.

Os diagnósticos de admissão foram heterogêneos e não mutuamente exclusivos, incluindo categorias respiratórias/relacionadas à pneumonia (95,9%), neurológicas (64,6%), renais/metabólicas (76,6%), sepse/choque (60,2%) e trauma/queimaduras (47,8%) (Tabela 1SC - Material Suplementar).

### Triagem de viabilidade do AmsterdamUMCdb

A triagem do AmsterdamUMCdb identificou 134 episódios de LBA/espécime de LBA após pelo menos 48 horas de ventilação, mas apenas 1 tinha um candidato bacteriano típico recuperável. Como a captura de culturas não era confiável, excluímos esses episódios das estimativas de desempenho. Antibióticos estavam ativos no LBA em 23 episódios.

### Desempenho diagnóstico em comparação com o *Clinical Pulmonary Infection Score*

A divisão resultou em 2.261 episódios de treinamento e 939 de *holdout*; 350 atenderam ao desfecho conservador e 603 ao desfecho expandido. A Tabela 1 apresenta o desempenho interno. O desempenho na coorte completa, os resultados por estrato de risco, a análise de curva de decisão, a calibração e as análises de sensibilidade com *bootstrap* por agrupamento de pacientes são fornecidos nas tabelas 3SA - 3SE (Material Suplementar).

No subconjunto interno de *holdout*, o SCOTCH e o CPIS ≥ 6 identificaram o mesmo número de verdadeiros positivos do desfecho expandido (98; sensibilidade 54,4%, IC95% 47,2 - 61,6), enquanto o SCOTCH mostrou maior especificidade (70,4%, IC95% 67,0 - 73,5 *versus* 57,0%, IC95% 53,5 - 60,5) e reduziu as classificações falso-positivas de 326 para 225. Para o desfecho conservador, o SCOTCH mostrou sensibilidade de 54,8% (IC95% 45,7 - 63,6) e especificidade de 68,4% (IC95% 65,2 - 71,5), em comparação com 52,2% (IC95% 43,1 - 61,1) e 55,8% (IC95% 52,4 - 59,2) para o CPIS ≥ 6. A Figura 2 exibe essa comparação interna com IC95% de Wilson. A relação em nível de episódio entre a classificação do CPIS, o desfecho expandido respaldado por LBA e os estratos de risco do SCOTCH é mostrada na figura 1S (Material Suplementar).

A AUROC da probabilidade contínua do SCOTCH no subconjunto interno de *holdout* foi de 0,597 (IC95% de *bootstrap* por agrupamento de pacientes 0,548 - 0,645) para o desfecho expandido e de 0,535 (IC95% de *bootstrap* por agrupamento de pacientes 0,472 - 0,596) para o desfecho conservador. Portanto, o principal sinal foi a melhora da especificidade no ponto de operação, preservando a sensibilidade no nível do CPIS de acordo com o objetivo do estudo, e não uma forte discriminação global ou validação independente.

No subconjunto de *holdout*, a predição média *versus* a prevalência observada foi de 31,7% *versus* 19,2% para o desfecho expandido (Brier 0,187; calibração geral -0,82; inclinação 0,35) e de 31,7% *versus* 12,2% para o desfecho conservador (Brier 0,179; calibração geral -1,44; inclinação 0,15). Esses afastamentos da calibração ideal exigem recalibração durante estudos práticos de implementação da ferramenta, com melhor estratificação conforme a epidemiologia local, sem descartar a funcionalidade da ferramenta para ordenar os estratos de risco e sua aplicabilidade (Tabela 3SD e Figura 2S - Material Suplementar).

Com um limiar de 20%, o benefício líquido foi de 0,0445 para o SCOTCH e de 0,0176 para o CPIS ≥ 6, correspondendo a 21,9 *versus* 11,2 intervenções evitáveis por 100 episódios (Tabela 3SC - Material Suplementar).

### Estratos de risco do SCOTCH

Usando a probabilidade posterior contínua, 1.146 episódios foram de baixo risco, 1.344 de risco moderado e 710 de alto risco. A prevalência do desfecho expandido aumentou entre os estratos (11,7%, 16,4% e 34,9%), e o limite de alto risco isoladamente teve sensibilidade de 41,1% e especificidade de 82,2%. Esses estratos descritivos são separados da regra binária específica por status de antibiótico usada apenas para a comparação retrospectiva com o CPIS. Em conjunto, a prevalência graduada entre os estratos de risco e o limite de alto risco orientado à especificidade apoiam a interpretação do SCOTCH principalmente como uma estrutura exploratória de gestão diagnóstica e de estratificação de risco, e não como um teste diagnóstico independente.

### Domínios individuais do SCOTCH

Nenhum domínio combinou alta sensibilidade e alta especificidade. Secreções e hemograma foram relativamente sensíveis, mas pouco específicos; imagem, temperatura e oxigenação acrescentaram discriminação independente limitada. A cultura não obtida por LBA foi a mais específica e influente (Tabela 4SA - Material Suplementar).

### Variáveis exploratórias adicionais

Norepinefrina e variáveis de piora ventilatória foram clinicamente relevantes, mas insuficientemente específicas por si sós para o presente cálculo. Seu desempenho completo, junto com as análises laboratoriais e de contexto de admissão, aparece na tabela 4SB (Material Suplementar). Elas informaram o desenvolvimento exploratório subsequente do SCOTCH.

### Exposição a antibióticos e mortalidade

Entre os episódios expandidos positivos para PAV, a mortalidade foi de 29,2% com antibióticos ativos no LBA e de 18,9% quando iniciados apenas depois; a mortalidade geral foi semelhante nos grupos positivo e negativo para PAV (27,2% *versus* 28,3%). As tabelas 5SA e 5SB (Material Suplementar) detalham a adequação e a gestão específica por patógeno.

### Subgrupos bacterianos

A sensibilidade variou conforme o patógeno (Figura 3): 66,7% para organismos Gram-positivos, 66,5% para *Staphylococcus aureus*, 80,3% para organismos Gram-negativos comunitários/de vias aéreas superiores e 68,7% para patógenos polimicrobianos. A sensibilidade para não fermentadores de alto risco foi de 50,4% (141 episódios; 70 não detectados; Tabelas 6SA e 6SB [Material Suplementar]).

**Figura 3 - Sensibilidade do SCOTCH por grupo de patógenos no desfecho expandido respaldado por lavado broncoalveolar.** As barras mostram a proporção de episódios detectados pela regra binária de comparação selecionada internamente. A menor sensibilidade para organismos Gram-negativos não fermentadores de alto risco apoia a avaliação prospectiva de reação em cadeia da polimerase molecular ou multiplex direcionada como adjuvante para episódios incertos de risco baixo e moderado. (A figura está disponível no artigo original.)

## DISCUSSÃO

Nesta prova de conceito retrospectiva, uma regra exploratória do SCOTCH preservou a sensibilidade no nível do CPIS ao mesmo tempo que reduziu as classificações falso-positivas no subconjunto interno de *holdout*. A AUROC modesta, o VPP baixo, a seleção *post hoc* de limiares e a inspeção do *holdout* impedem afirmações de acurácia ou validação independentes, mas não diminuem o peso dessa metodologia bayesiana para a construção de estruturas voltadas a facilitar uma prática médica de qualidade.

A maioria dos sinais à beira do leito usados para suspeitar de PAV é clinicamente relevante, mas inespecífica em pacientes sob ventilação mecânica, e pode refletir atelectasia, SDRA, edema pulmonar, aspiração, trauma, inflamação pós-operatória, sepse extrapulmonar ou colonização. O modelo SCOTCH expressa, em vez de ocultar, essa incerteza, com cada domínio observado alterando uma probabilidade contínua. O aumento observado da prevalência dos estratos de baixo para alto risco ilustra uma incerteza residual gradual, e não certeza diagnóstica, permitindo que o médico assistente julgue o peso de cada variável de acordo com o contexto clínico do paciente e a epidemiologia local.

Em comparação com o sistema automatizado de vigilância de Schurink *et al.* [12], o SCOTCH aborda o problema de uma forma mais simples e mais específica para uso em unidades com menos recursos: probabilidade inspecionável em nível de episódio, usando domínios familiares (Tabelas 7SA e 7SB - Material Suplementar). Isso melhora a acessibilidade, mas ainda não alcançou a discriminação nem a evidência prospectiva de um sistema eletrônico maduro. Fornece uma base auditável para o apoio à decisão que pode ser recalibrada sem sistemas de processamento complexos operando continuamente.

Os achados sobre antibióticos reforçam a justificativa de gestão. A maioria dos episódios estava exposta no LBA, e a cobertura empírica foi incompleta entre os episódios positivos totalmente avaliáveis. A maior mortalidade com antibióticos ativos no LBA é uma associação observada, não prova de causalidade, pois a gravidade e a indicação podem confundi-la. A estimativa de probabilidade pode ajudar a evitar tratamento desnecessário em episódios de baixo risco, ao mesmo tempo que preserva o tratamento oportuno guiado por cultura e antibiograma em casos de maior risco. Ela também pode informar a escolha da antibioticoterapia empírica com base nos patógenos identificados com maior frequência em cada grupo, de acordo com a epidemiologia local.

O SCOTCH deixou de detectar mais patógenos Gram-negativos não fermentadores de alto risco, particularmente *Pseudomonas*, *Stenotrophomonas* e *Burkholderia*. Isso apoia a avaliação prospectiva de reação em cadeia da polimerase (PCR) molecular ou multiplex como adjuvante de segundo estágio em episódios incertos de risco baixo e moderado [23]. Embora a positividade molecular possa refletir colonização, a detecção rápida de patógenos de alto risco e de determinantes de resistência poderia, quando integrada à probabilidade clínica e aos dados do antibiograma local, apoiar um refinamento mais precoce da cobertura antimicrobiana enquanto os resultados de cultura e de suscetibilidade estão pendentes.

Estudos futuros devem avaliar a calibração externa, o fluxo de trabalho prospectivo, o diagnóstico molecular [23], a ultrassonografia pulmonar [24], as decisões sobre antibióticos inalatórios [25] e *priors* contextuais, incluindo taxas locais de PAV, ecologia, práticas de prevenção e prescrição [26-28]. No Brasil, o recente movimento rumo a UTIs digitalizadas no âmbito do Sistema Único de Saúde (SUS) cria uma oportunidade para testar se estruturas bayesianas transparentes podem ser recalibradas periodicamente usando dados locais de prontuários eletrônicos, permanecendo auditáveis, clinicamente interpretáveis [29] e úteis para a tomada de decisão clínica, sempre preservando a autonomia do médico. Isso é importante se a execução contínua de Inteligência Artificial de alto custo for difícil de escalar em sistemas com recursos limitados [30,31]. Fluxos de auditoria multimodais executados por médicos experientes poderiam atualizar as informações prévias e as razões de verossimilhança sem substituir o julgamento por uma caixa-preta, posicionando o SCOTCH como uma estrutura transparente, e não como um calculador fixo.

### Limitações

As limitações incluem desempenho retrospectivo em um único banco de dados, padrões de referência respaldados por LBA imperfeitos, rendimento de culturas alterado por antibióticos, documentação incompleta e detalhes quantitativos ou citológicos indisponíveis. A busca exploratória de RVs e a seleção *post hoc* de limiares após a inspeção do *holdout* podem inflar o desempenho; não restou nenhum conjunto externo intocado. O *naive* Bayes pressupõe independência condicional apesar de sinais clínicos correlacionados. O AmsterdamUMCdb não contribuiu com estimativas de desempenho, e episódios repetidos podem permanecer parcialmente dependentes apesar da divisão em nível de sujeito. É necessária validação prospectiva externa antes do uso à beira do leito. Os detalhes de viabilidade do AmsterdamUMCdb são fornecidos na tabela 8S (Material Suplementar), e as análises de sensibilidade com domínios completos e com domínios ausentes são apresentadas nas tabelas 9SA - 9SC (Material Suplementar).

## CONCLUSÃO

Na análise expandida do *holdout* deste estudo retrospectivo de prova de conceito, o SCOTCH identificou o mesmo número de episódios verdadeiro-positivos que o *Clinical Pulmonary Infection Score* ≥ 6, ao mesmo tempo que melhorou a especificidade e produziu menos classificações falso-positivas. Esse achado é relevante porque, mesmo na era digital, persistem desafios de longa data, como o uso racional de antimicrobianos em pacientes críticos. Se validadas prospectivamente e adequadamente calibradas, estruturas transparentes como o SCOTCH poderiam apoiar a autonomia do médico ao tornar as probabilidades explícitas a partir de observações epidemiológicas e clínicas rotineiramente disponíveis, sem exigir processamento contínuo e computacionalmente intensivo de Inteligência Artificial em nível de paciente em larga escala.

## AGRADECIMENTOS

Os autores agradecem ao PhysioNet, ao Laboratório de Fisiologia Computacional do MIT e ao Beth Israel Deaconess Medical Center por fornecerem acesso credenciado ao MIMIC-IV e ao MIMIC-IV-Note, e à equipe do AmsterdamUMCdb por conceder acesso ao AmsterdamUMCdb para triagem de viabilidade. Os provedores de dados não tiveram nenhum papel no delineamento do estudo, na análise dos dados, na interpretação, na preparação do manuscrito nem na decisão de submetê-lo, e este agradecimento não implica endosso das conclusões do estudo.

O manuscrito foi preparado com atenção ao STARD 2015 para estudos de acurácia diagnóstica (BMJ. 2015;351:h5527) e aos princípios do TRIPOD para avaliação de modelos de predição (Ann Intern Med. 2015;162(1):55-63).

## APROVAÇÃO ÉTICA

Este estudo retrospectivo usou dados desidentificados do MIMIC-IV e do MIMIC-IV-Note, previamente coletados, acessados por meio de credenciamento no PhysioNet. O MIMIC-IV tem aprovação do comitê de revisão institucional do Beth Israel Deaconess Medical Center e do Massachusetts Institute of Technology, com dispensa de consentimento informado para dados desidentificados. O AmsterdamUMCdb foi triado sob acesso controlado, mas não foi incluído nas estimativas de desempenho diagnóstico. Não houve contato com pacientes, intervenção nem reidentificação; portanto, não foi necessária aprovação adicional de comitê de ética local para esta análise retrospectiva de banco de dados.

## CONTRIBUIÇÕES DOS AUTORES

M. Carminati concebeu a estrutura SCOTCH, delineou a estratégia de validação retrospectiva, realizou a análise dos dados e redigiu o manuscrito. Y. M. Ferreira contribuiu para o delineamento do estudo, a interpretação clínica e a revisão crítica. F. M. A. Oliveira, M. S. Asato, G. R. Silva e R. M. Ribeiro contribuíram para a interpretação clínica, a revisão da literatura e a revisão crítica. Todos os autores aprovaram o manuscrito final.

## DISPONIBILIDADE DE DADOS E MATERIAIS

O MIMIC-IV e o MIMIC-IV-Note estão disponíveis para usuários credenciados por meio do PhysioNet. O AmsterdamUMCdb está disponível por meio de seu processo de acesso controlado. Os resultados agregados estão incluídos neste artigo e em seu material suplementar. O código de análise derivado e as tabelas agregadas estão disponíveis com o autor correspondente mediante solicitação razoável, sujeitas aos acordos de uso de dados aplicáveis.

## USO DE FERRAMENTAS ASSISTIDAS POR INTELIGÊNCIA ARTIFICIAL

Assistência de modelo de linguagem de grande porte foi usada sob supervisão dos autores para elaboração de código, apoio ao gerenciamento de dados, geração de tabelas e edição de linguagem. Nenhum sistema de inteligência artificial atendeu aos critérios de autoria nem foi listado como autor. Os autores humanos revisaram e aprovaram todas as decisões científicas, análises, interpretações e o conteúdo do manuscrito.

## CONFLITOS DE INTERESSE

Nenhum.

**Submetido em** 5 de junho de 2026; **aceito em** 14 de setembro de 2026.

**Autor correspondente:** Marcelo Carminati, Hospital Geral de Roraima, Universidade Federal de Roraima, Avenida Capitão Ene Garcez, 2.413 - Bairro Aeroporto, CEP 69310-000 - Boa Vista (RR), Brasil. E-mail: marcelocarminati9@gmail.com

**Editor responsável:** Pedro Póvoa

**Nota do tradutor:** (1) A fonte foi o PDF do artigo (o XML não estava disponível); o texto de duas colunas foi extraído sem *layout*, e a Tabela 1 foi reconstruída em Markdown a partir das células extraídas. (2) A atribuição das afiliações a cada autor não pôde ser reconstituída com segurança a partir do PDF; as duas afiliações são listadas em conjunto. (3) A numeração das referências foi conferida (1 a 31) com as citações do texto; as referências aparecem na ordem do original. (4) Os rótulos "Declaração de ética", "Disponibilidade de dados", "Conflitos de interesse" etc. correspondem aos títulos do original. (5) Erros e inconsistências do original foram mantidos (por exemplo, "AUCReshaping" e "AUC" usados lado a lado com "AUROC"; "tabelas 3SA - 3SE"; referência a "online resource" sem especificação; mortalidade maior com antibióticos ativos no LBA, descrita pelos autores como associação). (6) O Material Suplementar não está incluído nesta tradução.

---

## Referências (mantidas no idioma original)

1. Kalil AC, Metersky ML, Klompas M, Muscedere J, Sweeney DA, Palmer LB, et al. Management of adults with hospital-acquired and ventilator-associated pneumonia: 2016 clinical practice guidelines by the Infectious Diseases Society of America and the American Thoracic Society. Clin Infect Dis. 2016;63(5):e61-111.
2. Torres A, Niederman MS, Chastre J, Ewig S, Fernandez-Vandellos P, Hanberger H, et al. International ERS/ESICM/ESCMID/ALAT guidelines for the management of hospital-acquired pneumonia and ventilator-associated pneumonia: Guidelines for the management of hospital-acquired pneumonia (HAP)/ventilator-associated pneumonia (VAP) of the European Respiratory Society (ERS), European Society of Intensive Care Medicine (ESICM), European Society of Clinical Microbiology and Infectious Diseases (ESCMID) and Asociación Latinoamericana del Tórax (ALAT). Eur Respir J. 2017;50(3):1700582.
3. Matthay MA, Arabi Y, Arroliga AC, Bernard G, Bersten AD, Brochard LJ, et al. A new global definition of acute respiratory distress syndrome. Am J Respir Crit Care Med. 2024;209(1):37-47.
4. Gillett EM, Dube KM, Rhee C. Antibiotic considerations in the critically ill: empiric choices and dosing. Crit Care Clin. 2026;42(3):585-609.
5. Spivak ES, Cosgrove SE, Srinivasan A. Measuring appropriate antimicrobial use: attempts at opening the black box. Clin Infect Dis. 2016;63(12):1639-44.
6. Pugin J, Auckenthaler R, Mili N, Janssens JP, Lew PD, Suter PM. Diagnosis of ventilator-associated pneumonia by bacteriologic analysis of bronchoscopic and nonbronchoscopic "blind" bronchoalveolar lavage fluid. Am Rev Respir Dis. 1991;143(5 Pt 1):1121-9.
7. Fàbregas N, Ewig S, Torres A, El-Ebiary M, Ramirez J, de La Bellacasa JP, et al. Clinical diagnosis of ventilator associated pneumonia revisited: comparative validation using immediate post-mortem lung biopsies. Thorax. 1999;54(10):867-73.
8. Fartoukh M, Maitre B, Honoré S, Cerf C, Zahar JR, Brun-Buisson C. Diagnosing pneumonia during mechanical ventilation: the clinical pulmonary infection score revisited. Am J Respir Crit Care Med. 2003;168(2):173-9.
9. Schurink CA, Nieuwenhoven CA, Jacobs JA, Rozenberg-Arska M, Joore HC, Buskens E, et al. Clinical pulmonary infection score for ventilator-associated pneumonia: accuracy and inter-observer variability. Intensive Care Med. 2004;30(2):217-24.
10. Shan J, Chen HL, Zhu JH. Diagnostic accuracy of clinical pulmonary infection score for ventilator-associated pneumonia: a meta-analysis. Respir Care. 2011;56(8):1087-94.
11. Zilberberg MD, Shorr AF. Ventilator-associated pneumonia: the clinical pulmonary infection score as a surrogate for diagnostics and outcome. Clin Infect Dis. 2010;51(S1 Suppl 1):S131-5.
12. Schurink CA, Visscher S, Lucas PJ, van Leeuwen HJ, Buskens E, Hoff RG, et al. A Bayesian decision-support system for diagnosing ventilator-associated pneumonia. Intensive Care Med. 2007;33(8):1379-86.
13. Johnson AE, Bulgarelli L, Pollard T, Gow B, Moody B, Horng S, et al. MIMIC-IV (version 3.1). PhysioNet. 2024. RRID:SCR_007345. Available from https://physionet.org/content/mimiciv/3.1/
14. Johnson AE, Bulgarelli L, Shen L, Gayles A, Shammout A, Horng S, et al. MIMIC-IV, a freely accessible electronic health record dataset. Sci Data. 2023;10(1):1.
15. Goldberger AL, Amaral LA, Glass L, Hausdorff JM, Ivanov PC, Mark RG, et al. PhysioBank, PhysioToolkit, and PhysioNet: components of a new research resource for complex physiologic signals. Circulation. 2000;101(23):E215-20.
16. Johnson AE, Pollard T, Horng S, Celi LA, Mark R. MIMIC-IV-Note: Deidentified free-text clinical notes (version 2.2). PhysioNet. 2023. RRID:SCR_007345.17. Available from https://www.physionet.org/content/mimic-iv-note/2.2/
17. Thoral PJ, Peppink JM, Driessen RH, Sijbrands EJG, Kompanje EJO, Kaplan L, et al. Sharing ICU patient data responsibly under the Society of Critical Care Medicine/European Society of Intensive Care Medicine Joint Data Science Collaboration: the Amsterdam University Medical Centers Database (AmsterdamUMCdb) example. Crit Care Med. 2021;49(6):e563-77.
18. Jaeschke R, Guyatt GH, Sackett DL. Users' guides to the medical literature. III. How to use an article about a diagnostic test. B. What are the results and will they help me in caring for my patients? The Evidence-Based Medicine Working Group. JAMA. 1994;271(9):703-7.
19. Fagan TJ. Letter: nomogram for Bayes's theorem. N Engl J Med. 1975;293(5):257.
20. Cook DJ, Walter SD, Cook RJ, Griffith LE, Guyatt GH, Leasa D, et al. Incidence of and risk factors for ventilator-associated pneumonia in critically ill patients. Ann Intern Med. 1998;129(6):433-40.
21. Vickers AJ, Elkin EB. Decision curve analysis: a novel method for evaluating prediction models. Med Decis Making. 2006;26(6):565-74.
22. Bhat S, Mansoor A, Georgescu B, Panambur AB, Ghesu FC, Islam S, et al. AUCReshaping: improved sensitivity at high-specificity. Sci Rep. 2023;13(1):21097.
23. Peiffer-Smadja N, Bouadma L, Mathy V, Allouche K, Patrier J, Reboul M, et al. Performance and impact of a multiplex PCR in ICU patients with ventilator-associated pneumonia or ventilated hospital-acquired pneumonia. Crit Care. 2020;24(1):366.
24. Orso D, Fonda F, Bove T. Lung ultrasound vs chest radiography for pneumonia diagnosis in critically ill patients in the intensive care unit: a systematic review and Bayesian network diagnostic meta-analysis. EClinicalMedicine. 2025;89:103553.
25. Riveiro V, Casal A, Abelleira R, Valdés L. Advances in inhaled antibiotics for management of respiratory tract infections. Curr Opin Pulm Med. 2023;29(3):160-7.
26. Martinez-Reviejo R, Tejada S, Jansson M, Ruiz-Spinelli A, Ramirez-Estrada S, Ege D, et al. Prevention of ventilator-associated pneumonia through care bundles: a systematic review and meta-analysis. J Intensive Med. 2023;3(4):352-64.
27. Wang S, Zhao X, Wang Q, Wu Y, Xu J, Li R, et al. Impact of early enteral nutrition on ventilator associated pneumonia in intubated severe trauma patients: a propensity score-matched study. Front Nutr. 2023;10:1172526.
28. Klompas M, Branson R, Cawcutt K, Crist M, Eichenwald EC, Greene LR, et al. Strategies to prevent ventilator-associated pneumonia, ventilator-associated events, and nonventilator hospital-acquired pneumonia in acute-care hospitals: 2022 Update. Infect Control Hosp Epidemiol. 2022;43(6):687-713.
29. Brasil. Ministério da Saúde. SUS Digital. Brasília (DF): Ministério da Saúde; sd. [citado 2026 Jul 9]. Disponível em https://www.gov.br/saude/pt-br/composicao/seidigi/sus-digital
30. Pascoe JL, Lu L, Moore MM, Blezek DJ, Ovalle AE, Linderbaum JA, et al. Strategic considerations for selecting artificial intelligence solutions for institutional integration: a single-center experience. Mayo Clin Proc Digit Health. 2024;2(4):665-76.
31. Wahl B, Cossy-Gantner A, Germann S, Schwalbe NR. Artificial intelligence (AI) and global health: how can AI contribute to health in resource-poor settings? BMJ Glob Health. 2018;3(4):e000798.

---

*Tradução não oficial gerada por IA. Consulte o artigo original: https://criticalcarescience.org/article/scotch-for-suspected-ventilator-associated-pneumonia-an-exploratory-bayesian-diagnostic-stewardship-framework/*
