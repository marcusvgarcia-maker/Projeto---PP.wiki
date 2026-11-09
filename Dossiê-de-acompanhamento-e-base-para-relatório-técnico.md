**Disciplina:** Programação Paralela (CCO085) · IESB · 2026/2  
**Professor:** Rodrigo Gonçalves Pinto (identificação apresentada no cabeçalho do código de referência; o documento de orientações assina como Prof. Rodrigo Gonçalves)  
**Problema atribuído:** nº 10 — Agrupamento por k-médias  
**Atualização:** 09/11/2026  
**Integrantes e atribuições:** *preencher em `AUTORES.md`*  
**Situação geral:** baseline funcional e medições sequenciais iniciais concluídas; versões OpenMP, MPI e análise experimental comparativa ainda pendentes.

> **Finalidade deste arquivo:** permitir que qualquer integrante retome o trabalho, saiba o que já foi testado, confira os números registrados e encontre as próximas tarefas. Este é um documento de trabalho, **não** um relatório final concluído nem uma comprovação de requisitos ainda pendentes.

## 1. Requisitos oficiais e entregas

**Objetivo:** partir do código sequencial **fornecido pelo professor**, construir versões em OpenMP (memória compartilhada) e MPI (memória distribuída), demonstrar correção, medir ganhos e explicar limitações de desempenho. Não alterar a lógica de cálculo ou as entradas definidas pelo baseline.

| Item | Requisito do enunciado | Situação |
|---|---|---|
| Marco 1 — 10/09/2026 | PDF de até 6 páginas **e código**: identificação, análise sequencial, perfilamento, três tamanhos de entrada, fração paralelizável/Amdahl e plano OpenMP/MPI | O enunciado exige; **entrega passada não confirmada** nesta conversa |
| Marco 2 — 12/11/2026 | Versões OpenMP e MPI, validação de corretude, curvas de speedup, gráficos de tempo/eficiência, escalabilidade forte e fraca, discussão crítica | **Pendente** |
| Repositório | Diretórios separados para sequencial/OpenMP/MPI; Makefile; script que gere CSV; README; gráficos; `AUTORES.md`; histórico de commits distribuído | **Parcialmente preparado**; repositório completo não verificado |
| Apresentação | 19 ou 26/11/2026; ~9 minutos de demonstração e ~9 de arguição individual cruzada | **Pendente** |

**Relatório final?** O texto do enunciado **exige PDF de até seis páginas no Marco 1**, mas **não explicita um novo PDF ou relatório final separado para o Marco 2**. O Marco 2 requer análise experimental, gráficos e documentação no repositório. Um relatório técnico final adicional pode ser útil, mas deve ser tratado como **opcional até confirmação do professor**.

**Pesos informados:** Marco 1 vale 2,0 pontos da A1; na A2, artefato do grupo vale 4,0 e seminário/arguição valem 6,0. A arguição é cruzada: qualquer estudante pode ser questionado sobre a frente de outro integrante.

## 2. Algoritmo sequencial recebido

Arquivo de referência: `10_kmeans.cpp` — **Baseline 10: K-means (algoritmo de Lloyd)**, em C++.

### 2.1 Entradas e saídas

| Parâmetro | Significado | Padrão |
|---|---|---:|
| `N` | Número de pontos bidimensionais | 1.000.000 |
| `K` | Número de clusters/centroides | 8 |
| `IT` | Número **fixo** de iterações | 20 |

Compilação original (Linux): `g++ -O2 -o 10_kmeans 10_kmeans.cpp`  
Execução padrão: `./10_kmeans 1000000 8 20`  
Saída: `N=... K=... it=... checksum=... tempo=... s`.

### 2.2 Passos da implementação

1. Gerar `N` pontos com coordenadas `px` e `py`, de forma determinística, a partir da semente fixa `2024ULL` e de um gerador congruencial; as coordenadas geradas estão entre 0 e 999.
2. Inicializar cada centroide com as coordenadas de um dos `K` primeiros pontos.
3. **Atribuição:** para cada ponto, calcular sua distância euclidiana **ao quadrado** até cada centroide e atribuir o rótulo do centroide mais próximo (`rotulo[i]`). Em empate, o uso de `<` preserva o primeiro centroide encontrado.
4. **Recálculo:** acumular somas `sx`, `sy` e contagens `cnt` por cluster; dividir as somas pelas contagens para atualizar os centroides. Um cluster vazio conserva o centroide anterior.
5. Repetir as fases 3 e 4 por `IT` iterações, sem critério de parada por convergência.
6. Calcular o **checksum** `sum_j(cx[j] + cy[j])`, impresso com quatro casas decimais; imprimir também o tempo da parte iterativa.

