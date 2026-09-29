# BACKLOG — MARCO 1 DO PROJETO DE PROGRAMAÇÃO PARALELA

## 1. Informações do projeto

**Disciplina:** Programação Paralela (CCO085)
**Problema:** Agrupamento por k-médias (k-means)
**Algoritmo:** K-means — algoritmo de Lloyd
**Marco:** Marco 1
**Objetivo:** Compreender matematicamente o problema escolhido, analisar o algoritmo sequencial, preparar a futura paralelização com OpenMP e MPI e produzir os materiais exigidos para o projeto.

---

## 2. Objetivo do backlog

Organizar todas as tarefas necessárias para o desenvolvimento do projeto, começando pela compreensão matemática do k-means e avançando posteriormente para a análise do algoritmo sequencial, experimentação e planejamento da paralelização.

A orientação mais recente do professor estabelece que, antes da implementação e da paralelização, o grupo deve dominar a **matemática do método escolhido**.

O grupo deverá ser capaz de:

* explicar a matemática completa do k-means;
* explicar para que o método serve e em quais situações pode ser utilizado;
* identificar matematicamente o que é independente e o que é dependente;
* explicar a matemática do método escolhido individualmente;
* apresentar as contas passo a passo;
* resolver um exemplo pequeno, com números, manualmente.

A apresentação dessa etapa **não deve conter**:

* código;
* parâmetros ou variáveis de implementação;
* tipos de dados;
* gráficos de desempenho;
* métricas computacionais;
* estatísticas de execução.

A ideia é compreender o problema antes de implementá-lo e, somente depois, estudar sua paralelização.

---

# 3. Backlog de tarefas

# FASE 0 — MATEMÁTICA DO K-MEANS

## A. Compreensão matemática do problema

### M0-01 — Identificar o problema que o k-means resolve

**Prioridade:** P0

**Tarefas:**

* Compreender qual é o objetivo do agrupamento por k-médias.
* Explicar, em termos matemáticos, o que significa agrupar pontos.
* Entender o papel dos grupos/clusters.
* Entender o papel dos centroides.
* Identificar o que o método procura minimizar ou otimizar.

**Critério de conclusão:**

* Cada integrante consegue explicar, sem utilizar código, qual problema matemático o k-means procura resolver.

---

### M0-02 — Estudar a representação matemática dos pontos

**Prioridade:** P0

**Tarefas:**

* Entender como um ponto é representado matematicamente.
* Identificar as coordenadas de um ponto.
* Entender a relação entre pontos, dimensão e espaço.
* Trabalhar inicialmente com exemplos pequenos e fáceis de visualizar.

**Critério de conclusão:**

* Cada integrante consegue representar e explicar matematicamente os pontos utilizados em um exemplo.

---

### M0-03 — Estudar a distância utilizada pelo método

**Prioridade:** P0

**Tarefas:**

* Estudar a fórmula da distância utilizada no k-means.
* Entender o significado matemático de cada termo.
* Entender geometricamente a distância.
* Conseguir realizar manualmente o cálculo da distância entre um ponto e um centróide.
* Entender por que a distância utilizada permite comparar a proximidade entre pontos e centroides.

**Critério de conclusão:**

* Cada integrante consegue calcular e explicar uma distância manualmente, passo a passo.

---

### M0-04 — Estudar a etapa de atribuição

**Prioridade:** P0

**Tarefas:**

* Entender matematicamente como um ponto é associado a um cluster.
* Comparar a distância de um ponto aos diferentes centroides.
* Entender a escolha do centróide mais próximo.
* Representar matematicamente essa operação.
* Identificar quais cálculos podem ser realizados independentemente nessa etapa.

**Critério de conclusão:**

* Cada integrante consegue explicar e realizar manualmente a atribuição de um conjunto pequeno de pontos aos clusters.

---

### M0-05 — Estudar o cálculo dos centroides

**Prioridade:** P0

**Tarefas:**

* Entender matematicamente o que é o centróide de um cluster.
* Estudar como calcular o centróide a partir dos pontos pertencentes ao grupo.
* Calcular manualmente as coordenadas de novos centroides.
* Entender a relação entre média dos pontos e posição do centróide.
* Identificar operações que podem ser feitas independentemente durante esse cálculo.

**Critério de conclusão:**

* Cada integrante consegue recalcular manualmente os centroides de um exemplo pequeno.

---

### M0-06 — Estudar a função objetivo do k-means

