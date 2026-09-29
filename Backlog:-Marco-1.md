# BACKLOG — MARCO 1 DO PROJETO DE PROGRAMAÇÃO PARALELA

## 1. Informações do projeto

**Disciplina:** Programação Paralela (CCO085)
**Problema:** Agrupamento por k-médias (k-means)
**Algoritmo:** K-means — algoritmo de Lloyd
**Marco:** Marco 1
**Objetivo:** Compreender o problema matemático e o algoritmo escolhido, analisar a implementação sequencial e preparar a futura paralelização utilizando OpenMP e MPI.

---

## 2. Objetivo do backlog

Organizar todas as tarefas necessárias para concluir o Marco 1, desde a compreensão do problema matemático e do código sequencial fornecido pelo professor até a elaboração do plano de paralelização.

O trabalho deve começar pela **compreensão matemática do método**, antes da implementação e da paralelização. O grupo deve compreender:

* para que o k-means serve;
* onde e quando o método pode ser utilizado;
* a matemática envolvida no método;
* quais operações matemáticas são independentes;
* quais operações matemáticas são dependentes;
* como o método funciona passo a passo;
* como resolver um exemplo pequeno manualmente;
* como a matemática se relaciona com a implementação e, posteriormente, com a paralelização.

O Marco 1 também deve contemplar:

* identificação do trio e do problema;
* análise do algoritmo sequencial;
* complexidade assintótica;
* perfilamento e identificação dos hotspots;
* baseline com pelo menos três tamanhos de entrada;
* metodologia de medição;
* estimativa da fração paralelizável;
* speedup máximo previsto pela Lei de Amdahl;
* plano de paralelização em OpenMP;
* plano de paralelização em MPI.

**Observação sobre a apresentação da matemática:** nessa apresentação, o foco deve ser exclusivamente o entendimento do método. Não devem ser apresentados código, parâmetros de implementação, variáveis ou tipos de dados, gráficos de desempenho, métricas computacionais ou estatísticas de execução.

---

# 3. Backlog de tarefas

## A. Identificação e compreensão do problema

### M1-01 — Identificar o grupo e o problema

**Prioridade:** P0

**Tarefas:**

* Registrar os três integrantes do grupo.
* Registrar que o problema escolhido é o k-means.
* Confirmar qual código sequencial fornecido pelo professor será utilizado.
* Identificar qual é o objetivo matemático do problema escolhido.

**Critério de conclusão:**

* Integrantes e problema definidos e registrados.
* O grupo consegue explicar, em termos gerais, qual problema o k-means procura resolver.

---

### M1-02 — Estudar o problema matemático e o código sequencial

**Prioridade:** P0

**Tarefas:**

**Parte matemática:**

* Estudar para que serve o k-means.
* Estudar em quais situações o método pode ser utilizado.
* Entender matematicamente o que são os pontos e os clusters.
* Entender o conceito de centróide.
* Estudar a medida de distância utilizada pelo método.
* Entender matematicamente como um ponto é associado a um cluster.
* Entender matematicamente como um centróide é recalculado.
* Estudar a função matemática utilizada pelo método para avaliar o agrupamento.
* Entender por que as etapas do método são repetidas.
* Estudar o significado de convergência no contexto do método.

**Parte da implementação:**

* Ler o código completo.
* Identificar as entradas `N`, `K` e `IT`.
* Identificar como os pontos são gerados.
* Identificar como os centroides iniciais são definidos.
* Entender a estrutura geral do algoritmo.
* Entender como o resultado final é calculado.
* Entender a finalidade do `checksum`.

**Critério de conclusão:**

* Cada integrante consegue explicar a matemática básica do k-means.
* Cada integrante consegue explicar para que o método serve e em que situações pode ser utilizado.
* Cada integrante consegue explicar o funcionamento geral do programa sem depender do código linha por linha.
* O grupo consegue relacionar as etapas matemáticas do método com as etapas implementadas no programa.

---

### M1-03 — Identificar as etapas, independências e dependências do algoritmo

**Prioridade:** P0