**Janela de tempo:** `t0 = agora()` é tomado **após** a geração dos pontos e a inicialização dos centroides; `t1 = agora()` ocorre **após** as `IT` iterações. A geração dos dados, o cálculo final do checksum e a impressão **não** entram no tempo principal indicado pelo baseline.

### 2.3 Complexidade e memória

- Geração inicial dos pontos: **O(N)**; escolha dos centroides iniciais: **O(K)**.
- Atribuição, por iteração: **O(NK)**.
- Acumulação das somas/contagens: **O(N)**; atualização dos centroides: **O(K)**.
- Laço iterativo completo: **O(IT · (NK + N + K))**; no cenário usual `N ≥ K ≥ 1`, simplifica-se para **O(IT · N · K)**.
- Memória adicional usada pela implementação: **O(N + K)** para coordenadas, rótulos, centroides e vetores temporários, desprezando pequenos metadados.

### 2.4 Riscos de corretude ao paralelizar

- A atribuição é independente **dentro de uma iteração**, desde que todos usem os mesmos centroides dessa iteração.
- O recálculo exige combinar somas e contagens sem condições de corrida; a ordem das operações de ponto flutuante pode alterar alguns dígitos.
- A atualização global dos centroides deve terminar **antes** da atribuição da iteração seguinte.
- O checksum com quatro casas é um indício de correção, **não uma prova completa**: na validação, comparar também centroides/rótulos ou implementar uma verificação mais abrangente, sem mudar o algoritmo de referência.
- O enunciado exige preservar o resultado do baseline; documentar diferenças numéricas caso apareçam, em vez de afirmar igualdade indevidamente.

## 3. Ambiente de desenvolvimento observado

| Elemento | Informação observada |
|---|---|
| Editor | Visual Studio Code no Windows |
| Windows / compilação inicial | Terminal MinGW64; `g++` GCC 16.2.0 |
| Linux | Ubuntu no **WSL2**, confirmado por `wsl --list --verbose` |
| Compilador Linux | `g++` (Ubuntu 15.2.0-16ubuntu1) 15.2.0 |
| Interface de compilação MPI | `mpic++` disponível, reportando GCC 15.2.0 |
| MPI | OpenMPI instalado; teste de processos bem-sucedido com `--oversubscribe` |
| Recursos visíveis ao processo | `nproc` devolveu **4**; isso não identifica, por si só, o número de núcleos físicos |
| Local de trabalho observado | `/mnt/c/Users/Thinkpad/Documents/Programas (criacao)/ProgParal/~pp-kmeans` (volume do Windows acessado pelo WSL) |
| Especificações detalhadas do hardware | **Não informadas** (CPU, RAM, política de energia, versão do Ubuntu etc.) |

**Observação MPI:** `mpirun --version` falhou por não encontrar arquivos de ajuda do PMIx/PRRTE. `mpirun -np 4 /bin/echo MPI_OK` também falhou, com referência a `prte-rmaps-base:alloc-error`; entretanto, `mpirun --oversubscribe -np 4 /bin/echo MPI_OK` exibiu **quatro** linhas `MPI_OK`. Portanto, o **teste básico de lançamento de processos funcionou**, mas ainda é necessário esclarecer a disponibilidade/configuração de slots antes dos benchmarks de MPI. **Não usar oversubscription como pressuposto de desempenho representativo.**

## 4. Execuções já confirmadas

| Ambiente / execução | Entrada `(N, K, IT)` | Checksum | Tempo informado |
|---|---|---:|---:|
| MinGW64 / Windows | `(10000, 8, 20)` | 8181.6228 | 0,005548 s |
| MinGW64 / Windows | `(1000000, 8, 20)` | 8109.0037 | 0,479303 s |
| G++ / Linux WSL2 | `(1000000, 8, 20)` | 8109.0037 | 0,420759 s |
| Código com instrumentação de perfilamento | `(1000000, 8, 20)` | 8109.0037 | 0,348253 s |

