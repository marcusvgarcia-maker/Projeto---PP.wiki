## 1. Objetivo

Implementar o algoritmo K-means (Lloyd) e comparar seu desempenho em três versões:

- **Sequencial:** implementação de referência (baseline).
- **OpenMP:** paralelização utilizando memória compartilhada.
- **MPI:** paralelização utilizando troca de mensagens entre processos.

O objetivo é verificar a corretude das implementações e analisar os ganhos e limitações de desempenho.

## 2. O que precisa ser entregue

### Implementações
- [ ] Baseline sequencial.
- [ ] Versão paralela com OpenMP.
- [ ] Versão paralela com MPI.
- [ ] Compilação e execução das versões documentadas.

### Validação
- [ ] Verificar se as três versões produzem resultados corretos.
- [ ] Comparar os resultados paralelos com o baseline.
- [ ] Testar diferentes tamanhos de entrada e quantidades de threads/processos.
- [ ] Registrar os testes realizados e seus resultados.

### Experimentos e desempenho
- [ ] Medir o tempo de execução da versão sequencial.
- [ ] Medir o tempo de execução das versões OpenMP e MPI.
- [ ] Realizar testes de escalabilidade forte.
- [ ] Realizar testes de escalabilidade fraca.
- [ ] Calcular speedup e eficiência.
- [ ] Analisar os resultados e identificar limitações.
- [ ] Apresentar gráficos e tabelas comparativas.

### Documentação
- [ ] Explicar o funcionamento do algoritmo K-means.
- [ ] Documentar a arquitetura das três implementações.
- [ ] Explicar como compilar e executar o projeto.
- [ ] Documentar a metodologia dos experimentos.
- [ ] Apresentar e discutir os resultados.
- [ ] Registrar as limitações e conclusões.

### Entrega e apresentação
- [ ] Manter o repositório organizado e atualizado.
- [ ] Garantir que todos os colaboradores entendam as três implementações.
- [ ] Preparar uma demonstração do projeto.
- [ ] Preparar-se para explicar as decisões de implementação e os resultados.
- [ ] Realizar a entrega conforme as orientações do professor.

## 3. Estado atual do projeto

Com base no desenvolvimento registrado até agora:

| Etapa | Situação |
|---|---|
| Baseline sequencial | Implementado |
| OpenMP | Implementado |
| MPI | Implementado |
| Validação OpenMP | Concluída |
| Validação MPI | Concluída |
| Perfilamento | Realizado |
| Escalabilidade forte | Realizada |
| Escalabilidade fraca | Realizada |
| Speedup e eficiência | Calculados |
| Gráficos e resultados | Gerados |
| Documentação | Preparada |
| Apresentação | A preparar |
| Conferência da entrega final | Pendente |

## 4. Como utilizar esta página

Esta página serve como referência geral para os colaboradores:

- Consultar o que o projeto precisa entregar.
- Acompanhar o andamento de cada etapa.
- Identificar pendências.
- Entender como cada parte contribui para o objetivo geral.

**Importante:** este checklist representa o planejamento e o estado de desenvolvimento do grupo. As exigências oficiais do professor e eventuais atualizações do enunciado têm prioridade.