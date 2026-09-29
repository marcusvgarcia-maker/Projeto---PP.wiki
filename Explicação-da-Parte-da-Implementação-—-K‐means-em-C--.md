# Parte da Implementação — K-means em C++

## 1. Objetivo do estudo

Este documento explica como o algoritmo de k-means estudado na parte matemática foi transformado em um programa C++.

A meta não é decorar cada linha do código. A meta é conseguir explicar a **estrutura geral do programa**, identificar as principais variáveis e relacionar cada etapa da implementação com a etapa correspondente do algoritmo matemático.

---

## 2. Visão geral do programa

O programa executa, em ordem, as seguintes etapas:

1. lê `N`, `K` e `IT` da linha de comando;
2. cria `N` pontos bidimensionais;
3. gera as coordenadas desses pontos;
4. escolhe os primeiros `K` pontos como centróides iniciais;
5. cria um vetor para armazenar o cluster de cada ponto;
6. inicia a medição do tempo;
7. repete `IT` vezes:
   - atribui cada ponto ao centróide mais próximo;
   - recalcula os centróides;
8. termina a medição do tempo;
9. calcula um `checksum` a partir dos centróides finais;
10. imprime os parâmetros da execução, o `checksum` e o tempo.

A estrutura geral é, portanto:

```text
entradas
   ↓
geração dos pontos
   ↓
centróides iniciais
   ↓
[ atribuição → recalculo ] × IT
   ↓
centróides finais
   ↓
checksum + tempo
```

---

## 3. Bibliotecas utilizadas

O código inclui:

```cpp
#include <cstdio>
#include <cstdlib>
#include <vector>
#include <cstdint>
#include <cmath>
#include <ctime>
```

As principais funções de cada uma são:

- `<cstdio>`: fornece `printf` para saída formatada;
- `<cstdlib>`: fornece `atoi`, usada para converter argumentos de texto para `int`;
- `<vector>`: fornece `vector`, usado para armazenar os dados;
- `<cstdint>`: fornece tipos inteiros de tamanho conhecido, como `uint64_t`;
- `<cmath>`: biblioteca de operações matemáticas, embora o trecho apresentado não precise diretamente de funções como `sqrt`;
- `<ctime>`: fornece estruturas e funções de tempo usadas por `agora()`.

O comando:

```cpp
using namespace std;
```

permite usar nomes como `vector` sem escrever `std::vector`.

---

## 4. A função `agora()`

Antes do `main`, existe:

```cpp
static double agora() {
    timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);
    return t.tv_sec + t.tv_nsec * 1e-9;
}
```

Essa função obtém um valor de tempo usando um relógio monotônico.

O programa usa esse valor para medir a duração do algoritmo.

A ideia é:

```cpp
double t0 = agora();
```

marca o início, enquanto:

```cpp
double t1 = agora();
```

marca o final.

Depois:

```cpp
t1 - t0
```

representa aproximadamente quanto tempo a execução das etapas medidas levou.

O relógio é chamado de monotônico porque foi escolhido para medições de duração, sem depender de ajustes do relógio civil do sistema.

---

## 5. Entradas: `N`, `K` e `IT`

A função principal é declarada como:

```cpp
int main(int argc, char** argv)
```

Os argumentos da linha de comando são recebidos em `argc` e `argv`.

O código então define:

```cpp
int N = (argc > 1) ? atoi(argv[1]) : 1000000;
int K = (argc > 2) ? atoi(argv[2]) : 8;
int IT = (argc > 3) ? atoi(argv[3]) : 20;
```

### `N`

`N` é a quantidade de pontos.

Exemplo:

```text
N = 1000000
```

significa que serão trabalhados um milhão de pontos.

### `K`

`K` é a quantidade de clusters.

Exemplo:

```text
K = 8
```

significa que o algoritmo tentará dividir os pontos em oito grupos.

### `IT`

`IT` é o número de iterações do algoritmo de Lloyd realizadas pelo programa.

Exemplo:

```text
IT = 20
```

significa que serão executadas 20 repetições da sequência:

```text
atribuição → recalculo dos centroides
```

### Valores padrão

Caso os argumentos não sejam fornecidos, o programa usa:

```text
N = 1000000
K = 8
IT = 20
```

Por exemplo, o comentário do código usa:

```bash
./10_kmeans 1000000 8 20
```

---

## 6. Como os pontos são armazenados

O programa cria:

```cpp
vector<double> px(N), py(N);
```

Existem dois vetores porque cada ponto possui duas coordenadas.

Para o ponto `i`:

```text
x = px[i]
y = py[i]
```

Então podemos escrever matematicamente:

\[
p_i=(px[i],py[i])
\]

O tamanho dos dois vetores é `N`, portanto existem `N` pontos.

---

## 7. Como os pontos são gerados

O código inicia uma variável:

```cpp
uint64_t s = 2024ULL;
```

Depois, para cada ponto, atualiza `s` e extrai uma parte do valor para gerar `x` e `y`:

```cpp
for (int i = 0; i < N; i++) {
    s = s*6364136223846793005ULL + 1;
    px[i] = (double)((s >> 40) % 1000);

    s = s*6364136223846793005ULL + 1;
    py[i] = (double)((s >> 40) % 1000);
}
```

O mecanismo produz uma sequência determinística de valores a partir da semente `2024`.

Depois do deslocamento de bits e do resto por `1000`, os valores utilizados nas coordenadas ficam entre `0` e `999`.

Portanto, os pontos são gerados em uma região bidimensional equivalente a um quadrado de coordenadas:

\[
0 \le x \le 999
\]

\[
0 \le y \le 999
\]

### Por que isso é útil no projeto?

Como a geração começa sempre com a mesma semente, o mesmo conjunto de parâmetros tende a produzir a mesma sequência de pontos. Isso é útil para comparar execuções, principalmente quando o projeto depois medir desempenho de versões diferentes do programa.

---

## 8. Como os centróides iniciais são definidos

O programa cria:

```cpp
vector<double> cx(K), cy(K);
```

Depois:

```cpp
for (int j = 0; j < K; j++) {
    cx[j] = px[j];
    cy[j] = py[j];
}
```

Isso significa que o centróide inicial `j` recebe as coordenadas do ponto `j`.

Assim:

\[
\mu_j=p_j
\]

para os primeiros `K` pontos.

### Exemplo

Se os primeiros três pontos forem:

```text
p0 = (10, 10)
p1 = (20, 20)
p2 = (80, 10)
```

e `K = 3`, os centróides iniciais serão:

```text
c0 = (10, 10)
c1 = (20, 20)
c2 = (80, 10)
```

O programa não escolhe os centróides iniciais aleatoriamente nessa etapa; ele simplesmente utiliza os primeiros `K` pontos.

---

## 9. Vetor de rótulos

O programa cria:

```cpp
vector<int> rotulo(N, 0);
```

Esse vetor armazena o cluster ao qual cada ponto está associado.

Por exemplo:

```text
rotulo[0] = 2
```

significa que o ponto `0` foi associado ao cluster `2`.

Como existem `N` pontos, existem `N` posições no vetor.

---

## 10. Início da medição

Depois da preparação dos dados, o programa executa:

```cpp
double t0 = agora();
```

A medição começa justamente antes do laço principal do k-means.

Isso significa que o tempo medido corresponde às `IT` iterações de atribuição e recalculo, além das operações de controle envolvidas nesse trecho.

A geração dos pontos e a inicialização dos centróides acontecem antes de `t0`, portanto não entram nessa medição principal.

---

## 11. Laço principal

A estrutura central é:

```cpp
for (int it = 0; it < IT; it++) {
    // fase 1 — atribuicao
    ...

    // fase 2 — recalculo dos centroides (reducao)
    ...
}
```

A variável `it` controla qual iteração está sendo executada.

Para `IT = 20`, o bloco é executado 20 vezes.

A cada repetição existem duas fases.

---

## 12. Fase 1 — atribuição dos pontos

O código começa com:

```cpp
for (int i = 0; i < N; i++) {
    double best = 1e18;
    int bj = 0;
```

Para cada ponto `i`:

- `best` guarda a menor distância encontrada até o momento;
- `bj` guarda o índice do centróide correspondente.

A inicialização `1e18` funciona como um valor muito grande para que a primeira distância calculada seja menor na prática.

Depois, o programa percorre todos os clusters:

```cpp
for (int j = 0; j < K; j++) {
```

---

## 13. Cálculo da distância no código