**Prioridade:** P0

**Tarefas:**

* Identificar a função objetivo do método.
* Entender o significado matemático da função.
* Entender a relação entre distância dos pontos e função objetivo.
* Compreender o que significa diminuir o valor da função objetivo.
* Relacionar a função objetivo com as etapas de atribuição e recálculo dos centroides.

**Critério de conclusão:**

* Cada integrante consegue explicar, em linguagem própria, o que a função objetivo representa e qual é sua finalidade.

---

### M0-07 — Estudar o processo iterativo

**Prioridade:** P0

**Tarefas:**

* Entender por que o k-means é executado em etapas repetidas.
* Compreender a sequência:

  * atribuição;
  * recálculo dos centroides;
  * nova atribuição;
  * novo recálculo.
* Entender o que muda de uma iteração para outra.
* Estudar a ideia de convergência.
* Entender possíveis condições para interromper o processo.

**Critério de conclusão:**

* Cada integrante consegue explicar por que o método precisa repetir suas etapas e o que significa convergir.

---

## B. Independência e dependência matemática

### M0-08 — Identificar operações independentes

**Prioridade:** P0

**Tarefas:**

* Analisar quais cálculos podem ser realizados sem depender dos resultados de outros pontos.
* Analisar a independência dos cálculos de distância.
* Analisar a independência das atribuições dos pontos dentro de uma etapa.
* Analisar quais contribuições individuais podem ser calculadas separadamente.

**Critério de conclusão:**

* O grupo consegue apontar, matematicamente, quais operações da etapa de atribuição são independentes.

---

### M0-09 — Identificar operações dependentes

**Prioridade:** P0

**Tarefas:**

* Identificar dependências entre atribuição e recálculo.
* Identificar a dependência dos novos centroides em relação às atribuições.
* Identificar a dependência entre uma iteração e a seguinte.
* Entender por que determinadas etapas precisam ocorrer antes de outras.
* Relacionar essas dependências com a futura paralelização, sem ainda implementar nada.

**Critério de conclusão:**

* O grupo consegue explicar claramente quais operações dependem de resultados anteriores e por quê.

---

## C. Exemplo matemático manual

### M0-10 — Escolher um exemplo pequeno

**Prioridade:** P0

**Tarefas:**

* Escolher poucos pontos.
* Escolher poucos clusters.
* Utilizar números simples o suficiente para realizar as contas manualmente.
* Definir centroides iniciais.
* Garantir que o exemplo permita demonstrar as etapas do método.

**Critério de conclusão:**

* Existe um exemplo pequeno definido para ser utilizado na apresentação.

---

### M0-11 — Resolver o exemplo manualmente

**Prioridade:** P0

**Tarefas:**

* Calcular as distâncias.
* Determinar as atribuições.
* Recalcular os centroides.
* Repetir as etapas quando necessário.
* Registrar todas as contas passo a passo.
* Identificar durante o exemplo quais operações são independentes e quais são dependentes.

**Critério de conclusão:**

* O grupo consegue resolver o exemplo completo à mão e explicar cada cálculo.

---

## D. Preparação da apresentação matemática

### M0-12 — Preparar a explicação matemática para todos os integrantes

**Prioridade:** P0

**Tarefas:**

* Garantir que todos os integrantes estudem a matemática completa do k-means.
* Distribuir possíveis partes da apresentação apenas como organização, e não como divisão exclusiva de conhecimento.
* Fazer com que cada integrante consiga explicar:

  * objetivo do método;
  * distância;
  * atribuição;
  * cálculo do centróide;
  * função objetivo;
  * processo iterativo;
  * independência;
  * dependência;
  * exemplo manual.

**Critério de conclusão:**

* Qualquer integrante consegue explicar a matemática completa do método.

---

### M0-13 — Montar a apresentação da matemática

**Prioridade:** P0

**Tarefas:**

* Escolher entre lousa ou PowerPoint.
* Organizar as fórmulas em ordem lógica.
* Preparar as contas passo a passo.
* Preparar o exemplo numérico.
* Preparar a explicação de independência e dependência.
* Verificar se todos os conceitos matemáticos apresentados podem ser compreendidos sem código.

**Não incluir:**

* código;
* parâmetros de implementação;
* variáveis de programação;
* tipos de dados;
* gráficos de desempenho;
* speedup;
* eficiência;
* métricas computacionais;
* estatísticas de execução.

