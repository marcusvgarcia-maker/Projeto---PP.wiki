# Explicação do Código: Agrupamento por K-Médias (10_kmeans.cpp)

Este documento foi criado para ajudar estudantes iniciantes a entenderem como o código `10_kmeans.cpp` funciona. Ele usa o algoritmo K-Means (especificamente a versão conhecida como algoritmo de Lloyd) para encontrar grupos (clusters) em um conjunto de pontos bidimensionais.

O código fornecido é um "baseline sequencial", o que significa que é a versão base e mais simples, rodando em um único núcleo do processador, servindo de referência para futuras versões paralelas mais rápidas.

Abaixo, detalhamos as seis partes principais do código.

---

## 1. Identificando as entradas N, K e IT

Logo no início da função `main`, o programa precisa saber três coisas importantes para funcionar:

*   **N**: Quantos pontos de dados vamos criar?
*   **K**: Em quantos grupos (clusters) queremos dividir esses pontos?
*   **IT**: Quantas vezes o algoritmo vai repetir o processo de ajuste (iterações)?

O código tenta ler essas informações direto da linha de comando, através dos argumentos `argc` e `argv`.

```cpp
int N = (argc > 1) ? atoi(argv[1]) : 1000000;
int K = (argc > 2) ? atoi(argv[2]) : 8;
int IT = (argc > 3) ? atoi(argv[3]) : 20;
```

**Como funciona:**
O operador `? :` (operador ternário) verifica se o usuário digitou algum número ao executar o programa.
*   Se o usuário digitou o primeiro número (`argc > 1`), `N` recebe esse valor (convertido de texto para número pela função `atoi`). Se não digitou, assume o valor padrão de **1.000.000** de pontos.
*   O mesmo vale para `K` (padrão de **8** clusters) e `IT` (padrão de **20** iterações).

---

## 2. Como os pontos são gerados (O Gerador Congruente Linear)

Em vez de ler um arquivo enorme com milhões de coordenadas (o que deixaria o teste de velocidade muito lento por causa do disco), o código gera as posições $X$ (`px`) e $Y$ (`py`) de todos os pontos usando uma fórmula matemática rápida.

```cpp
uint64_t s = 2024ULL;
for (int i = 0; i < N; i++) {
    s = s*6364136223846793005ULL + 1; px[i] = (double)((s >> 40) % 1000);
    s = s*6364136223846793005ULL + 1; py[i] = (double)((s >> 40) % 1000);
}
```

**O que está acontecendo aqui detalhadamente:**
Isso é um **Gerador Congruente Linear (LCG - Linear Congruential Generator)**, um algoritmo clássico para criar números "pseudoaleatórios".
1.  **A Semente (`s`):** Começamos com um valor inicial fixo `s = 2024ULL`. Isso é crucial! Como a semente é sempre a mesma, os pontos gerados serão *sempre os mesmos* toda vez que você rodar o programa. Isso é ótimo para testar se as otimizações no código não mudaram o resultado.
2.  **O multiplicador mágico:** A fórmula é sempre do tipo: `novo_valor = (valor_antigo * multiplicador + incremento)`. O número gigante `6364136223846793005` é um multiplicador famoso usado em geradores de números aleatórios para embaralhar os bits de forma muito eficiente.
3.  **Extraindo a coordenada:** Após bagunçar os bits de `s`, pegamos o resultado e deslocamos 40 bits para a direita (`s >> 40`). Isso descarta os bits menos importantes (que costumam ter menos aleatoriedade em um LCG) e pega apenas os bits mais "misturados".
4.  **Limitando o espaço (`% 1000`):** Finalmente, usamos o módulo 1000. Isso garante que as posições X e Y dos nossos pontos ficarão sempre entre $0$ e $999$ no nosso "mapa".

---

## 3. Definição dos Centroides Iniciais

O K-Means precisa de um ponto de partida. Ele precisa colocar os primeiros centros dos clusters em algum lugar antes de começar a ajustá-los.

```cpp
vector<double> cx(K), cy(K);
for (int j = 0; j < K; j++) { cx[j] = px[j]; cy[j] = py[j]; }  // centroides iniciais
```

**Como funciona:**
A estratégia escolhida aqui é a mais simples (e "ingênua") possível. O código simplesmente pega os primeiros `K` pontos que acabaram de ser gerados no passo anterior e diz: "Vocês serão os centros iniciais dos meus grupos".
Os vetores `cx` (centros X) e `cy` (centros Y) recebem as coordenadas dos pontos `px[0]` a `px[K-1]` e `py[0]` a `py[K-1]`.

---

## 4. A Estrutura Geral do Algoritmo

