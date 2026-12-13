<div align="center"> <a href="https://github.com/Yuri-Sidney-Forjaz"> <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3200&pause=1400&color=F85149&center=true&vCenter=true&width=920&height=50&lines=FORSYD+Academy+%E2%80%94+Engenharia+a+Partir+dos+Primeiros+Princ%C3%ADpios;Especifica%C3%A7%C3%A3o+Formal+%E2%86%92+Implementa%C3%A7%C3%A3o+do+Zero+%E2%86%92+Verifica%C3%A7%C3%A3o;Acervo+T%C3%A9cnico+Modular+de+Longo+Prazo+%28T0+a+T25%29" alt="FORSYD Academy" /> </a> </div>

<div align="center"> <img src="https://img.shields.io/badge/Arquitetura-v1.3-DA3633?style=flat-square&labelColor=161B22" alt="Arquitetura v1.3" /> <img src="https://img.shields.io/badge/Escopo-26%20Tiers%20(T0--T25)-30363D?style=flat-square&labelColor=161B22" alt="26 Tiers" /> <img src="https://img.shields.io/badge/Foco%20Ativo-T0--LOG--01-B62324?style=flat-square&labelColor=161B22" alt="Foco Ativo" /> <img src="https://img.shields.io/badge/Formato-Markdown%20%2B%20Git-30363D?style=flat-square&labelColor=161B22" alt="Markdown e Git" /> <a href="https://github.com/Yuri-Sidney-Forjaz"> <img src="https://img.shields.io/badge/Mantenedor-Yuri%20Sidney%20Forjaz-F85149?style=flat-square&labelColor=161B22&logo=github&logoColor=white" alt="Mantenedor" /> </a> </div>

<br>

# FORSYD Academy