**Critério de conclusão:**

* A apresentação consegue explicar o método matematicamente, incluindo um exemplo pequeno resolvido manualmente.

---

# FASE 1 — IDENTIFICAÇÃO E ANÁLISE DO PROJETO

## A. Identificação do grupo e do problema

### M1-01 — Identificar o grupo e o problema

**Prioridade:** P0

**Tarefas:**

* Registrar os três integrantes do grupo.
* Registrar que o problema escolhido é o k-means.
* Confirmar qual código sequencial fornecido pelo professor será utilizado.

**Critério de conclusão:**

* Integrantes e problema definidos e registrados.

---

### M1-02 — Estudar o código sequencial

**Prioridade:** P0

**Tarefas:**

* Ler o código completo.
* Identificar como a implementação corresponde às etapas matemáticas estudadas.
* Identificar as entradas e o fluxo geral do programa.
* Entender como o resultado de referência é produzido.
* Relacionar a implementação com a matemática já estudada.

**Critério de conclusão:**

* Cada integrante consegue relacionar o código sequencial às etapas matemáticas do k-means.

---

### M1-03 — Identificar as etapas do algoritmo na implementação

**Prioridade:** P0

**Tarefas:**

* Identificar a fase de atribuição dos pontos aos clusters.
* Identificar a fase de recálculo dos centroides.
* Identificar o conjunto de operações repetidas em cada iteração.
* Identificar os pontos de dependência entre as fases.
* Relacionar as dependências observadas no código com as dependências matemáticas estudadas na Fase 0.

**Critério de conclusão:**

* O grupo consegue descrever o ciclo completo de uma iteração e relacioná-lo com o modelo matemático.

---

# FASE 2 — ANÁLISE DO ALGORITMO

### M1-04 — Determinar a complexidade assintótica

**Prioridade:** P0

**Tarefas:**

* Analisar o custo das principais etapas.
* Considerar os principais fatores que influenciam o crescimento do trabalho.
* Derivar a complexidade assintótica do algoritmo.
* Registrar a justificativa da complexidade.

**Critério de conclusão:**

* Complexidade apresentada e devidamente justificada.

---

# FASE 3 — BASELINE

### M1-05 — Compilar e executar o programa original

**Prioridade:** P0

**Tarefas:**

* Compilar o código sem alterar sua lógica.
* Executar o programa.
* Verificar se o programa produz uma saída válida.
* Registrar o ambiente utilizado.
* Confirmar o trecho de execução utilizado como referência de tempo.

**Critério de conclusão:**

* O código sequencial executa corretamente e produz resultado de referência.

---

### M1-06 — Definir o protocolo de medição

**Prioridade:** P0

**Tarefas:**

* Definir quantas execuções serão realizadas para cada caso.
* Definir se a primeira execução será descartada como aquecimento.
* Definir como o tempo final será obtido.
* Registrar o computador utilizado.
* Registrar o ambiente relevante.
* Definir quais condições serão mantidas constantes entre os testes.

**Critério de conclusão:**

* Existe um procedimento de medição definido e documentado.

---

### M1-07 — Definir os tamanhos de entrada

**Prioridade:** P0

**Tarefas:**

* Escolher pelo menos três tamanhos de entrada.
* Definir os valores utilizados em cada caso.
* Verificar se os casos escolhidos produzem tempos úteis para comparação.

**Critério de conclusão:**

* Existem pelo menos três casos de teste definidos e reproduzíveis.

---

### M1-08 — Realizar as medições do baseline

**Prioridade:** P0

**Tarefas:**

* Executar o programa para cada caso.
* Realizar as repetições definidas.
* Registrar os tempos obtidos.
* Organizar os resultados em uma tabela.

**Critério de conclusão:**

* Existe uma tabela de baseline com pelo menos três tamanhos de entrada e seus respectivos tempos.

---

# FASE 4 — PERFILAMENTO E HOTSPOTS

### M1-09 — Realizar o perfilamento

**Prioridade:** P0

**Tarefas:**

* Identificar os principais trechos ou funções a serem avaliados.
* Medir o tempo gasto nos trechos relevantes.
* Registrar os resultados.
* Organizar as evidências do perfilamento.

**Critério de conclusão:**

* Existe evidência de onde o programa concentra seu tempo de execução.

---

### M1-10 — Identificar os hotspots

**Prioridade:** P0

**Tarefas:**