O coração do algoritmo de Lloyd (o K-Means clássico) é um grande laço de repetição (`for (int it = 0; it < IT; it++)`) que roda as duas fases abaixo até o limite de iterações (`IT`).

### Fase 1: Atribuição
O objetivo aqui é olhar para cada ponto e decidir a qual grupo ele pertence, baseado no centroide mais próximo.

```cpp
// fase 1 — atribuicao
for (int i = 0; i < N; i++) {
    double best = 1e18; int bj = 0;
    for (int j = 0; j < K; j++) {
        double dx = px[i]-cx[j], dy = py[i]-cy[j];
        double d = dx*dx + dy*dy;
        if (d < best) { best = d; bj = j; }
    }
    rotulo[i] = bj;
}
```
**O que acontece:**
1.  Para **cada um** dos milhões de pontos `i`, o código calcula a distância até **todos** os `K` centroides `j`.
2.  A distância `d` não tira raiz quadrada (`sqrt`) para economizar tempo de CPU. Usa-se apenas o Teorema de Pitágoras simplificado: $d = \Delta x^2 + \Delta y^2$. Como queremos apenas saber qual distância é *menor*, a raiz não faz falta.
3.  O programa descobre qual centroide `j` teve o menor valor de `d` e anota isso na variável `bj` (best j).
4.  O ponto `i` ganha uma "etiqueta" (o `rotulo[i]`) informando a qual grupo ele agora pertence.

### Fase 2: Recálculo dos Centroides (Redução)
Agora que todos os pontos já têm suas etiquetas, os centroides ficaram "desatualizados". Eles precisam se mover para o verdadeiro meio (a média) dos pontos que os adotaram.

```cpp
// fase 2 — recalculo dos centroides (reducao)
vector<double> sx(K, 0), sy(K, 0); vector<long> cnt(K, 0);
for (int i = 0; i < N; i++) { int j = rotulo[i]; sx[j]+=px[i]; sy[j]+=py[i]; cnt[j]++; }
for (int j = 0; j < K; j++) if (cnt[j]) { cx[j]=sx[j]/cnt[j]; cy[j]=sy[j]/cnt[j]; }
```
**O que acontece:**
1.  **Acumulando as somas:** O programa passa por todos os pontos de novo. Ele olha o rótulo `j` do ponto `i` e soma a coordenada `px[i]` no balde de somas `sx[j]`, e a `py[i]` no balde `sy[j]`. Além disso, anota no balde `cnt[j]` que mais um ponto entrou nesse grupo.
2.  **Calculando a média:** Depois de somar tudo, para cada cluster `j`, ele divide a soma total de posições pelo número de pontos (`cnt[j]`). Essa é a fórmula matemática simples da média, que revela a nova posição dos centroides `cx` e `cy`.

---

## 5. Como o resultado final é calculado

Depois que as `IT` iterações terminam, o código para o cronômetro (`t1 = agora()`) e calcula o resultado final.

```cpp
double t1 = agora();

double soma = 0;
for (int j = 0; j < K; j++) soma += cx[j] + cy[j];
printf("N=%d K=%d it=%d  checksum=%.4f  tempo=%.6f s\n", N, K, IT, soma, t1 - t0);
```

Em vez de imprimir a localização exata de todos os centroides finais, o código simplesmente soma todas as coordenadas X e Y de todos os `K` centroides finais em uma única variável chamada `soma`.
Por fim, o `printf` exibe na tela quantos pontos foram processados, quantos clusters, quantas iterações, o valor da nossa "soma" e quanto tempo levou entre a linha `double t0 = agora();` e `double t1 = agora();`.

---

## 6. A finalidade do Checksum

Você deve ter notado no `printf` acima que a variável `soma` foi chamada de `checksum`. Qual o propósito disso?

Em computação de alto desempenho (como na disciplina sugerida no cabeçalho, onde vocês provavelmente vão paralelizar esse código), **você precisa ter certeza de que o seu código super-rápido paralelo não está quebrando a matemática no processo.**

1.  Se você imprimir a posição de 1 milhão de pontos, é impossível validar.
2.  Se você imprimir as 8 coordenadas finais X e Y, ainda é muito texto para checar rápido.
3.  **O Checksum resolve isso:** A `soma` acumula toda a informação da posição final dos clusters em **um único número** (ex: `checksum=2458.1234`).

A finalidade do checksum é a **validação**. Quando você modificar esse programa no futuro para usar threads ou programação paralela, você rodará a versão nova. Se ela cuspir um checksum diferente de `2458.1234` (por exemplo), você saberá imediatamente que os seus threads atrapalharam uns aos outros e causaram erros de cálculo (conhecidos como condições de corrida), e seu agrupamento K-Means está quebrado, mesmo que tenha sido executado muito rápido.