Acervo técnico independente de longo prazo dedicado à documentação formal, análise de modos de falha e implementação de sistemas computacionais a partir dos primeiros princípios. Idealizado e mantido por [Yuri Sidney Forjaz](https://github.com/Yuri-Sidney-Forjaz).

> \[!NOTE\] **Estado Real do Projeto:** Este repositório é uma obra plurianual em construção incremental a partir do `Tier 0`. Os cursos listados abaixo representam o mapa técnico oficial de execução; cada repositório é criado e vinculado apenas quando entra em desenvolvimento ativo.

---

## Diretriz de Engenharia

A proposta deste acervo é substituir o aprendizado fragmentado por ferramentas passageiras por uma acumulação sistemática de fundamentos que permanecem válidos por décadas. Toda documentação e todo código produzido aqui obedecem a cinco critérios operacionais:

1. **Dedução Antes da Abstração:** Nenhum mecanismo central é tratado como abstração opaca. Circuitos combinacionais, representação binária, alocadores de memória, estruturas de dados, analisadores sintáticos e escalonadores são deduzidos matematicamente e implementados sobre a camada imediatamente inferior (biblioteca padrão ou recursos mínimos do sistema) antes da adoção de frameworks de alto nível.
2. **Grafo de Dependências Estrito (DAG):** O currículo é modelado como um grafo acíclico dirigido. Nenhum curso pressupõe conceitos, notações ou estruturas ainda não formalizadas em pré-requisitos anteriores; qualquer inversão estrutural é corrigida na especificação antes da implementação.
3. **Engenharia Orientada a Modos de Falha:** Um sistema não é considerado compreendido apenas quando o caso nominal executa. Todo curso reserva um módulo exclusivo para reproduzir, medir e mitigar *overflow*, corrupção de dados, vazamento de recursos, latência de pior caso e violações de fronteira física.
4. **Rastreabilidade em Texto Plano e Portabilidade:** Toda a base intelectual — teoria, diagramas, testes e histórico de decisões — reside em texto plano versionado em Git (`Markdown` + código-fonte + `CHANGELOG.md`). Plataformas externas atuam apenas como canais secundários de distribuição, nunca como dependência estrutural.
5. **Fluxo Unitário e Acumulação Contínua:** Os cursos são executados de forma sequencial, um por vez, evitando dispersão. O valor do acervo decorre da consistência semanal ao longo de anos de engenharia aplicada.

---

## Padrão Estrutural dos Cursos

Para garantir uniformidade entre o primeiro curso de lógica e os sistemas avançados dos tiers superiores, todo curso da organização segue uma convenção imutável de identificação, uma anatomia fixa de 5 módulos e uma política rígida de versionamento.

### 1. Convenção de Identificação Imutável (`TIER-DOMÍNIO-NÚMERO`)

Os códigos não são sequenciais globais. Isso permite inserir novos cursos em qualquer ponto do currículo no futuro sem renumerar o catálogo nem quebrar links, referências cruzadas ou pré-requisitos já documentados.

```text
  T0 - LOG - 01
  │     │     └── Número sequencial dentro do domínio (01, 02, ...)
  │     └──────── Sigla fixa de 3 letras do domínio técnico (LOG, NUM, MEM, ARQ, CMP, SOP...)
  └────────────── Nível arquitetural na escada de 26 Tiers (T0 a T25)
```

### 2. Anatomia Fixa de 5 Módulos

```text
[M01 Teoria Formal] ──► [M02 Prova Mínima] ──► [M03 Modos de Falha] ──► [M04 Projeto + Testes] ──► [M05 Casos Reais (Append-Only)]
```

| Módulo | Nome Padrão | Objetivo Técnico | Entregável Obrigatório |
| :--- | :--- | :--- | :--- |
| `M01` | **Primeiros Princípios e Fundamentação Teórica** | Estabelecer axiomas, definições matemáticas, demonstrações passo a passo e diagramas conceituais | Cadernos em Markdown com deduções completas e gabarito de verificação |
| `M02` | **Prova de Conceito (Implementação Mínima)** | Validar o mecanismo central com código reduzido e sem dependências externas | Protótipo mínimo executável confirmando a teoria do `M01` |
| `M03` | **Modos de Falha, Limites e Casos de Borda** | Expor onde o modelo falha: *overflow*, condições de corrida, degradação assintótica e limites de precisão | Experimentos reproduzíveis de falha e análise de mitigação |
| `M04` | **Implementação Completa e Verificação** | Construir o artefato principal do curso a partir da especificação formal | Código-fonte estruturado, modular e validado por suíte determinística de testes |
| `M05` | **Estudos de Caso e Expansão Contínua** | Conectar o artefato do `M04` a problemas reais de indústria e engenharia | Estudos de caso numerados de forma contínua (expansão *append-only*, sem alterar `M01`–`M04`) |

### 3. Política de Versionamento e Manutenção

| Versão | Gatilho de Alteração | Procedimento Padrão |
| :--- | :--- | :--- |
| **`v1.0`** | Primeira publicação auditada de uma aula ou módulo | Linha de base registrada no repositório do curso |
| **`v1.0.x`** | Errata técnica, ajuste de sintaxe ou compatibilidade de ambiente | Atualização direta no Markdown/código + registro obrigatório no `CHANGELOG.md` local |
| **`v2.0`** | Mudança conceitual profunda ou reescrita arquitetural do tópico | Criação da nova versão mantendo a anterior preservada com a marcação `[LEGADO - v1.0]` |

---

## Bloco I — Tronco Comum de Computação (`T0` a `T3`)

Base obrigatória do currículo (22 cursos). É a frente de execução ativa para os primeiros anos do projeto.

### Repositório Central de Governança

| Repositório | Escopo | Ferramentas | Status |
| :--- | :--- | :--- | :--- |
| `FORSYD-ACADEMY` | Arquitetura curricular (`v1.3`), grafo de pré-requisitos, templates e histórico | `Markdown`, `Git` | `Em estruturação` |

### Tier 0 (`T0`) — Lógica Formal e Fundamentos da Computação

| ID | Curso | Escopo e Entregável Prático | Ferramentas | Status |
| :--- | :--- | :--- | :--- | :--- |
| `T0-LOG-01` | Lógica Formal, Álgebra Booleana e Circuitos Lógicos Simulados | Tabelas-verdade, De Morgan, Mapas de Karnaugh, portas `NAND`/`NOR` e ULA de 8 bits sem sinal | `Python (stdlib)` | `Próximo` |
| `T0-NUM-01` | Sistemas Numéricos, Aritmética Binária e Ponto Flutuante (IEEE 754) | Complemento de Dois, aritmética com sinal, anatomia IEEE 754 e biblioteca de ponto fixo | `Python`, `C` | `Na fila` |
| `T0-ALG-01` | Pensamento Algorítmico Estruturado, Notação Assintótica e FSM | Invariantes de laço, definição formal de $O, \Omega, \Theta$ e analisador léxico via AFD | `Python`, `C` | `Na fila` |
| `T0-MEM-01` | Organização de Memória, Ponteiros Conceituais e Modelos de Execução | Von Neumann vs. Harvard, *endianness*, alinhamento, Stack/Heap e alocadores `Arena`/`Pool` | `C` | `Na fila` |
| `T0-EST-01` | Estruturas de Dados Lineares Implementadas do Zero | Vetores estáticos, listas intrusivas, pilhas, filas e *Ring Buffers* sobre memória pré-alocada | `C` | `Na fila` |
| `T0-REC-01` | Indução Matemática, Recursão, Backtracking e Árvores Fundacionais | Indução matemática finita, remoção de recursão via pilha explícita e Árvore AVL | `C`, `Python` | `Na fila` |
| `T0-INT-01` | Tabelas Hash, Funções de Dispersão e Integridade de Dados | FNV-1a, *Linear Probing*, aritmética em $GF(2)$ e validação via `CRC-16`/`CRC-32` | `C`, `Python` | `Na fila` |
| `T0-ORD-01` | Algoritmos de Ordenação, Busca e Garantias de Pior Caso | Teorema Mestre, *MergeSort*, *QuickSort*, *HeapSort in-place*, busca binária e Min-Heap | `C` | `Na fila` |
| `T0-GRF-01` | Teoria dos Grafos Aplicada, Roteamento e Dependências | Representação compacta `CSR`, BFS, DFS, ordenação topológica (DAG), Dijkstra e A\* | `C`, `Python` | `Na fila` |
| `T0-MAT-01` | Matemática Discreta, Combinatória e Probabilidade para Engenharia | Conjuntos, lógica de predicados, Bayes, distribuições discretas e confiabilidade (`MTBF`, $k$-de-$n$) | `Python` | `Na fila` |

### Tier 1 (`T1`) — Arquitetura de Máquina e Linguagens de Sistema

| ID | Curso | Escopo e Entregável Prático | Ferramentas | Status |
| :--- | :--- | :--- | :--- | :--- |
| `T1-ARQ-01` | Arquitetura de Computadores, CPU, Registradores e Ciclo de Instrução | Ciclo *Fetch-Decode-Execute*, *pipeline*, interrupções, MMIO e emulador RISC de 16 bits com *Assembler* | `C`, `Python` | `Planejado` |
| `T1-CLC-01` | Linguagem C para Engenharia de Sistemas | Compilação, linking, aritmética de ponteiros, `volatile`, `ASan`/`UBSan` e despachante em C99/C11 | `C99/C11`, `GCC/Clang` | `Planejado` |
| `T1-PYT-01` | Python Internals e Engenharia de Alta Integridade | Anatomia de `PyObject`, contagem de referências, GIL, `ctypes`, `mmap` e manipulação *zero-copy* | `Python`, `C` | `Planejado` |
| `T1-RST-01` | Rust para Engenharia de Sistemas (`#![no_std]`) | *Ownership*, *lifetimes*, tipos algébricos e roteador de mensagens sem *Garbage Collector* | `Rust (#![no_std])` | `Planejado` |

### Tier 2 (`T2`) — Compiladores, Interpretadores e Máquinas Virtuais

| ID | Curso | Escopo e Entregável Prático | Ferramentas | Status |
| :--- | :--- | :--- | :--- | :--- |
| `T2-CMP-01` | Análise Léxica, Gramáticas Livres de Contexto e Parsers Recursivos | Gramáticas BNF, *Recursive Descent* e construção de Árvores Sintáticas Abstratas (AST) | `C`, `Rust` | `Planejado` |
| `T2-CMP-02` | Análise Semântica, Sistemas de Tipos e Verificação Estática | Tabelas de símbolos, escopos léxicos, checagem estrita de tipos e auditor estático | `C`, `Rust` | `Planejado` |
| `T2-CMP-03` | Máquinas Virtuais de Pilha/Registradores e Bytecode | Despacho de instruções, pilha de operandos e máquina virtual executando *bytecode* próprio | `C`, `Rust` | `Planejado` |
| `T2-CMP-04` | Representação Intermediária (IR), Otimização e Código Nativo | CFG, forma SSA, alocação de registradores e geração de Assembly `x86-64`/`RISC-V` | `C`, `Assembly` | `Planejado` |

### Tier 3 (`T3`) — Sistemas Operacionais Internals

| ID | Curso | Escopo e Entregável Prático | Ferramentas | Status |
| :--- | :--- | :--- | :--- | :--- |
| `T3-SOP-01` | Processos, Threads, Syscalls e Concorrência Determinística | Modo kernel/usuário, `pthreads`, `mmap`, *deadlocks* e *Thread Pool lock-free* | `C`, `Linux` | `Planejado` |
| `T3-SOP-02` | Memória Virtual, Paginação e Alocadores de Kernel | Tabelas de páginas multinível, TLB, *Copy-on-Write* e alocadores *Slab*/*Buddy* | `C`, `Linux` | `Planejado` |
| `T3-SOP-03` | Escalonamento de CPU, Interrupções e Tempo de Resposta | Troca de contexto, Round-Robin, MLFQ, EDF e simulador determinístico de escalonador | `C` | `Planejado` |
| `T3-SOP-04` | Sistemas de Arquivos, Blocos, Inodes e Drivers | Camada VFS, *inodes*, *journaling* contra falha de energia e sistema de arquivos em disco virtual | `C`, `Linux` | `Planejado` |

---

## Horizonte Macro — Trilhas de Especialização (`T4` a `T25`)

Após a consolidação do Bloco I, o currículo ramifica em quatro trilhas paralelas não lineares, puxadas conforme demanda técnica, pesquisa ou aplicação prática. Nenhum repositório desta seção é aberto antes do momento real de execução.

### Bloco II — Software, Dados e Infraestrutura de Escala (`T4`–`T8`)

| Tier | Domínio | Escopo Principal |
| :--- | :--- | :--- |
| `T4` | Engenharia de Dados Determinística e Local-First | B-Trees, LSM-Trees, motores SQL (`SQLite internals`), transações ACID e WAL |
| `T5` | Redes, Protocolos Binários e Sistemas Distribuídos | Sockets brutos, serialização binária, relógios lógicos e consenso (Raft/Paxos) |
| `T6` | Infraestrutura, Virtualização e Observabilidade (SRE) | *Namespaces*, *cgroups*, containers do zero, hipervisores e telemetria |
| `T7` | Cibersegurança, Criptografia Aplicada e Hardening | Primitivas criptográficas, auditoria de binários, análise defensiva e *Secure Boot* |
| `T8` | Engenharia de Software Crítico e Arquitetura Corporativa | Alta disponibilidade, *property-based testing*, injeção de falhas e sistemas transacionais |

### Bloco III — Matemática Aplicada, Física e Simulação (`T9`–`T13`)

| Tier | Domínio | Escopo Principal |
| :--- | :--- | :--- |
| `T9` | Álgebra Linear Computacional e Geometria 3D | Matrizes esparsas, decomposições (`LU`/`QR`/`SVD`), transformações homogêneas e quatérnios |
| `T10` | Cálculo Numérico e Equações Diferenciais | Integração de EDOs/EDPs (Euler, RK4, métodos simpléticos), estabilidade e otimização numérica |
| `T11` | Física Computacional e Mecânica Orbital | Dinâmica de corpo rígido 6-DOF, colisões, aerodinâmica básica e problema de N corpos |
| `T12` | Computação Gráfica e Telemetria Visual | *Rasterization* e *ray tracing* por software, shaders matemáticos e painéis em tempo real |
| `T13` | Simulação Software-in-the-Loop (SIL) e Gêmeos Digitais | Motores determinísticos de simulação física e ambiental com injeção controlada de falhas |

### Bloco IV — Hardware Digital, Sinais e Sistemas Embarcados (`T14`–`T18`)

| Tier | Domínio | Escopo Principal |
| :--- | :--- | :--- |
| `T14` | Hardware Digital, Verilog/VHDL e FPGAs Simulados | Descrição de hardware (HDL), máquinas de estado, pipelines e simulação via Verilator/GHDL |
| `T15` | Computação Paralela de Alto Desempenho (HPC / GPGPU) | Programação paralela, vetorização SIMD, arquitetura de GPU e aceleração matricial |
| `T16` | Processamento Digital de Sinais (DSP) e Visão Computacional | Amostragem (Nyquist), FFT, filtros digitais (`FIR`/`IIR`) e processamento clássico de imagens |
| `T17` | Sistemas Embarcados, Bare-Metal e Tempo Real | ARM/RISC-V emulados (QEMU/Renode), RTOS (`FreeRTOS`/`Zephyr`), WCET e regras *Power of 10* |
| `T18` | Comunicações sem Fio, SDR e Telemetria | Modulação digital, códigos corretores de erro (FEC) e padrões de enlace (CCSDS/MAVLink) |

### Bloco V — Controle, Robótica, Energia, Produção e Sistemas Críticos (`T19`–`T25`)

| Tier | Domínio | Escopo Principal |
| :--- | :--- | :--- |
| `T19` | Estimação de Estado, Fusão Sensorial e Teoria de Controle | PID, espaço de estados, LQR, navegação inercial e Filtros de Kalman (EKF/UKF) |
| `T20` | Robótica Cinemática, Planejamento de Movimento e Manipulação | Cinemática direta/inversa, matrizes Jacobianas, *splines* 3D e desvio de obstáculos |
| `T21` | IA Embarcada, Planejamento Autônomo e Decisão sob Incerteza | Decisão em tempo real, inferência leve em borda sem nuvem e autonomia sob atraso |
| `T22` | Sistemas de Potência, Termodinâmica Computacional e Energia | Balanço energético, modelagem de baterias, malhas térmicas e proteção computacional |
| `T23` | Engenharia de Produção, Pesquisa Operacional e Logística | Programação linear, otimização de recursos, confiabilidade industrial (MTBF) e CEP |
| `T24` | Engenharia de Sistemas Complexos e Verificação Formal | Modelagem de sistemas (MBSE), especificação formal (TLA+) e provas de ausência de *deadlock* |
| `T25` | Sistemas Críticos, Tolerância a Falhas e Arquitetura Aeroespacial | Redundância Modular Tripla (TMR), recuperação autônoma (FDIR), redes DTN e auditoria cFS/F Prime |

---

## Manutenção e Navegação no Ecossistema

* **Atualização de progresso:** conforme cada curso entra em produção, seu `ID` nas tabelas acima recebe o link direto do repositório e muda de status (`Planejado` → `Na fila` → `Em execução` → `Publicado`).
* **Engenharia de Software Determinística e Local-First:** [github.com/FORSYD-Systems](https://github.com/FORSYD-Systems)
* **Computação Científica e Sistemas Ciberfísicos:** [github.com/FORSYD-Labs](https://github.com/FORSYD-Labs)
* **Prática, Estudos Dirigidos e Protótipos Pessoais:** [github.com/FORSYD-Field](https://github.com/FORSYD-Field)
* **Perfil Mestre e Formação Acadêmica:** [github.com/Yuri-Sidney-Forjaz](https://github.com/Yuri-Sidney-Forjaz)
