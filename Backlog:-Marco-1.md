# BACKLOG — MARCO 1 DO PROJETO DE PROGRAMAÇÃO PARALELA

## 1. Informações do projeto

**Disciplina:** Programação Paralela (CCO085)
**Problema:** Agrupamento por k-médias (k-means)
**Algoritmo:** K-means — algoritmo de Lloyd
**Marco:** Marco 1
**Objetivo:** Preparar a análise e o planejamento necessários para a futura paralelização do algoritmo utilizando OpenMP e MPI.

---

## 2. Objetivo do backlog

Organizar todas as tarefas necessárias para concluir o Marco 1, desde a compreensão do código sequencial fornecido pelo professor até a elaboração do plano de paralelização.

O Marco 1 deve resultar em um documento em PDF de até 6 páginas e no código correspondente, contendo:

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

---

# 3. Backlog de tarefas

## A. Identificação e compreensão do problema

### M1-01 — Identificar o grupo e o problema

**Prioridade:** P0

**Tarefas:**

* Registrar os três integrantes do grupo.
* Registrar que o problema escolhido é o k-means.
* Confirmar qual código sequencial fornecido pelo professor será utilizado.

**Critério de conclusão:**

* Integrantes e problema definidos e registrados no documento.

---

### M1-02 — Estudar o código sequencial

**Prioridade:** P0

**Tarefas:**

* Ler o código completo.
* Identificar as entradas `N`, `K` e `IT`.
* Identificar como os pontos são gerados.
* Identificar como os centroides iniciais são definidos.
* Entender a estrutura geral do algoritmo.
* Entender como o resultado final é calculado.
* Entender a finalidade do `checksum`.

**Critério de conclusão:**

* Cada integrante consegue explicar o funcionamento geral do programa sem depender do código linha por linha.

---

### M1-03 — Identificar as etapas do algoritmo

**Prioridade:** P0

**Tarefas:**

* Identificar a fase de atribuição dos pontos aos clusters.
* Identificar a fase de recálculo dos centroides.
* Identificar o conjunto de operações repetidas em cada iteração.
* Identificar os pontos em que existe dependência entre as fases.
* Representar o fluxo do algoritmo de forma resumida.

**Critério de conclusão:**

* O grupo consegue descrever claramente o ciclo completo de uma iteração do k-means.

---

## B. Análise do algoritmo

### M1-04 — Determinar a complexidade assintótica

**Prioridade:** P0

**Tarefas:**

* Analisar os loops da fase de atribuição.
* Analisar os loops da fase de recálculo dos centroides.
* Considerar os parâmetros `N`, `K` e `IT`.
* Derivar a complexidade assintótica do algoritmo.
* Registrar a justificativa da complexidade.

**Critério de conclusão:**

* Complexidade apresentada em função das principais variáveis de entrada e devidamente justificada.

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
* Registrar os resultados.
* Organizar os dados em uma tabela ou outra forma de evidência.

**Critério de conclusão:**

* Existe evidência quantitativa de onde o programa concentra seu tempo de execução.

---

### M1-10 — Identificar os hotspots

**Prioridade:** P0

**Tarefas:**

* Comparar os tempos dos diferentes trechos.
* Identificar quais partes dominam o custo computacional.
* Relacionar os hotspots com as fases do k-means.
* Registrar quais partes serão prioritárias na paralelização.
* Justificar a escolha com base nos resultados do perfilamento.

**Critério de conclusão:**

* Os principais hotspots estão identificados e acompanhados de justificativa baseada em medições.

---

## E. Lei de Amdahl

### M1-11 — Estimar a fração paralelizável

**Prioridade:** P1

**Tarefas:**

* Separar as partes potencialmente paralelizáveis das partes que permanecem sequenciais.
* Utilizar o conhecimento obtido no perfilamento.
* Estimar a fração paralelizável do programa.
* Registrar as premissas utilizadas para chegar à estimativa.

**Critério de conclusão:**

* Existe uma estimativa justificada para a fração paralelizável.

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

## F. Plano de paralelização

### M1-13 — Elaborar o plano de paralelização com OpenMP

**Prioridade:** P1

**Tarefas:**

* Identificar quais loops ou etapas poderão ser paralelizados.
* Definir o padrão de paralelização pretendido.
* Verificar quais dados serão compartilhados.
* Identificar possíveis condições de corrida.
* Avaliar se será necessário `critical`, `atomic`, `reduction` ou outra estratégia.
* Justificar a escolha feita.

**Critério de conclusão:**

* O documento explica como o grupo pretende implementar o OpenMP e por que essa estratégia foi escolhida.

---

### M1-14 — Elaborar o plano de paralelização com MPI

**Prioridade:** P1

**Tarefas:**

* Definir como os pontos ou tarefas serão distribuídos entre processos.
* Determinar quais dados cada processo deverá possuir.
* Identificar quais informações precisarão ser comunicadas.
* Identificar os momentos de sincronização.
* Pensar em quais operações coletivas poderão ser necessárias.
* Justificar a estratégia de decomposição escolhida.

**Critério de conclusão:**

* O documento apresenta uma estratégia coerente de decomposição e comunicação para MPI.

---

# 4. Montagem do documento

### M1-15 — Montar o documento do Marco 1

**Prioridade:** P1

**Estrutura sugerida:**

### 1. Introdução

* identificação do grupo;
* problema escolhido;
* objetivo da análise.

### 2. Algoritmo sequencial

* descrição do k-means;
* etapas principais;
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
* cálculo do speedup máximo;
* interpretação do resultado.

### 5. Plano de paralelização

* estratégia OpenMP;
* estratégia MPI;
* justificativas.

### 6. Conclusão

* resumo dos principais achados;
* próximos passos para o Marco 2.

**Critério de conclusão:**

* PDF completo, coerente e com no máximo 6 páginas.

---

# 5. Revisão final

### M1-16 — Conferir os resultados

**Prioridade:** P2

**Tarefas:**

* Conferir todas as medições.
* Conferir cálculos de complexidade.
* Conferir cálculo de Amdahl.
* Conferir tabelas.
* Conferir se os valores apresentados correspondem aos experimentos realizados.
* Verificar se não existem contradições entre as diferentes partes do documento.

**Critério de conclusão:**

* Todos os resultados estão conferidos e consistentes.

---

### M1-17 — Revisar os materiais de entrega

**Prioridade:** P2

**Tarefas:**

* Conferir o código que será entregue.
* Conferir se o código compila.
* Conferir se o documento está dentro do limite de páginas.
* Conferir identificação dos integrantes.
* Conferir se todos os requisitos do Marco 1 foram atendidos.
* Organizar os arquivos para a entrega.

**Critério de conclusão:**

* O pacote de entrega está pronto.

---

# 6. Ordem recomendada de execução

A sequência recomendada é:

**M1-01 → M1-02 → M1-03 → M1-04 → M1-05 → M1-06 → M1-07 → M1-08 → M1-09 → M1-10 → M1-11 → M1-12 → M1-13 → M1-14 → M1-15 → M1-16 → M1-17**

Essa ordem evita começar a escrever o relatório antes de produzir as evidências experimentais.