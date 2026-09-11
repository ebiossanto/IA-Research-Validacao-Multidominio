yaml
---
title: "STC — Structural Transformation Compressor"
summary: "Um procedimento para distinguir compressibilidade estrutural robusta de compressibilidade espúria em modelos de transição."
authors: ["Euzébio Soares dos Santos"]
date: "2026-09-11"
publication_types: ["preprint"] # 'preprint' para artigos ainda não publicados em revistas, ou 'article-journal' para publicados

# Se tiver links para código ou dados, remova o '#' da linha abaixo e insira a URL:
# url_code: "https://github.com"
# url_dataset: "https://osf.io"

STC — Structural Transformation Compressor
Detecção e compressão de estrutura em modelos de transição: apresentação da hipótese, formalização matemática e protocolo de validação
Documento preparado para revisão científica externa — comentários, críticas e sugestões de invalidação são bem-vindos.
Resumo
Este documento apresenta uma hipótese metodológica sobre modelos de transição de primeira ordem (cadeias de Markov discretas): para determinados sistemas — mas não necessariamente todos — existe uma transformação de baixa complexidade, aplicada a pares de estados consecutivos, capaz de agrupar transições semelhantes e reconstruir a dinâmica observada com perda preditiva desprezível fora da amostra. A hipótese é deliberadamente modesta e falsificável: o método é considerado bem-sucedido tanto quando encontra essa estrutura de forma robusta quanto quando conclui corretamente que ela não existe em um dado sistema. O documento formaliza o problema, define os critérios de sucesso e fracasso antes de qualquer coleta de evidência, descreve os controles estatísticos usados para evitar falsos positivos, e propõe um protocolo de validação em múltiplos domínios. O objetivo deste envio é submeter a ideia, a formalização e o protocolo a uma crítica científica externa antes de qualquer alegação de resultado.
1. Motivação e pergunta de pesquisa
Um modelo de transição de primeira ordem sobre q estados possui, em geral, até q(q−1) parâmetros livres — uma linha de probabilidades para cada estado de origem. Em muitos sistemas reais, no entanto, a forma como um par de estados se relaciona pode depender de uma quantidade muito mais simples do que o par completo: por exemplo, apenas da diferença entre os dois estados, da direção do movimento, ou de uma classe residual comum. Quando isso ocorre, é possível substituir o modelo completo por um modelo comprimido, sem perda relevante de capacidade preditiva.
A pergunta central deste projeto é:
Um procedimento automático, com controles estatísticos adequados, consegue distinguir compressibilidade estrutural genuína de compressibilidade espúria em modelos de transição — e fazer isso de forma consistente em domínios muito diferentes entre si?
Note-se que a pergunta não é "este sistema tem estrutura oculta?" isoladamente — é sobre a confiabilidade do próprio procedimento de detecção. Isso é intencional: um método que sempre encontra padrão não é útil; um método útil precisa também saber dizer "não há estrutura aqui além do já conhecido".
2. Formalização matemática
2.1 Estados e matriz de transição
Seja uma sequência observada de estados X₁, X₂, …, Xₙ, com cada Xₜ pertencente a um conjunto finito 𝒮 de tamanho q = |𝒮|. A matriz de transição empírica de primeira ordem é
Pa,b = P(Xt+1 = b | Xt = a),
estimada por contagem de frequências relativas no conjunto de treino.
2.2 Transformação estrutural e kernel reduzido
Uma transformação estrutural é uma função
T : 𝒮 × 𝒮 → 𝒵T
que mapeia cada par ordenado de estados consecutivos (a,b) a uma classe z em um conjunto finito 𝒵ₜ, geralmente muito menor que o número de pares possíveis. Exemplos simples: T(a,b) = b − a (diferença), T(a,b) = sinal(b − a) (direção do movimento), ou T(a,b) = (b − a) mod M (classe residual).
Dado T, o kernel reduzido é estimado apenas no treino por
KT(b | z) = P(Xt+1 = b | T(Xt, Xt+1) = z),
e a matriz de transição reconstruída é
P̂T(b | a) = KT(b | T(a,b)).
Intuitivamente: em vez de aprender uma distribuição de destino separada para cada estado de origem a, o método aprende uma distribuição de destino separada para cada classe estrutural z — e essas classes podem agrupar pares (a,b) muito diferentes entre si, desde que se comportem de forma estatisticamente semelhante.
2.3 Complexidade e razão de compressão
O número de parâmetros livres do modelo completo é Cf = q(q−1) (cada uma das q linhas de P soma 1, retirando um grau de liberdade por linha).
O kernel reduzido tem |𝒵ₜ| classes, cada uma com uma distribuição sobre os q estados de destino — logo (q−1) graus de liberdade por classe:
Ckernel(T) = |𝒵T| · (q − 1).
A complexidade total inclui também o custo de descrever a própria transformação (identificador, hiperparâmetros, limiares de discretização aprendidos):
C(T) = Cdesc(T) + Ckernel(T),       CR = q(q−1) / C(T).
CR > 1 indica compressão real; CR crescente sozinho não é, por si só, evidência de estrutura genuína (ver §3 e §4.3) — apenas de que o modelo é menor.
2.4 Critério de seleção
Entre as transformações candidatas de uma biblioteca finita e pré-registrada, e para cada combinação de hiperparâmetros (incluindo o parâmetro de suavização α e o nível de discretização θ), seleciona-se o candidato que minimiza um critério penalizado calculado exclusivamente no conjunto de validação:
J(T, α, θ) = Lval(T, α, θ) + λ · C(T, α, θ) / Ntreino,
onde Lval é o log-loss médio no conjunto de validação e λ é buscado dentro de um conjunto pequeno pré-definido de valores. Este critério é estruturalmente análogo a critérios do tipo AIC/BIC — é chamado aqui de Critério Penalizado de Log-Verossimilhança (CPLV), termo escolhido deliberadamente para não sugerir uma implementação de Minimum Description Length (MDL) genuína, que exigiria um esquema de codificação em bits e é discutida como extensão teórica separada (§6).
Ponto metodológico central: o conjunto de teste nunca participa desta fórmula. Ele é reservado inteiramente para uma única avaliação final, depois de toda seleção estar concluída (protocolo detalhado no §4.1).
3. Hipótese testável e critérios de refutação
Formulação da hipótese, deliberadamente restrita para ser falsificável:
Para um sistema dinâmico dado, representável como sequência de estados discretos, existe uma transformação T, pertencente a uma família pré-registrada e de baixa complexidade, tal que o modelo comprimido P̂ₜ iguala ou aproxima o desempenho preditivo fora da amostra do modelo Markoviano completo, dentro de uma tolerância ε definida a priori.
O método classifica cada aplicação em uma de quatro categorias, definidas antes da análise de qualquer dataset específico:
Classe
Interpretação
O que significa cientificamente
I
Estrutura conhecida recuperada em dados sintéticos
Validação interna do método (sanity check)
II
Estrutura robusta descoberta em dados reais
Resultado positivo — sujeito a todos os controles do §4
III
Estrutura aparente (treino) que não sobrevive à validação/teste
Falso positivo detectado e descartado pelo próprio método
IV
Ausência de estrutura detectável além dos baselines
Resultado negativo válido, não um fracasso do método