**Tarefas:**

* Identificar a fase de atribuição dos pontos aos clusters.
* Identificar a fase de recálculo dos centroides.
* Identificar o conjunto de operações repetidas em cada iteração.
* Representar o fluxo do algoritmo de forma resumida.
* Identificar quais operações matemáticas podem ser realizadas independentemente.
* Identificar quais operações matemáticas dependem de resultados anteriores.
* Identificar as dependências entre a atribuição dos pontos e o recálculo dos centroides.
* Identificar a dependência entre os centroides recalculados e a próxima iteração.
* Relacionar essas independências e dependências matemáticas com a futura necessidade de paralelização.

**Critério de conclusão:**

* O grupo consegue descrever claramente o ciclo completo de uma iteração do k-means.
* Cada integrante consegue explicar, matematicamente, o que é independente e o que é dependente dentro do método.
* O grupo consegue explicar por que determinadas etapas precisam ocorrer antes de outras.

---

## B. Análise do algoritmo

### M1-04 — Determinar a complexidade assintótica

**Prioridade:** P0

**Tarefas:**

* Analisar matematicamente o custo da fase de atribuição.
* Analisar matematicamente o custo da fase de recálculo dos centroides.
* Analisar o custo do processo iterativo.
* Considerar os parâmetros `N`, `K` e `IT`.
* Derivar a complexidade assintótica do algoritmo.
* Registrar a justificativa da complexidade.
* Relacionar a complexidade ao funcionamento matemático do método.
* Ser capaz de explicar a derivação da complexidade sem depender apenas da estrutura do código.

**Critério de conclusão:**

* Complexidade apresentada em função das principais variáveis de entrada e devidamente justificada.
* Cada integrante consegue explicar de onde vem a complexidade obtida.

---

## C. Preparação do baseline

### M1-05 — Compilar e executar o programa original

**Prioridade:** P0

**Tarefas:**

* Compilar o código sem alterar sua lógica.
* Executar o programa.
* Verificar se o programa produz uma saída válida.
* Registrar o ambiente utilizado.
* Confirmar que o tempo exibido pelo programa corresponde ao trecho que será utilizado como baseline.
* Confirmar que o resultado produzido pelo código sequencial será utilizado como referência de corretude nas etapas posteriores.

**Critério de conclusão:**

* O código sequencial executa corretamente e produz resultado de referência.

---

### M1-06 — Definir o protocolo de medição

**Prioridade:** P0

**Tarefas:**

* Definir quantas execuções serão realizadas para cada caso.
* Definir se a primeira execução será descartada como aquecimento.
* Definir como o tempo final será calculado.
* Registrar o computador utilizado.
* Registrar sistema operacional e informações relevantes do ambiente.
* Definir quais parâmetros serão mantidos constantes entre os testes.

**Critério de conclusão:**

* O grupo possui um procedimento de medição definido e documentado.

---

### M1-07 — Definir os tamanhos de entrada

**Prioridade:** P0

**Tarefas:**

* Escolher pelo menos três tamanhos de entrada.
* Definir os valores de `N`.
* Definir os valores de `K`.
* Definir os valores de `IT`.
* Verificar se os tamanhos escolhidos geram tempos de execução úteis para comparação.

**Critério de conclusão:**

* Existem pelo menos três casos de teste definidos e reproduzíveis.

---

### M1-08 — Realizar as medições do baseline

**Prioridade:** P0

**Tarefas:**

* Executar o programa para cada tamanho de entrada.
* Realizar as repetições definidas no protocolo.
* Registrar os tempos obtidos.
* Calcular a medida escolhida para representar cada caso.
* Organizar os resultados em uma tabela.

**Critério de conclusão:**

* Existe uma tabela de baseline contendo pelo menos três tamanhos de entrada e seus respectivos tempos.

---

## D. Perfilamento e hotspots

### M1-09 — Realizar o perfilamento

**Prioridade:** P0

**Tarefas:**