Dentro do laço:

```cpp
double dx = px[i]-cx[j], dy = py[i]-cy[j];
double d = dx*dx + dy*dy;
```

Isso implementa:

\[
d^2=(x_i-c_{xj})^2+(y_i-c_{yj})^2
\]

É a distância Euclidiana ao quadrado entre o ponto `i` e o centróide `j`.

O código não calcula `sqrt(d)` porque isso não é necessário para saber qual centróide está mais próximo.

---

## 14. Escolha do centróide mais próximo

O programa usa:

```cpp
if (d < best) {
    best = d;
    bj = j;
}
```

Se a nova distância for menor do que a melhor distância encontrada até agora:

- `best` recebe essa nova distância;
- `bj` recebe o índice do cluster correspondente.

Depois que todos os `K` centróides foram testados:

```cpp
rotulo[i] = bj;
```

O ponto `i` fica associado ao centróide mais próximo.

Essa parte corresponde diretamente à fórmula matemática:

\[
label(i)=\arg\min_j\|p_i-\mu_j\|^2
\]

---

## 15. Fase 2 — recalculo dos centróides

Depois que todos os pontos receberam um rótulo, o programa precisa encontrar os novos centróides.

Ele cria três vetores:

```cpp
vector<double> sx(K, 0), sy(K, 0);
vector<long> cnt(K, 0);
```

Eles representam:

- `sx[j]`: soma das coordenadas `x` dos pontos do cluster `j`;
- `sy[j]`: soma das coordenadas `y` dos pontos do cluster `j`;
- `cnt[j]`: quantidade de pontos do cluster `j`.

Todos começam em zero porque a soma começa vazia a cada iteração.

---

## 16. Acúmulo das coordenadas

O código percorre novamente todos os pontos:

```cpp
for (int i = 0; i < N; i++) {
    int j = rotulo[i];
    sx[j] += px[i];
    sy[j] += py[i];
    cnt[j]++;
}
```

Para cada ponto `i`, primeiro é obtido seu cluster:

```cpp
int j = rotulo[i];
```

Depois suas coordenadas são adicionadas às somas daquele cluster:

```cpp
sx[j] += px[i];
sy[j] += py[i];
```

E a quantidade de pontos é incrementada:

```cpp
cnt[j]++;
```

Essa é a etapa equivalente à acumulação necessária para calcular a média.

---

## 17. Atualização dos centróides

Depois das somas, o código faz:

```cpp
for (int j = 0; j < K; j++)
    if (cnt[j]) {
        cx[j] = sx[j]/cnt[j];
        cy[j] = sy[j]/cnt[j];
    }
```

Para cada cluster, o novo centróide é calculado pela média:

\[
cx[j]=\frac{sx[j]}{cnt[j]}
\]

\[
cy[j]=\frac{sy[j]}{cnt[j]}
\]

Isso corresponde diretamente ao centróide matemático.

---

## 18. O que acontece quando um cluster fica vazio?

A condição:

```cpp
if (cnt[j])
```

verifica se o cluster recebeu pelo menos um ponto.

Se `cnt[j] == 0`, a divisão não é realizada.

Nesse caso, o código deixa `cx[j]` e `cy[j]` com os valores que já tinham.

Portanto, a estratégia deste programa para um cluster vazio é:

```text
não atualizar o centróide
```

Em outras implementações de k-means, podem existir outras estratégias, como escolher um novo ponto para representar o cluster vazio. Esse programa não faz isso.

---

## 19. Fim da medição

Depois que todas as `IT` iterações terminam:

```cpp
double t1 = agora();
```

A diferença:

```cpp
t1 - t0
```

representa o tempo medido para o trecho principal do algoritmo.

---

## 20. Como o resultado final é calculado

Depois do k-means, o código calcula:

```cpp
double soma = 0;
for (int j = 0; j < K; j++)
    soma += cx[j] + cy[j];
```

Essa variável `soma` é a soma das coordenadas `x` e `y` de todos os centróides finais:

\[
soma=\sum_{j=1}^{K}(c_{xj}+c_{yj})
\]

O valor é então impresso como parte da saída:

```cpp
printf(
    "N=%d K=%d it=%d  checksum=%.4f  tempo=%.6f s\\n",
    N, K, IT, soma, t1 - t0
);
```