A Classe IV é reportada com o mesmo rigor que a Classe II. Um método que nunca produz Classe III ou IV, em nenhum dos controles negativos do §4.3, deve ser considerado suspeito de super-ajuste (overfitting) ou de erro de implementação — essa é, em si, uma verificação de sanidade do protocolo.
4. Protocolo de validação
4.1 Divisão temporal e regra de não vazamento
Quando os dados são temporais, a divisão é cronológica: 70% treino, 15% validação, 15% teste. Toda a seleção de transformação, hiperparâmetros e discretização usa exclusivamente treino e validação. O conjunto de teste é avaliado uma única vez, depois de toda decisão já tomada, e nunca retroalimenta nenhuma escolha subsequente.
4.2 Controles positivos (sanity checks)
Antes de qualquer dado real, o método é testado em sequências sintéticas onde a transformação verdadeira é conhecida por construção — por exemplo, Xₜ₊₁ = Xₜ + c (mod M), cuja transformação esperada é T(a,b) = (b − a) mod M — incluindo versões com ruído controlado e com múltiplos regimes. O método só avança para dados reais depois de recuperar corretamente essas estruturas conhecidas (Classe I).
4.3 Controles negativos e teste de significância
O método é aplicado também a sequências IID, geradores de números pseudoaleatórios, cadeias de Markov aleatórias e embaralhamentos temporais dos próprios dados reais. Criticamente, o controle negativo executa o pipeline completo de busca e seleção — não apenas testa a transformação vencedora nos dados reais aplicada ao controle. A partir de R réplicas nulas (recomendado R ≥ 500), calcula-se um p-valor empírico para o ganho preditivo observado nos dados reais em relação à distribuição de ganhos obtidos por acaso. Um resultado só é elegível como estrutura robusta se esse p-valor estiver abaixo de um limiar pré-registrado (sugestão inicial: 0,01, com correção para comparações múltiplas entre domínios).
4.4 Critério de decisão
A classificação final de um resultado como estrutura robusta (Classe II) exige, simultaneamente: (a) razão de compressão maior que 1; (b) degradação preditiva no teste dentro da tolerância ε pré-registrada; (c) significância estatística no teste do §4.3; (d) a mesma transformação vencedora (ou equivalente por simetria conhecida) em pelo menos dois de três blocos temporais independentes. Critérios adicionais de suporte — estabilidade sob discretizações alternativas, superioridade sobre métodos de agrupamento genéricos já existentes, ausência de confundidores triviais identificáveis, e interpretabilidade — são usados para diferenciar evidência forte de evidência parcial, mas não substituem os quatro critérios obrigatórios.
5. Plano experimental resumido
1. Implementar e validar os baselines (IID e Markoviano completo suavizado) e a contabilização correta de complexidade.
2. Validar o método inteiramente em controles positivos sintéticos (§4.2) — só prosseguir após recuperação correta das transformações conhecidas.
3. Validar o teste de significância (§4.3) nos próprios controles negativos — o resultado esperado é ausência sistemática de estrutura significativa.
4. Aplicar o protocolo completo a um primeiro domínio real, de preferência um com hipótese de confundidor já conhecida a ser testada (ver nota sobre números primos e gaps, §6).
5. Expandir para domínios adicionais (meteorologia, séries financeiras, dados epidemiológicos agregados, entre outros) apenas depois de o protocolo estar estável no primeiro domínio.
6. Reportar todos os resultados — incluindo Classe III e IV — usando o mesmo formato de relatório padronizado, sem seleção seletiva de domínios favoráveis.
6. Relação com a literatura existente
Este projeto não parte da premissa de que a ideia central é inédita, e uma revisão bibliográfica formal ainda precisa ser aprofundada. Um levantamento preliminar aponta parentesco direto com linhas de pesquisa estabelecidas, entre elas: lumpability de cadeias de Markov (condições sob as quais estados podem ser agrupados preservando a propriedade de Markov); agregação e state abstraction de processos de Markov em física estatística e aprendizado por reforço; spectral clustering aplicado a cadeias de Markov; e seleção de modelos de Markov via MDL e critérios do tipo AIC/BIC.
A contribuição potencial deste trabalho, a ser avaliada criticamente pelo revisor, não está na operação isolada de agrupar transições e penalizar complexidade — isso já existe sob diferentes nomes. Está, possivelmente, na combinação específica de: (i) uma biblioteca finita, pré-registrada e interpretável de transformações candidatas, em vez de agrupamento livre ou não paramétrico; (ii) um protocolo de validação cruzada de múltiplos domínios com controles nulos que replicam o pipeline de seleção inteiro; e (iii) uma separação explícita e contabilizada entre uma camada de compressão estrutural e uma segunda camada, opcional, de compressão espectral do kernel resultante.
7. Nota sobre o benchmark de números primos
O projeto começou com um estudo sobre resíduos de números primos módulo M (por exemplo, M = 30, 210, 2310), e este continua como um dos benchmarks. Há um risco metodológico específico e conhecido neste domínio: aparente estrutura modular pode ser inteiramente explicada pela distribuição dos gaps entre primos consecutivos, gₙ = pₙ₊₁ − pₙ, e não por uma propriedade modular nova. O protocolo inclui explicitamente um teste de controle por esse confundidor antes de qualquer alegação sobre estrutura nos primos.
8. O que se pede ao revisor
Este documento é enviado para obter uma avaliação crítica externa antes de qualquer investimento maior de tempo computacional. Especificamente, pede-se:
•Avaliação da formalização matemática do §2 — há algum erro, imprecisão ou caso degenerado não tratado?
•Avaliação do protocolo de validação do §4 — os controles são suficientes para evitar falsos positivos? Falta algum controle padrão da área?
•Indicação de literatura relevante não identificada no levantamento preliminar do §6, especialmente trabalhos que tornem parte da proposta redundante ou já resolvida.
•Sugestão de datasets ou domínios adicionais em que a hipótese valeria a pena ser testada.
•Qualquer razão pela qual a hipótese, tal como formulada, não seria falsificável na prática — esse é o ponto mais importante desta revisão.