* Identificar os principais trechos ou funções que devem ser medidos.
* Medir o tempo gasto em cada trecho relevante.
* Relacionar os trechos medidos às etapas matemáticas do k-means.
* Registrar os resultados.
* Organizar os dados em uma tabela ou outra forma de evidência.

**Critério de conclusão:**

* Existe evidência quantitativa de onde o programa concentra seu tempo de execução.
* O grupo consegue relacionar os resultados do perfilamento às etapas do algoritmo estudadas matematicamente.

---

### M1-10 — Identificar os hotspots

**Prioridade:** P0

**Tarefas:**

* Comparar os tempos dos diferentes trechos.
* Identificar quais partes dominam o custo computacional.
* Relacionar os hotspots com as fases do k-means.
* Relacionar os hotspots com as operações matemáticas do método.
* Identificar quais operações independentes podem contribuir para a paralelização.
* Identificar quais dependências matemáticas podem limitar ou exigir sincronização.
* Registrar quais partes serão prioritárias na paralelização.
* Justificar a escolha com base nos resultados do perfilamento e na análise matemática.

**Critério de conclusão:**

* Os principais hotspots estão identificados e acompanhados de justificativa baseada em medições e no funcionamento matemático do algoritmo.

---

## E. Lei de Amdahl

### M1-11 — Estimar a fração paralelizável

**Prioridade:** P1

**Tarefas:**

* Separar as partes potencialmente paralelizáveis das partes que permanecem sequenciais.
* Utilizar o conhecimento obtido no perfilamento.
* Utilizar a análise das independências e dependências matemáticas do k-means.
* Avaliar quais etapas podem ser distribuídas e quais dependem de resultados anteriores.
* Estimar a fração paralelizável do programa.
* Registrar as premissas utilizadas para chegar à estimativa.

**Critério de conclusão:**

* Existe uma estimativa justificada para a fração paralelizável.
* A estimativa considera tanto o perfilamento quanto as dependências do algoritmo.

---

### M1-12 — Calcular o speedup máximo pela Lei de Amdahl

**Prioridade:** P1

**Tarefas:**

* Aplicar a Lei de Amdahl à fração paralelizável estimada.
* Calcular o speedup máximo teórico.
* Registrar a fórmula utilizada.
* Explicar o significado do resultado para o projeto.
* Relacionar o limite teórico às partes sequenciais e dependências identificadas no algoritmo.

**Critério de conclusão:**

* O speedup máximo teórico está calculado e explicado.
* Cada integrante consegue explicar o significado do limite obtido.

---

## F. Plano de paralelização

### M1-13 — Elaborar o plano de paralelização com OpenMP

**Prioridade:** P1

**Tarefas:**

* Identificar quais loops ou etapas poderão ser paralelizados.
* Utilizar as propriedades matemáticas de independência para justificar onde o paralelismo pode ocorrer.
* Identificar quais dados serão compartilhados.
* Identificar possíveis condições de corrida.
* Identificar quais operações exigem combinação ou redução de resultados.
* Avaliar se será necessário `critical`, `atomic`, `reduction` ou outra estratégia.
* Considerar as dependências existentes entre as fases do k-means.
* Definir o padrão de paralelização pretendido.
* Justificar a escolha feita.

**Critério de conclusão:**

* O documento explica como o grupo pretende implementar o OpenMP.
* A estratégia está justificada pela estrutura matemática e pelas dependências do problema.

---

### M1-14 — Elaborar o plano de paralelização com MPI

**Prioridade:** P1

**Tarefas:**

* Definir como os pontos ou tarefas serão distribuídos entre processos.
* Relacionar a divisão dos dados às operações matematicamente independentes.
* Determinar quais dados cada processo deverá possuir.
* Identificar quais informações precisarão ser comunicadas.
* Identificar os momentos de sincronização.
* Relacionar as necessidades de comunicação às dependências matemáticas do algoritmo.
* Pensar em quais operações coletivas poderão ser necessárias.
* Justificar a estratégia de decomposição escolhida.

**Critério de conclusão:**