---

## 21. Para que serve o `checksum`?

O `checksum` é uma forma compacta de resumir parte do estado final do programa.

Neste código, ele é calculado como:

\[
checksum=\sum_j(cx[j]+cy[j])
\]

Ele **não é uma métrica de qualidade do agrupamento**.

Também não é a função objetivo SSE do k-means.

Sua principal utilidade no contexto de um programa que está sendo estudado ou otimizado é ajudar a verificar se diferentes versões produziram um resultado final compatível. Por exemplo, depois de uma futura paralelização, o grupo poderá comparar o `checksum` de uma execução com o da versão de referência.

### Limitação importante

Como é apenas uma soma, diferentes conjuntos de centróides poderiam, em princípio, produzir o mesmo `checksum`. Portanto, ele não prova sozinho que todos os dados intermediários ou todos os centróides são idênticos.

Ele funciona como um **indicador compacto de consistência**, não como uma prova completa de igualdade.

---

## 22. O que o programa não calcula explicitamente?

É importante conhecer essa distinção para não confundir a teoria com a implementação concreta.

O código não calcula explicitamente:

- a função objetivo SSE `J`;
- uma tolerância de convergência;
- a quantidade de mudanças nos rótulos entre iterações;
- a distância média dos pontos aos centróides;
- uma avaliação formal da qualidade final do agrupamento.

Ele realiza as operações centrais do algoritmo de Lloyd e repete essas operações `IT` vezes.

---

## 23. Convergência: teoria x implementação

Na teoria, pode-se interromper o algoritmo quando ele converge.

No código, isso não acontece.

O laço é:

```cpp
for (int it = 0; it < IT; it++)
```

Portanto, o programa sempre executa exatamente `IT` iterações.

Consequentemente:

```text
IT é um limite fixado pelo usuário/execução
```

e não um teste automático de convergência.

Essa decisão é particularmente útil para um programa de referência de desempenho, porque todas as execuções podem realizar o mesmo número de iterações.

---

## 24. Relação entre as duas fases e a matemática

| Matemática | Código |
|---|---|
| conjunto de `N` pontos | `px`, `py` |
| `K` clusters | `K` |
| centróides `mu_j` | `cx`, `cy` |
| distância ao quadrado | `dx*dx + dy*dy` |
| escolha do menor valor | `if (d < best)` |
| rótulo de um ponto | `rotulo[i]` |
| soma das coordenadas | `sx`, `sy` |
| tamanho de um cluster | `cnt` |
| média das coordenadas | `sx[j]/cnt[j]`, `sy[j]/cnt[j]` |
| repetição de Lloyd | laço `it` |
| função objetivo SSE | não calculada explicitamente |
| convergência | não testada |
| resumo do resultado | `checksum` |

---

## 25. Estrutura completa do programa em pseudocódigo

Uma forma de explicar o programa sem seguir linha por linha é:

```text
receber N, K e IT

criar N pontos
para cada ponto:
    gerar x
    gerar y

criar K centróides
para cada centróide:
    copiar as coordenadas de um dos primeiros K pontos

criar um rótulo para cada ponto

iniciar cronômetro

repetir IT vezes:

    para cada ponto:
        calcular a distância até cada centróide
        escolher o centróide mais próximo
        guardar o índice escolhido em rotulo

    zerar somas e contadores

    para cada ponto:
        descobrir seu cluster usando rotulo
        adicionar x à soma do cluster
        adicionar y à soma do cluster
        incrementar o contador do cluster

    para cada cluster:
        se ele tiver pontos:
            calcular a média de x
            calcular a média de y
            atualizar o centróide

parar cronômetro

calcular checksum a partir dos centróides finais

imprimir N, K, IT, checksum e tempo
```

---

## 26. Exemplo de uma iteração

Suponha que existam três pontos:

```text
p0 = (10, 10)
p1 = (20, 20)
p2 = (80, 10)
```

e dois centróides:

```text
c0 = (10, 10)
c1 = (80, 10)
```

### Atribuição

Para `p1 = (20,20)`:

Distância quadrática até `c0`:

\[
(20-10)^2+(20-10)^2=100+100=200
\]

Distância quadrática até `c1`:

\[
(20-80)^2+(20-10)^2=3600+100=3700
\]