Anexo A — Especificação operacional completa
Material técnico de apoio: biblioteca de transformações, pseudocódigo, controles e template de relatório. Não é necessário para avaliar a ideia central (Corpo do documento, §1–8), mas está incluído para quem quiser reproduzir ou implementar diretamente.
A.1 Biblioteca de transformações
Biblioteca finita, explícita e versionada. Cada candidato tem nome, fórmula, domínio de definição, hiperparâmetros e custo de descrição pré-registrado. A transformação "destino" (T(a,b) = b) foi deliberadamente excluída: ela produz reconstrução trivial de treino (o kernel degenera em uma indicadora perfeita), o que equivale a vazamento da variável-alvo disfarçado de transformação — não uma hipótese estrutural testável.
Código
Transformação
Observação
identity_pair
T(a,b) = (a,b)
Referência de máxima flexibilidade; nunca reportada como "descoberta"
source
T(a,b) = a
Classe determinada pela origem
difference
T(a,b) = b − a
Diferença assinada
absolute_difference
T(a,b) = |b − a|
—
signed_direction
T(a,b) = sinal(b − a)
Para baixo / igual / para cima
same_state
T(a,b) = 1(a = b)
Permanência ou mudança
cyclic_difference
T(a,b) = (b − a) mod q
Espaço cíclico
residue_difference
T(a,b) = (b − a) mod M
Estrutura modular
residue_pair
T(a,b) = (a mod M, b mod M)
Par de resíduos
ordered_distance
T(a,b) = d(a,b)
Distância definida pelo domínio
regime_change
Regra categórica pré-definida
Mudança de regime

