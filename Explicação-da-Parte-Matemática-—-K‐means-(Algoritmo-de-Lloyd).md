# Parte Matemática — K-means (Algoritmo de Lloyd)

## 1. Objetivo do estudo

Este documento apresenta a matemática básica necessária para entender o k-means usado no projeto. A intenção é que cada integrante consiga explicar **o que o método faz, por que ele funciona em termos gerais e como cada etapa matemática aparece no programa C++**.

---

## 2. Para que serve o k-means?

O **k-means** é um método de **agrupamento (clustering)**. Ele recebe um conjunto de dados e tenta separá-lo em `K` grupos, chamados **clusters**, de forma que os pontos que pertencem ao mesmo grupo fiquem, em geral, próximos entre si.

A ideia central é representar cada grupo por um ponto chamado **centróide**. O algoritmo alterna entre duas etapas:

1. associar cada ponto ao centróide mais próximo;
2. recalcular cada centróide usando os pontos que foram associados a ele.

Essas duas etapas são repetidas várias vezes.

### Exemplos de situações em que pode ser utilizado

O k-means pode ser aplicado quando existe interesse em encontrar grupos naturais em dados sem possuir previamente os rótulos dos grupos. Exemplos comuns:

- segmentação de clientes por características de consumo;
- agrupamento de documentos ou textos por características numéricas;
- compressão ou quantização de imagens;
- agrupamento de observações experimentais;
- organização de pontos em um espaço por proximidade.

O método é especialmente adequado quando os dados podem ser representados numericamente e a noção de proximidade escolhida faz sentido para o problema.

---

## 3. O que são os pontos matematicamente?

Neste projeto, cada ponto possui duas coordenadas: `x` e `y`.

Podemos representar um ponto como um vetor de duas dimensões:

\[
p_i = (x_i, y_i)
\]

onde:

- `i` identifica o ponto;
- `x_i` é a coordenada no primeiro eixo;
- `y_i` é a coordenada no segundo eixo.

Como o programa cria `px[i]` e `py[i]`, o ponto `i` é exatamente:

\[
p_i = (px[i], py[i])
\]

O conjunto de dados possui `N` pontos:

\[
p_1, p_2, \ldots, p_N
\]

ou, usando índice começando em zero, `p_0, ..., p_(N-1)`.

---

## 4. O que é um cluster?

Um **cluster** é um conjunto de pontos que o algoritmo decidiu colocar no mesmo grupo.

Se existem `K` clusters, podemos representá-los por conjuntos:

\[
C_1, C_2, \ldots, C_K
\]

Cada ponto pertence a um desses grupos após a etapa de atribuição.

É importante diferenciar duas coisas:

- o **cluster** é o conjunto dos pontos associados a um grupo;
- o **centróide** é um ponto que representa a posição média desse grupo.

No código, o cluster de um ponto é indicado por `rotulo[i]`. Por exemplo, se:

```text
rotulo[10] = 3
```

isso significa que o ponto de índice `10` foi associado ao cluster de índice `3`.

---

## 5. O que é o centróide?

O centróide de um conjunto de pontos é, neste contexto, a **média das coordenadas dos pontos daquele cluster**.

Para um cluster `C_j`, o centróide é:

\[
\mu_j = (\bar{x}_j, \bar{y}_j)
\]

com:

\[
\bar{x}_j = \frac{1}{|C_j|}\sum_{p_i \in C_j} x_i
\]

\[
\bar{y}_j = \frac{1}{|C_j|}\sum_{p_i \in C_j} y_i
\]

Portanto, o centróide fica no ponto médio das coordenadas dos elementos do cluster.

No código, as coordenadas dos centróides são armazenadas separadamente:

```cpp
vector<double> cx(K), cy(K);
```

Assim, o centróide `j` é:

\[
\mu_j = (cx[j], cy[j])
\]

---

## 6. Medida de distância usada

O programa usa a **distância Euclidiana ao quadrado**.

Para um ponto

\[
p_i=(x_i,y_i)
\]

e um centróide

\[
\mu_j=(c_{xj},c_{yj})
\]

a distância Euclidiana é:

\[
d(p_i,\mu_j)=\sqrt{(x_i-c_{xj})^2+(y_i-c_{yj})^2}
\]

Porém, o código calcula:

\[
d^2(p_i,\mu_j)=(x_i-c_{xj})^2+(y_i-c_{yj})^2
\]