* Comparar os tempos dos diferentes trechos.
* Identificar as partes que dominam o custo computacional.
* Relacionar os hotspots às fases matemáticas do k-means.
* Determinar quais partes devem ser prioritárias na paralelização.
* Justificar a escolha com base nas medições.

**Critério de conclusão:**

* Os principais hotspots estão identificados e justificados.

---

# FASE 5 — LEI DE AMDAHL

### M1-11 — Estimar a fração paralelizável

**Prioridade:** P1

**Tarefas:**

* Separar as partes potencialmente paralelizáveis das partes que permanecem sequenciais.
* Utilizar os resultados do perfilamento.
* Considerar também as dependências identificadas durante a análise matemática.
* Estimar a fração paralelizável.
* Registrar as premissas utilizadas.

**Critério de conclusão:**

* Existe uma estimativa justificada da fração paralelizável.

---

### M1-12 — Calcular o speedup máximo pela Lei de Amdahl

**Prioridade:** P1

**Tarefas:**

* Aplicar a Lei de Amdahl à fração paralelizável estimada.
* Calcular o speedup máximo teórico.
* Registrar a fórmula utilizada.
* Explicar o significado do resultado para o projeto.

**Critério de conclusão:**

* O speedup máximo teórico está calculado e explicado.

---

# FASE 6 — PLANO DE PARALELIZAÇÃO

### M1-13 — Elaborar o plano de paralelização com OpenMP

**Prioridade:** P1

**Tarefas:**

* Identificar quais etapas poderão ser paralelizadas.
* Relacionar essa escolha às propriedades matemáticas de independência.
* Identificar dados compartilhados.
* Identificar possíveis condições de corrida.
* Avaliar estratégias de sincronização e redução.
* Definir o padrão de paralelização pretendido.
* Justificar a estratégia escolhida.

**Critério de conclusão:**

* O plano OpenMP está definido e justificado com base na matemática e na análise do algoritmo.

---

### M1-14 — Elaborar o plano de paralelização com MPI

**Prioridade:** P1

**Tarefas:**

* Definir como os pontos ou tarefas serão distribuídos.
* Determinar quais dados cada processo deverá possuir.
* Identificar informações que precisarão ser comunicadas.
* Identificar momentos de sincronização.
* Avaliar quais operações coletivas poderão ser necessárias.
* Relacionar a decomposição às operações matematicamente independentes.
* Justificar a estratégia escolhida.

**Critério de conclusão:**

* O plano MPI está definido e justificado com base na matemática e nas dependências do problema.

---

# FASE 7 — MONTAGEM DO DOCUMENTO DO MARCO 1

### M1-15 — Montar o documento do Marco 1

**Prioridade:** P1

**Estrutura sugerida:**

### 1. Identificação

* integrantes;
* problema escolhido.

### 2. Análise do algoritmo

* explicação do algoritmo;
* etapas principais;
* complexidade assintótica.

### 3. Baseline e perfilamento

* metodologia de medição;
* configuração utilizada;
* tamanhos de entrada;
* tabela de tempos;
* perfilamento;
* hotspots.

### 4. Lei de Amdahl

* fração paralelizável;
* cálculo do speedup máximo;
* interpretação do resultado.

### 5. Plano de paralelização

* estratégia OpenMP;
* estratégia MPI;
* justificativas.

### 6. Conclusão

* principais resultados da análise;
* relação entre a análise realizada e os próximos passos do projeto.

**Critério de conclusão:**

* Documento completo, coerente e dentro do limite estabelecido para o Marco 1.

---

# FASE 8 — REVISÃO FINAL

### M1-16 — Conferir os resultados

**Prioridade:** P2

**Tarefas:**

* Conferir todas as medições.
* Conferir a análise da complexidade.
* Conferir o cálculo de Amdahl.
* Conferir as tabelas.
* Conferir se os valores correspondem aos experimentos realizados.
* Verificar se não existem contradições entre as diferentes partes.

**Critério de conclusão:**

* Todos os resultados estão conferidos e consistentes.

---

### M1-17 — Revisar os materiais de entrega

**Prioridade:** P2

**Tarefas:**

* Conferir o código que será entregue.
* Conferir se o código compila.
* Conferir o documento.
* Conferir a identificação dos integrantes.
* Conferir se todos os requisitos do Marco 1 foram atendidos.
* Organizar os arquivos para a entrega.

**Critério de conclusão:**

* O pacote de entrega está pronto.