**Cuidado:** são execuções isoladas, em momentos/condições possivelmente distintos. Não devem ser usadas para concluir que Windows ou Linux é mais rápido.

## 5. Perfilamento inicial: regiões de maior custo

Para medir as fases, foi criada uma cópia do código em **pasta separada**, mantendo o nome original do arquivo. Foram acrescentadas chamadas a `agora()` na atribuição e no recálculo, preservando os cálculos do algoritmo.

**Condição testada:** `N=1.000.000`, `K=8`, `IT=20`.

| Região | Tempo medido | Parcela do tempo total |
|---|---:|---:|
| Atribuição dos pontos aos centroides | 0,304297 s | **87,38%** |
| Recálculo dos centroides (somas, contagens, atualização) | 0,043902 s | **12,61%** |
| Total da região iterativa | 0,348253 s | 100% |

**Leitura:** o principal **hotspot** observado foi a atribuição, como esperado por seu custo `O(NK)`. A soma das porcentagens difere levemente de 100% por overhead de instrumentação e arredondamento. **Essa análise ainda é preliminar**: foi registrada uma execução instrumentada, não uma campanha de perfilamento repetida.

## 6. Medições repetidas do baseline original

**Protocolo utilizado e observado:** script `medir_baseline.sh`; compilar com `g++ -O2`; fixar `K=8`, `IT=20`; usar três valores de `N`; para cada valor, fazer **uma execução de aquecimento descartada** e **cinco execuções medidas**. O script informou a criação de `baseline.csv`, com campos previstos `N,K,IT,repeticao,checksum,tempo_s`. O conteúdo completo do CSV **não foi anexado**, mas os tempos abaixo foram copiados da saída do terminal.

### 6.1 Tempos brutos registrados

| N | Rep. 1 (s) | Rep. 2 (s) | Rep. 3 (s) | Rep. 4 (s) | Rep. 5 (s) |
|---:|---:|---:|---:|---:|---:|
| 100.000 | 0,041099 | 0,041063 | 0,037918 | 0,040211 | 0,039498 |
| 1.000.000 | 0,434607 | 0,384654 | 0,468437 | 0,354803 | 0,369296 |
| 5.000.000 | 2,018745 | 2,018480 | 2,136467 | 2,117201 | 2,669691 |

### 6.2 Resumo estatístico calculado a partir das 15 medições

| N | Média (s) | Mediana (s) | Mínimo (s) | Máximo (s) | Desvio-padrão amostral (s) | CV |
|---:|---:|---:|---:|---:|---:|---:|
| 100.000 | **0,039958** | 0,040211 | 0,037918 | 0,041099 | 0,001319 | 3,30% |
| 1.000.000 | **0,402359** | 0,384654 | 0,354803 | 0,468437 | 0,047630 | 11,84% |
| 5.000.000 | **2,192117** | 2,117201 | 2,018480 | 2,669691 | 0,272486 | 12,43% |

**Interpretação provisória:** aumentar `N` de 100 mil para 1 milhão (10 vezes) elevou a **média** de tempo cerca de **10,07 vezes**. De 1 milhão para 5 milhões (5 vezes), a média aumentou cerca de **5,45 vezes**. Há variação perceptível nas séries maiores, especialmente na quinta execução de `N=5.000.000`. Não inferir a causa sem controlar CPU, carga do sistema, energia e condições do WSL.

**Limitações registradas:** apenas cinco repetições por entrada; detalhes do hardware não coletados; resultados atuais medidos com arquivos sob `/mnt/c`; não há medições paralelas para comparação; não foi feita análise estatística adicional além das estatísticas descritivas.

## 7. Lei de Amdahl — estimativa preliminar, não conclusão

A Lei de Amdahl para `P` unidades de execução e fração paralelizável `f` é:

`S(P) = 1 / ((1 - f) + f / P)`.

Se **somente a fase de atribuição** for considerada paralelizável e adotarmos provisoriamente `f = 0,8738` da medição instrumentada, então:

- `S(4) ≈ 2,90` (limite ideal hipotético para quatro unidades sob essa hipótese);
- `S(∞) ≈ 7,92` (limite assintótico da mesma hipótese).

**Atenção:** esses números **não** representam o limite verdadeiro da implementação planejada. O recálculo **também pode ser paralelizado**, e haverá sincronização, redução, comunicação e custos de gerenciamento. A estimativa definitiva deve explicitar **quais trechos foram realmente paralelizados** e ser confrontada com os speedups medidos. O ponto de perfilamento atual serve como aproximação inicial.