Logo, `p1` é associado ao cluster `0`.

Supondo que os demais pontos estejam obviamente próximos dos respectivos centróides, podemos obter:

```text
cluster 0: p0, p1
cluster 1: p2
```

### Recalculo

Para o cluster 0:

\[
cx_0=\frac{10+20}{2}=15
\]

\[
cy_0=\frac{10+20}{2}=15
\]

Novo centróide:

```text
c0 = (15, 15)
```

O algoritmo então utilizaria esses novos centróides na próxima iteração.

---

## 27. Aspecto importante para o projeto de Programação Paralela

O comentário inicial do código destaca:

```text
fases paralelas alternadas — atribuicao (paralela)
e recalculo dos centroides (reducao) — com sincronizacao global a cada passo.
```

Isso revela por que esse baseline é interessante para uma disciplina de Programação Paralela.

A fase de **atribuição** percorre muitos pontos e, para cada ponto, compara `K` centróides. Cada ponto pode ser processado separadamente nessa etapa, tornando-a naturalmente candidata à paralelização.

A fase de **recalculo** precisa combinar informações de vários pontos para obter somas e contagens por cluster. Isso possui característica de **redução**.

Além disso, os novos centróides precisam estar prontos antes da próxima fase de atribuição. Isso cria uma dependência entre as fases e exige uma sincronização lógica entre elas.

---

## 28. Visão de custo computacional

Na fase de atribuição, para cada um dos `N` pontos o programa percorre `K` clusters. Portanto, essa fase realiza aproximadamente:

\[
O(NK)
\]

operações por iteração.

A fase de recalculo percorre novamente os `N` pontos e depois os `K` clusters, ficando aproximadamente em:

\[
O(N+K)
\]

por iteração.

Como existem `IT` iterações, o custo total pode ser representado de forma aproximada por:

\[
O(IT\cdot(NK+N+K))
\]

Quando `N` é muito maior que `K`, a parcela `NK` tende a dominar.

Essa é uma das razões pelas quais a fase de atribuição é importante para o estudo de paralelização.

---

## 29. Uso de memória

Os principais vetores têm tamanhos proporcionais a `N` ou `K`:

- `px`: `N` valores;
- `py`: `N` valores;
- `rotulo`: `N` valores;
- `cx`: `K` valores;
- `cy`: `K` valores;
- `sx`: `K` valores;
- `sy`: `K` valores;
- `cnt`: `K` valores.

Assim, o uso de memória é aproximadamente:

\[
O(N+K)
\]

Como normalmente `N >> K`, os vetores relacionados aos pontos são a parte mais significativa do uso de memória.

---

## 30. Checklist de conclusão da implementação

Cada integrante deve conseguir explicar, sem depender de uma leitura linha por linha:

- o que são `N`, `K` e `IT`;
- como os pontos `px[i], py[i]` são gerados;
- por que a mesma semente torna a geração determinística;
- como os primeiros `K` pontos viram centróides iniciais;
- para que serve `rotulo`;
- o que acontece na fase de atribuição;
- o que acontece na fase de recalculo;
- para que servem `sx`, `sy` e `cnt`;
- o que acontece quando um cluster fica vazio;
- como o programa calcula o resultado final que será impresso;
- o que é o `checksum` e o que ele não representa;
- que `IT` controla um número fixo de iterações;
- que o programa não testa convergência explicitamente;
- como as duas fases do código correspondem às duas etapas matemáticas do k-means.

---

## 31. Explicação curta para apresentação

Uma explicação oral possível, sem entrar em cada linha, é:

> O programa implementa o algoritmo de Lloyd para k-means em duas dimensões. Primeiro, ele recebe a quantidade de pontos, a quantidade de clusters e o número de iterações. Depois gera os pontos de forma determinística e usa os primeiros `K` pontos como centróides iniciais. Em cada iteração, primeiro associa cada ponto ao centróide mais próximo usando a distância Euclidiana ao quadrado. Depois recalcula cada centróide fazendo a média das coordenadas dos pontos que foram associados a ele. O processo se repete `IT` vezes. No final, o programa calcula um checksum a partir das coordenadas dos centróides finais e imprime esse valor junto com o tempo de execução. O checksum serve como uma verificação compacta do resultado e não como uma medida da qualidade do agrupamento.