Uma nova família de transformação só entra na biblioteca depois de registrada antes da análise confirmatória, ou avaliada em uma coleção de dados independente.
A.1.1 Transformações modulares e não invertibilidade
Para estados inteiros e módulo M: T_add(a,b) = (b − a) mod M, e T_mult(a,b) = b·a⁻¹ mod M quando definido. O inverso modular de a só existe quando mdc(a, M) = 1. Política fixada: estados não invertíveis recebem uma classe explícita "noninvertible", nunca são descartados silenciosamente nem fundidos por conveniência a outra classe. Essa política é idêntica em treino, validação e teste, e seu custo entra em C_desc(T).
A.2 Discretização
Uma saída contínua U(a,b) nunca é usada diretamente como identificador de classe — é sempre quantizada por intervalos de largura fixa, quantis de treino, ou limites de domínio previamente justificados, com B ∈ {2,4,8,16} classes, limitado pelo volume de dados. Limites são aprendidos apenas no treino e congelados em validação/teste. Cada classe precisa de pelo menos 20 observações no treino (classes raras são unidas conforme regra pré-definida). Para domínios onde o próprio estado bruto é contínuo (clima, finanças), há uma discretização adicional, anterior à transformação T, que define os estados 𝒮 — seguindo as mesmas regras e com o custo igualmente contabilizado no orçamento de complexidade.
A.3 Estimação do kernel reduzido
Contagens no treino: n(z,b) = número de transições com T(Xₜ,Xₜ₊₁) = z e Xₜ₊₁ = b; n(z) = soma sobre b. Kernel com suavização de Dirichlet simétrica:
K̂T,α(b|z) = (n(z,b) + α) / (n(z) + q·α),   α ∈ {0.001, 0.01, 0.1, 1},
selecionado apenas em validação. O baseline Markoviano completo usa a mesma forma de suavização, substituindo z por a diretamente.
A.4 Teste estatístico de múltiplas comparações
Procedimento formal para o controle nulo do §4.3:
1. Gerar R réplicas nulas (recomendado R ≥ 500) por reamostragem apropriada ao domínio: embaralhamento temporal, blocos permutados, ou simulação de cadeia de Markov ajustada às marginais observadas, sem a estrutura testada.
2. Para cada réplica, rodar o pipeline completo de busca e seleção (não apenas reaplicar a transformação vencedora dos dados reais) e registrar o melhor ganho ΔL* obtido por acaso.
3. Calcular o p-valor empírico: p = (1 + #{réplicas com ΔL* ≥ ΔL observado}) / (R + 1).
4. Comparar contra um limiar pré-registrado (sugestão: 0,01), com correção de Bonferroni ou FDR quando múltiplos domínios forem testados na mesma rodada de publicação.
A.5 Critério operacional de "estrutura robusta"
Classificação em dois níveis, definidos antes da análise confirmatória:
Nível 1 — critérios obrigatórios (todos precisam ser satisfeitos):
•(a) razão de compressão CR > 1;
•(b) degradação preditiva no teste dentro da tolerância ε pré-registrada;
•(c) p-valor abaixo do limiar do teste do Anexo A.4;
•(d) a mesma transformação vencedora (ou equivalente por simetria conhecida) em pelo menos 2 de 3 blocos temporais independentes.
Nível 2 — critérios de suporte (é preciso satisfazer ao menos 3 de 5):
•(e) estável sob discretizações alternativas;
•(f) estável sob diferentes tamanhos amostrais;
•(g) supera modelos de baixo posto/agrupamento genéricos, não só o Markoviano completo;
•(h) não depende de um confundidor trivial identificado;
•(i) tem interpretação matemática/estatística clara.
Classificação final: todos do Nível 1 + ≥3 do Nível 2 → Classe II plena. Todos do Nível 1 mas <3 do Nível 2 → evidência parcial. Qualquer falha no Nível 1 → Classe III (se havia sinal em treino) ou Classe IV (se nunca houve sinal além do baseline).
A.6 Prevenção de memorização
Transformações aprendidas nunca são tabelas livres por par (equivalem a memorização e são penalizadas como o modelo completo). Toda transformação aprendida deve: pertencer a uma família paramétrica definida antes da análise; ter número limitado de parâmetros; ser ajustada só no treino; ter limite máximo de classes; respeitar tamanho mínimo por classe; ter seus parâmetros contados em C_desc(T); ser avaliada em validação independente; ser avaliada uma única vez no teste final. Família de exemplo para extensão futura, com poucos parâmetros e bins limitados:
Tθ(a,b) = Qθ(θ₀ + θ₁a + θ₂b + θ₃|b−a|).
A.7 Modelos de comparação obrigatórios
Modelo
Função
IID
Testar ausência de dependência temporal
Markoviano completo suavizado
Referência de máxima flexibilidade de 1ª ordem
Transformação candidata
Testar compressão estrutural
Sequência embaralhada
Detectar ganho por acaso/representação
Nulo paramétrico
Distribuição do melhor ganho sob ausência de estrutura (A.4)
Baixo posto / agrupamento genérico
Comparar contra outras reduções conhecidas na literatura

A.8 Pseudocódigo operacional
ENTRADA:
    sequência X[1..N]
    biblioteca finita B de transformações (sem 'destination')
    partição temporal treino/validação/teste
    conjuntos Alpha, Lambda, hiperparâmetros H
    R réplicas nulas, threshold de significância

1. Dividir X cronologicamente.
2. Aprender parâmetros de discretização de ESTADO (se contínuo) só no treino.
3. Aprender parâmetros de discretização de SAÍDA de T só no treino.
4. Aplicar a mesma discretização a treino, validação e teste.
5. Ajustar baselines IID, Markoviano completo, baixo-posto/agrupamento no treino.
6. Para cada transformação T em B:
       Para cada hiperparâmetro h de T (incluindo módulo M quando aplicável):
           calcular z_t = T_h(X_t, X_{t+1}) no treino
           se T envolve inversão modular: aplicar classe 'noninvertible'
           unir/rejeitar classes com menos de m_min observações
           contar n[z,b] e n[z]
           Para cada alpha em Alpha:
               estimar K[b|z] = (n[z,b]+alpha)/(n[z]+q*alpha)
               calcular L_val (NUNCA L_teste)
               calcular C(T) = C_desc(T) + |Z_T|*(q-1)
               Para cada lambda em Lambda:
                   calcular J = L_val + lambda*C/N_train
                   registrar candidato
7. Selecionar o menor J; desempate pela menor complexidade.
8. Reestimar o candidato vencedor em treino + validação.
9. Avaliar UMA ÚNICA VEZ no teste: log-loss; ganho; compressão;
   erro de reconstrução; estabilidade em blocos; nº de classes.
10. Rodar R réplicas nulas do pipeline COMPLETO (passos 1-9) e
    calcular p-valor empírico (Anexo A.4).
11. Aplicar a regra de classificação do Anexo A.5.
12. Classificar como Classe I/II/III/IV.

A.9 Controles positivos e negativos
Controles positivos
•Aditiva: Xₜ₊₁ = Xₜ + c (mod M), transformação esperada T(a,b) = (b−a) mod M.
•Multiplicativa: Xₜ₊₁ = c·Xₜ (mod M), com tratamento explícito de não invertíveis.
•Não linear: Xₜ₊₁ = f(Xₜ) + ε (mod M), com níveis controlados de ruído.
•Múltiplas transformações: regimes distintos com T diferentes — testa quando uma única T falha e se compensa estender para transformações condicionais.
Controles negativos
•Sequências IID; PRNG; matrizes de transição aleatórias; cadeias de Markov aleatórias.
•Embaralhamento temporal; blocos temporais permutados.
•Simulações nulas com marginais semelhantes às dos dados reais.
Nenhuma transformação simples e estável deve produzir ganho robusto (Classe II) em nenhum desses controles. Se acontecer, investigar nesta ordem: overfitting, discretização, seleção, tamanho amostral, múltiplas comparações, erro de implementação.
A.10 Datasets reais — notas específicas
Meteorologia, finanças e saúde pública
Temperatura, umidade, pressão, precipitação, vento, radiação (discretização de estado documentada, §A.2). Retornos, volume, volatilidade, regimes de mercado — uso exclusivamente estatístico, nunca para recomendar investimento. Dados agregados de incidência/mortalidade/imunização — caráter populacional, sem inferência clínica individual.
Tráfego aéreo (pendência em aberto)
Nenhuma fonte de dados concreta e autorizada foi identificada ainda. Sem isso, este domínio deve ser tratado como candidato a corte da lista, não como item confirmado.
Lotofácil — representação corrigida
A representação literal Xₜ ∈ {0,1}²⁵ implica até 2²⁵ estados possíveis — inviável para o baseline Markoviano completo. Correção: usar desde o início uma representação de baixa dimensão, por exemplo número de dezenas repetidas em relação ao sorteio anterior, soma das dezenas, paridade, ou quantidade de dezenas consecutivas — cada uma tratada como um sistema separado, pequeno e tratável. O dataset não é, por definição, prova automática de IID, e nunca é usado para recomendar apostas ou prever resultados.
Números primos
Resíduos para M = 30, 210, 2310; comparação entre diferenças, gaps gₙ = pₙ₊₁ − pₙ, classes residuais e transformações modulares. Teste específico recomendado: condicionar por gₙ e verificar se o ganho estrutural desaparece, antes de qualquer alegação de estrutura modular nova.
A.11 Segunda camada: compressão espectral
Após a compressão estrutural (P → K_T), aproximação espectral K_T ≈ Σⱼ cⱼΦⱼ, com perdas sempre separadas: erro estrutural D(P, K_T) e erro espectral D(K_T, K_T,k). Constrói-se uma curva de compressão-informação para k = 1,...,k_max, registrando o menor k* tal que a perda adicional fique abaixo de um limiar ε. Nenhuma perda espectral é atribuída à transformação estrutural — orçamentos independentes. Uma assinatura espectral (valores singulares normalizados) pode ser explorada como forma de comparar sistemas diferentes, mas é tratada como hipótese exploratória adicional, com validação própria.
A.12 Limitações previstas
Discretização pode criar ou destruir estrutura aparente. Não estacionariedade pode fazer uma transformação funcionar num período e falhar noutro. Amostras pequenas geram classes raras e estimativas instáveis. Biblioteca extensa aumenta risco de falso positivo por seleção (mitigado, não eliminado, pelo teste do Anexo A.4). Dados multidimensionais podem exigir representações que já embutem parte da estrutura buscada. O método não é apresentado como descoberta causal, lei fundamental ou explicação do sistema — compressibilidade não implica causalidade, correlação não implica explicação, bom ajuste não implica descoberta científica.
A.13 Ordem recomendada de implementação
1. Modelos IID e Markoviano completo, com fórmula de complexidade corrigida.
2. Kernel estrutural para transformações discretas, sem 'destination'.
3. Suavização de Dirichlet.
4. Divisão cronológica e validação sem vazamento (auditar: nenhuma fórmula de seleção usa L_teste).
5. Complexidade e razão de compressão com a fórmula corrigida.
6. Controles positivos sintéticos (Anexo A.9).
7. IID, PRNG, embaralhamento — já rodando o pipeline completo de seleção.
8. Teste estatístico de múltiplas comparações implementado e validado nos próprios controles negativos.
9. Verificar recuperação das transformações conhecidas nos controles positivos.
10. Um único dataset real simples (sugestão: primos, por já ter hipótese de confundidor conhecida a testar).
11. Só depois: módulos adicionais, QRNG, e os demais domínios — cortando ou adiando explicitamente qualquer domínio sem fonte de dados definida.
A.14 Template de relatório final por dataset
Campo
Resultado
Número de estados

Representação

Regra de discretização (estado e saída de T)

Transformação vencedora / alternativa

Parâmetros — completo / comprimido

Razão de compressão

Log-loss completo / comprimido / ΔL

p-valor (Anexo A.4)

Erro de reconstrução

Estabilidade (blocos, amostras, discretizações)

Comparação com nulos e baixo-posto genérico

Confundidores investigados

Interpretação / Limitações

Classe final (I/II/III/IV)


A.15 Checklist de auditoria antes de rodar qualquer experimento
•Nenhuma fórmula J(...) contém L_teste
•C_kernel(T) = |Z_T|·(q-1) implementado (não a fórmula antiga baseada em (|Z_T|-1)·q)
•'destination' não está na biblioteca de transformações
•'noninvertible' implementado como classe explícita em T_mult
•Teste de múltiplas comparações (Anexo A.4) validado nos controles negativos antes de tocar em dados reais
•Regra de classificação do Anexo A.5 codificada, não decidida manualmente após ver os resultados
•Representação de baixa dimensão da Lotofácil definida e documentada antes da análise
•Fonte de dados de tráfego aéreo confirmada, ou domínio formalmente adiado/cortado
•Termo "MDL" não aparece descrevendo o critério de seleção atual (CPLV)

Fim do documento.