## 8. Estratégia de paralelização a implementar

### 8.1 OpenMP — memória compartilhada

- Paralelizar a atribuição dos pontos a partir de um mesmo conjunto de centroides (`parallel for`, possivelmente `schedule(static)` como ponto de partida).
- Para o recálculo, evitar atualizações concorrentes inseguras de `sx`, `sy` e `cnt`; avaliar acumuladores privados por thread e combinação posterior, ou redução adequada, justificando a escolha frente a `atomic`/`critical`.
- Manter a barreira lógica entre recálculo e próxima atribuição.
- Validar saídas para 1, 2 e 4 threads; só testar 8 se houver justificativa/recursos e registrar oversubscription.
- Medir tempo, speedup e eficiência, preferencialmente usando o mesmo protocolo sequencial.

### 8.2 MPI — memória distribuída

- Dividir os pontos entre processos sem perder nenhum ponto (considerar `N` não divisível pelo número de processos).
- Cada processo atribui seus pontos e acumula somas/contagens locais.
- Combinar resultados mediante **pelo menos uma operação coletiva** (`MPI_Allreduce` é uma alternativa a avaliar); garantir que todos tenham os centroides necessários à iteração seguinte.
- Validar resultados para 1, 2 e 4 processos, com cautela quanto aos slots informados pelo OpenMPI.
- Medir separadamente, quando possível, custo computacional e comunicação/sincronização.

**Essas estratégias são um plano técnico, não implementações já concluídas.**

## 9. Protocolo e análises ainda necessários

1. Confirmar CPU, RAM, versão do Ubuntu, número de unidades de processamento e configuração de slots MPI; preferir ambiente de benchmark estável e próximo ao Linux do laboratório.
2. Congelar um baseline de referência (código original, parâmetros, flags de compilação e hashes/commits).
3. Manter aquecimento e repetições para OpenMP/MPI; registrar tempo de execução, checksum, configuração de threads/processos, tamanho da entrada e data/ambiente em CSV.
4. Calcular **speedup** `S(P) = T_seq / T_par(P)` e **eficiência** `E(P) = S(P) / P`.
5. Estudar **escalabilidade forte**: tamanho do problema fixo e `P` variável.
6. Estudar **escalabilidade fraca**: carga por unidade aproximadamente constante e `P` variável; registrar a regra de crescimento de `N`.
7. Gerar gráficos de **tempo, speedup e eficiência**; discutir saturação, overhead de comunicação, sincronização, concorrência, false sharing, largura de banda e eventuais desequilíbrios onde forem relevantes.
8. Confrontar Amdahl com dados reais e qualificar diferenças.
9. Repetir testes de corretude em diferentes `N`, `K`, `IT` e contagens de threads/processos. O checksum sozinho pode ocultar diferenças.

## 10. Checklist consolidado — situação em 09/11/2026

### Baseline e perfilamento

- [x] Obter o código sequencial original fornecido pelo professor.
- [x] Compilar e executar o baseline no Windows.
- [x] Preparar Ubuntu/WSL2 com G++ e ferramentas MPI.
- [x] Compilar e executar o baseline no Linux e conferir o checksum da entrada padrão.
- [x] Descrever o algoritmo e analisar a complexidade.
- [x] Fazer um perfilamento inicial das duas fases e identificar o principal hotspot.
- [x] Executar um aquecimento e cinco medições em **três tamanhos de N**.
- [x] Calcular resumo estatístico das 15 medições registradas.
- [ ] Registrar as especificações completas da máquina e validar os dados diretamente no `baseline.csv`.
- [ ] Refinar/confirmar a fração paralelizável e Amdahl para o desenho efetivo do programa paralelo.

### OpenMP

- [ ] Implementar atribuição e recálculo paralelos com proteção contra corridas.
- [ ] Compilar/testar OpenMP e validar os resultados contra o baseline.
- [ ] Medir desempenho com 1, 2 e 4 threads (e outras configurações justificadas).
- [ ] Analisar escalonamento (`static`, `dynamic`, `guided`) se aplicável.

### MPI