sem calcular a raiz quadrada.

Isso é suficiente para decidir qual centróide é o mais próximo, porque a função raiz quadrada é crescente: se uma distância é menor que outra, seu quadrado também será menor.

No código:

```cpp
double dx = px[i]-cx[j], dy = py[i]-cy[j];
double d = dx*dx + dy*dy;
```

Logo:

\[
 dx = x_i-c_{xj}
\]

\[
 dy = y_i-c_{yj}
\]

\[
 d = dx^2+dy^2
\]

---

## 7. Como um ponto é associado a um cluster?

Para cada ponto `p_i`, o algoritmo calcula a distância até cada um dos `K` centróides e escolhe o centróide mais próximo.

Matematicamente, o rótulo do ponto pode ser escrito como:

\[
label(i)=\arg\min_j d^2(p_i,\mu_j)
\]

Isto significa:

> escolher o índice `j` que produz a menor distância quadrática entre o ponto e o centróide.

No código:

```cpp
double best = 1e18;
int bj = 0;

for (int j = 0; j < K; j++) {
    double dx = px[i]-cx[j], dy = py[i]-cy[j];
    double d = dx*dx + dy*dy;
    if (d < best) {
        best = d;
        bj = j;
    }
}

rotulo[i] = bj;
```

A variável `best` guarda a menor distância encontrada até o momento e `bj` guarda o cluster correspondente.

---

## 8. Como o centróide é recalculado?

Depois que todos os pontos receberam um rótulo, o algoritmo calcula a média das coordenadas dos pontos de cada cluster.

Para cada cluster `j`, primeiro calculamos:

\[
S_{x,j}=\sum_{p_i\in C_j}x_i
\]

\[
S_{y,j}=\sum_{p_i\in C_j}y_i
\]

E também contamos quantos pontos pertencem ao cluster:

\[
n_j=|C_j|
\]

Depois, fazemos:

\[
c_{xj}=\frac{S_{x,j}}{n_j}
\]

\[
c_{yj}=\frac{S_{y,j}}{n_j}
\]

No código, isso corresponde a:

```cpp
vector<double> sx(K, 0), sy(K, 0);
vector<long> cnt(K, 0);
```

Durante a passagem pelos pontos:

```cpp
int j = rotulo[i];
sx[j] += px[i];
sy[j] += py[i];
cnt[j]++;
```

Depois:

```cpp
for (int j = 0; j < K; j++)
    if (cnt[j]) {
        cx[j] = sx[j]/cnt[j];
        cy[j] = sy[j]/cnt[j];
    }
```

A condição `if (cnt[j])` evita divisão por zero quando nenhum ponto foi associado ao cluster.

Nesse caso, o código simplesmente mantém o centróide anterior.

---

## 9. Qual função matemática avalia o agrupamento?

A função objetivo tradicional do k-means é a **soma dos erros quadráticos dentro dos clusters**, frequentemente chamada de SSE (Sum of Squared Errors) ou, em algumas bibliotecas, de inertia.

Ela pode ser escrita como:

\[
J=\sum_{j=1}^{K}\sum_{p_i\in C_j}\|p_i-\mu_j\|^2
\]

Para pontos em duas dimensões:

\[
J=\sum_{j=1}^{K}\sum_{p_i\in C_j}
\left[(x_i-c_{xj})^2+(y_i-c_{yj})^2\right]
\]

A ideia é simples: somar o quadrado da distância de cada ponto ao centróide de seu cluster.

Quanto menor for essa soma, menor é o erro interno do agrupamento segundo essa função.

### Importante para este código

O programa **não calcula explicitamente `J`** e não imprime esse valor.

Ele usa a mesma distância quadrática na etapa de atribuição e recalcula os centróides pela média, que são justamente as operações fundamentais do algoritmo de Lloyd. Portanto, a função objetivo é parte da fundamentação matemática do método, mas não aparece como uma variável explícita no código.

---

## 10. Por que as etapas são repetidas?

Uma única etapa de atribuição normalmente não produz o agrupamento final.

Isso acontece porque existe uma dependência entre as duas operações:

1. os centróides atuais determinam a quais clusters os pontos pertencem;
2. os pontos associados determinam onde os novos centróides devem ficar;
3. os novos centróides alteram as distâncias;
4. as novas distâncias podem mudar as associações dos pontos.