* O documento apresenta uma estratégia coerente de decomposição e comunicação para MPI.
* A estratégia está relacionada às independências e dependências identificadas no problema matemático.

---

# 4. Montagem do documento

### M1-15 — Montar o documento e a apresentação do Marco 1

**Prioridade:** P1

**Tarefas:**

## A. Documento do Marco 1

**Estrutura sugerida:**

### 1. Introdução

* identificação do grupo;
* problema escolhido;
* objetivo da análise.

### 2. Algoritmo e fundamento matemático

* explicação do problema resolvido pelo k-means;
* para que o método serve;
* situações em que pode ser utilizado;
* etapas matemáticas principais;
* descrição do processo de atribuição;
* descrição do recálculo dos centroides;
* independências e dependências relevantes;
* complexidade assintótica.

### 3. Baseline e perfilamento

* metodologia de medição;
* configuração da máquina;
* tamanhos de entrada;
* tabela de tempos;
* perfilamento;
* hotspots.

### 4. Análise pela Lei de Amdahl

* fração paralelizável;
* relação entre independências, dependências e paralelismo;
* cálculo do speedup máximo;
* interpretação do resultado.

### 5. Plano de paralelização

* estratégia OpenMP;
* estratégia MPI;
* justificativas;
* relação entre a estratégia de paralelização e a matemática do problema.

### 6. Conclusão

* resumo dos principais achados;
* relação entre a compreensão matemática, a análise do algoritmo e a futura implementação;
* próximos passos para o Marco 2.

## B. Apresentação da matemática

* explicar a matemática do k-means;
* explicar para que o método serve;
* explicar onde e quando utilizá-lo;
* explicar as operações matemáticas passo a passo;
* explicar o que é independente e o que é dependente;
* apresentar um exemplo pequeno com números;
* resolver o exemplo manualmente, mostrando as contas passo a passo;
* garantir que todos os integrantes consigam explicar a matemática completa do método.

**Não incluir nessa apresentação:**

* código;
* parâmetros de implementação;
* variáveis de programação;
* tipos de dados;
* gráficos de desempenho;
* métricas computacionais;
* estatísticas de execução.

**Critério de conclusão:**

* PDF completo, coerente e com no máximo 6 páginas.
* Apresentação matemática preparada de forma independente do código e das métricas computacionais.
* Todos os integrantes conseguem explicar a matemática do método e resolver ou explicar o exemplo proposto.

---

# 5. Revisão final

### M1-16 — Conferir os resultados e a compreensão do grupo

**Prioridade:** P2

**Tarefas:**

* Conferir todas as medições.
* Conferir cálculos de complexidade.
* Conferir cálculo de Amdahl.
* Conferir tabelas.
* Conferir se os valores apresentados correspondem aos experimentos realizados.
* Verificar se não existem contradições entre as diferentes partes do documento.
* Conferir se as explicações matemáticas estão corretas e coerentes com o algoritmo.
* Conferir se as relações de independência e dependência foram identificadas corretamente.
* Verificar se todos os integrantes conseguem explicar a matemática completa do método.
* Verificar se todos conseguem explicar a relação entre a matemática e o plano de paralelização.

**Critério de conclusão:**

* Todos os resultados estão conferidos e consistentes.
* Todos os integrantes demonstram compreensão da matemática, do algoritmo e do planejamento de paralelização.

---

### M1-17 — Revisar os materiais de entrega

**Prioridade:** P2

**Tarefas:**

* Conferir o código que será entregue.
* Conferir se o código compila.
* Conferir se o documento está dentro do limite de páginas.
* Conferir identificação dos integrantes.
* Conferir se todos os requisitos do Marco 1 foram atendidos.
* Conferir se a apresentação matemática não contém elementos que o professor proibiu.
* Conferir se a apresentação contém um exemplo pequeno resolvido passo a passo.
* Conferir se todos os integrantes estão preparados para explicar a matemática do método.
* Organizar os arquivos para a entrega.

**Critério de conclusão:**

* O pacote de entrega está pronto.
* O documento e a apresentação estão de acordo com as exigências do professor.