- [x] Verificar que `mpirun --oversubscribe` consegue iniciar quatro processos simples.
- [ ] Resolver/explicar a questão dos slots para medições confiáveis.
- [ ] Implementar a distribuição dos dados, a computação local e a redução coletiva.
- [ ] Compilar/testar MPI e validar resultados contra o baseline.
- [ ] Medir desempenho com 1, 2 e 4 processos; analisar comunicação.

### Experimentos, repositório e apresentação

- [ ] Consolidar CSVs reprodutíveis do baseline, OpenMP e MPI.
- [ ] Gerar gráficos de tempo, speedup e eficiência.
- [ ] Testar e documentar escalabilidade forte e fraca; discutir Amdahl e overheads.
- [ ] Organizar os três códigos em diretórios separados e preservar o baseline original.
- [ ] Criar Makefile, README e `AUTORES.md`.
- [ ] Identificar integrantes e responsabilidades; distribuir commits e revisar histórico.
- [ ] Verificar compatibilidade no ambiente do laboratório e preparar demonstração ao vivo.
- [ ] Preparar a arguição cruzada; todos precisam conhecer baseline, OpenMP e MPI.
- [ ] Confirmar entrega do Marco 1, entrega do Marco 2 e data do seminário do grupo.

## 11. Organização sugerida do repositório

```text
pp-kmeans/
├── sequencial/
│   ├── 10_kmeans.cpp                 # original sem alterações
│   └── 10_kmeans_perfil.cpp          # instrumentado, se desejado
├── openmp/
│   └── 10_kmeans_openmp.cpp          # a desenvolver
├── mpi/
│   └── 10_kmeans_mpi.cpp             # a desenvolver
├── scripts/
│   └── medir_baseline.sh             # já executado; mover/copiar ao estruturar
├── dados/
│   └── baseline.csv                  # arquivo relatado pelo script; validar
├── graficos/                         # a produzir
├── Makefile                          # a criar
├── README.md                         # a criar
├── AUTORES.md                        # a criar
└── docs/
    └── Projeto_Kmeans_Acompanhamento_e_Base_de_Relatorio.md
```

A árvore é uma **proposta de organização**, não uma declaração de que esses arquivos já existem nas pastas indicadas.

## 12. Base para um eventual relatório técnico

Esta estrutura pode ser adaptada a um relatório formal, **se o professor solicitar**, ou utilizada como seção de análise no README:

1. **Introdução e objetivo:** problema de K-means, motivação para paralelizar e metas de corretude/desempenho.
2. **Metodologia:** algoritmo sequencial, ambiente, compilação, entradas e medição.
3. **Baseline:** complexidade, perfilamento, hotspots, dados brutos e estatísticas.
4. **OpenMP:** desenho, sincronização/redução, validação e resultados.
5. **MPI:** particionamento, comunicação coletiva, validação e resultados.
6. **Discussão:** gráficos, escalabilidade, Amdahl, sobrecustos e limitações.
7. **Conclusão:** síntese apoiada nos resultados que forem medidos.
8. **Referências e apêndices:** enunciado do professor, código fornecido, comandos, logs e tabelas.

**Não preencher resultados das seções OpenMP/MPI enquanto não houver execução verificada.**

## 13. Registro cronológico de progresso

| Data registrada | Evento | Evidência disponível |
|---|---|---|
| Até 09/11/2026 | Baseline sequencial executado em MinGW64/Windows | Saídas com `checksum=8181.6228` (`N=10000`) e `8109.0037` (`N=1000000`) |
| Até 09/11/2026 | Ubuntu instalado no WSL2, G++ e OpenMPI disponíveis | `wsl --list --verbose`, `g++ --version`, `mpic++ --version` |
| Até 09/11/2026 | Execução simples de MPI validada com oversubscription | Quatro saídas `MPI_OK` |
| Até 09/11/2026 | Baseline compilado e executado no Linux | `checksum=8109.0037`, tempo `0,420759 s` |
| Até 09/11/2026 | Perfilamento inicial efetuado | Atribuição 87,38%; recálculo 12,61% |
| 09/11/2026 | Script de medição finalizou 15 execuções | Log de `medir_baseline.sh`; arquivo `baseline.csv` informado, ainda não inspecionado aqui |

## 14. Próximas ações prioritárias

**Prioridade 1 — entrega funcional:** criar OpenMP, validar, criar MPI, validar. **Prioridade 2 — evidências:** medições repetidas