Por isso, o algoritmo alterna:

\[
\text{atribuição}\rightarrow\text{recalculo}\rightarrow\text{atribuição}\rightarrow\text{recalculo}\rightarrow\cdots
\]

A repetição procura estabilizar as associações e os centróides.

---

## 11. O que significa convergência?

No contexto do k-means, **convergência** significa que o processo chegou a uma situação em que novas iterações deixam de produzir mudanças relevantes no agrupamento ou nos centróides, de acordo com o critério utilizado.

Um modo conceitual de verificar isso seria observar se:

- os rótulos dos pontos não mudaram; ou
- a alteração dos centróides ficou abaixo de uma tolerância; ou
- a função objetivo deixou de diminuir de maneira significativa.

O algoritmo de Lloyd reduz a função objetivo a cada etapa de otimização, embora isso não implique encontrar necessariamente o melhor agrupamento global possível. O resultado pode depender da inicialização dos centróides.

### Convergência neste programa

Este programa **não verifica convergência diretamente**.

Ele recebe `IT`, que representa o número de iterações, e repete as duas fases exatamente `IT` vezes.

Portanto:

```text
IT = número fixo de repetições
```

não significa:

```text
IT = número de repetições até convergir
```

Essa diferença é importante para explicar corretamente o código.

---

## 12. Exemplo matemático simples

Considere três pontos em um cluster:

\[
(2,2),\quad(4,4),\quad(6,2)
\]

O centróide será:

\[
\bar{x}=\frac{2+4+6}{3}=4
\]

\[
\bar{y}=\frac{2+4+2}{3}=\frac{8}{3}
\]

Logo:

\[
\mu=\left(4,\frac{8}{3}\right)
\]

Esse exemplo mostra o princípio usado pelo programa: somar as coordenadas e dividir pela quantidade de pontos.

---

## 13. Resumo do algoritmo matemático

Podemos resumir o k-means de `K` clusters assim:

### Passo 1 — Inicialização

Escolhem-se `K` centróides iniciais:

\[
\mu_1,\mu_2,\ldots,\mu_K
\]

### Passo 2 — Atribuição

Para cada ponto `p_i`:

\[
label(i)=\arg\min_j\|p_i-\mu_j\|^2
\]

### Passo 3 — Recalculo

Para cada cluster `C_j`:

\[
\mu_j=\frac{1}{|C_j|}\sum_{p_i\in C_j}p_i
\]

### Passo 4 — Repetição

Repete-se a atribuição e o recalculo até atingir o critério escolhido para o processo, como convergência ou um número máximo de iterações.

No programa deste projeto, o critério usado é simplesmente um **número fixo de iterações (`IT`)**.

---

## 14. Relação direta entre matemática e programa

| Conceito matemático | Implementação no código |
|---|---|
| Ponto `p_i=(x_i,y_i)` | `px[i]`, `py[i]` |
| Número de pontos `N` | `N` |
| Número de clusters `K` | `K` |
| Centróide `mu_j` | `cx[j]`, `cy[j]` |
| Rótulo do ponto | `rotulo[i]` |
| Distância Euclidiana ao quadrado | `dx*dx + dy*dy` |
| Escolha do centróide mais próximo | `if (d < best)` |
| Soma das coordenadas de um cluster | `sx[j]`, `sy[j]` |
| Quantidade de pontos do cluster | `cnt[j]` |
| Novo centróide | `sx[j]/cnt[j]`, `sy[j]/cnt[j]` |
| Repetição do algoritmo | `for (int it = 0; it < IT; it++)` |
| Função objetivo SSE | Fundamenta o método, mas não é calculada explicitamente |
| Convergência | Não é testada; o programa usa `IT` fixo |

---

## 15. Checklist de conclusão da parte matemática

Ao terminar este documento, cada integrante deve conseguir explicar, sem depender do código linha por linha:

- para que serve o k-means;
- em que situações o agrupamento pode ser utilizado;
- o que é um ponto matematicamente;
- o que representa um cluster;
- o que é um centróide;
- como a distância Euclidiana ao quadrado é calculada;
- como um ponto é associado ao centróide mais próximo;
- como o novo centróide é calculado por média;
- qual é a função objetivo do k-means;
- por que a atribuição e o recálculo são repetidos;
- o que significa convergência;
- por que este programa usa um número fixo de iterações em vez de testar convergência.
