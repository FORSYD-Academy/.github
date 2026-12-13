<div align="center"> <h1>FORSYD Academy</h1> <p><strong>Engenharia de Sistemas e Computação a Partir dos Primeiros Princípios</strong></p>

<p> <img src="https://img.shields.io/badge/Arquitetura-v1.3\_(26_Tiers)-1F6FEB?style=for-the-badge" alt="Arquitetura v1.3"/> <img src="https://img.shields.io/badge/Escopo-T0_a_T25-238636?style=for-the-badge" alt="Escopo T0 a T25"/> <img src="https://img.shields.io/badge/Metodologia-Primeiros_Princ%C3%ADpios-0D1117?style=for-the-badge" alt="Primeiros Princípios"/> <img src="https://img.shields.io/badge/Horizonte-Longo_Prazo\_(D%C3%A9cadas)-8957E5?style=for-the-badge" alt="Horizonte de Décadas"/> </p> </div>

---

### Propósito e Contexto de Engenharia

A **FORSYD Academy** é uma organização técnica dedicada à especificação formal, dedução matemática e implementação de referência de um currículo completo de **Engenharia de Sistemas (`T0`–`T25`)**.

O ecossistema nasce para resolver uma lacuna estrutural na formação contemporânea em tecnologia: a dependência excessiva de abstrações opacas e frameworks transitórios sem domínio das camadas subjacentes. Aqui, cada disciplina — da álgebra booleana e circuitos combinacionais até compiladores, kernels, simulação física 6-DOF e arquitetura de missão crítica — é construída **diretamente a partir da especificação formal**, unindo o rigor da Engenharia da Computação, da Física, da Matemática e da Engenharia de Produção.

---

### Padrões de Governança e Longevidade

Projetada para ser alimentada e auditada ao longo de décadas sem acumular dívida técnica, toda a produção da organização obedece a cinco contratos arquiteturais invioláveis:

1. **Identificadores Imutáveis por Domínio (`TIER-DOMÍNIO-NÚMERO`):** Cada curso possui um código permanente (ex.: `T0-LOG-01`, `T1-ARQ-01`, `T2-CMP-01`), permitindo expandir o catálogo ou inserir especializações intermediárias sem renumeração histórica nem quebra de pré-requisitos no Grafo Acíclico Dirigido (DAG).
2. **Anatomia Fixa de 5 Módulos (`M01` a `M05`):** Todo curso segue a mesma progressão determinística:
   * `M01` — **Primeiros Princípios e Fundamentação Teórica:** Axiomas, provas formais e modelagem matemática.
   * `M02` — **Prova de Conceito (Implementação Mínima):** Código enxuto de validação direta do princípio, sem dependências externas.
   * `M03` — **Modos de Falha, Limites Físicos e Casos de Borda:** Análise de *overflow*, latência, contenção, instabilidade numérica e corrupção de estado.
   * `M04` — **Implementação Completa e Verificação:** Construção do sistema-alvo completo com suíte de testes determinísticos.
   * `M05` — **Estudos de Caso e Expansão Contínua *(append-only)*:** Auditorias reais e adições históricas sem alterar a numeração base.
3. **Versionamento Semântico de Conteúdo (`v1.0` / `v2.0`):** Toda aula e especificação nasce como `v1.0`. Correções de código ou ambiente geram *patches* rastreados em `CHANGELOG.md` (`v1.0.x`); revisões conceituais profundas originam uma nova versão (`v2.0`), preservando a anterior marcada como `[LEGADO - v1.0]`.
4. **Separação Estrita de Artefatos:** Repositórios Git armazenam exclusivamente código-fonte, especificações formais, diagramas em texto plano e registros de auditoria; ativos pesados de mídia permanecem isolados em armazenamento *master* externo.
5. **Independência de Plataforma:** A documentação e o código são agnósticos a plataformas de distribuição, garantindo portabilidade e autonomia total do acervo.

---

### Topologia Curricular: Tronco Comum + Trilhas Paralelas (`T0`–`T25`)

Para evitar que a extensão do currículo gere um gargalo linear, a progressão é modelada como um **Grafo Acíclico Dirigido (DAG)**: após concluir o **Bloco I (Tronco Comum Obrigatório)**, o engenheiro pode avançar em paralelo pelas trilhas especializadas conforme a demanda técnica, convergindo no **Bloco V**.

```text
                       [ BLOCO I — TRONCO COMUM OBRIGATÓRIO ]
                         T0 (Lógica) -> T1 (Máquina/C/Rust)
                          -> T2 (Compiladores) -> T3 (OS)
                                         |
            +----------------------------+----------------------------+
            |                            |                            |
            v                            v                            v
  [ BLOCO II: SOFTWARE ]       [ BLOCO III: FÍSICA ]       [ BLOCO IV: HARDWARE ]
  T4 Dados Local-First         T9 Álgebra Linear 3D        T14 Verilog/VHDL/FPGA
  T5 Redes & Distribuídos      T10 Cálculo Numérico        T15 HPC / GPGPU
  T6 Infraestrutura & SRE      T11 Mecânica Orbital        T16 DSP & Visão
  T7 Cibersegurança            T12 Computação Gráfica      T17 Embarcados / RTOS
  T8 Arquitetura Crítica       T13 Simulação SIL           T18 SDR & Telemetria
            |                            |                            |
            +----------------------------+----------------------------+
                                         |
                                         v
             [ BLOCO V — CONTROLE, AUTONOMIA E MISSÃO CRÍTICA ]
              T19 Controle/Kalman -> T20 Robótica -> T21 IA Embarcada
              T22 Energia/Térmica -> T23 Produção -> T24 Métodos Formais
              -> T25 Engenharia de Sistemas Críticos e Arquitetura Aeroespacial
```

---

### Catálogo de Execução: Governança e Janela Ativa (`T0`–`T2`)

Abaixo estão o repositório central de governança e os **15 cursos da Janela Ativa** inicial. Os links apontam para *placeholders* estruturais atualizados conforme cada repositório entra em ciclo de publicação:

| Repositório / ID | Domínio Técnico | Especificação e Entregáveis Principais | Stack Base | Status |
| :--- | :--- | :--- | :--- | :--- |
| [`FORSYD-ACADEMY`](https://www.google.com) | Governança & DAG | Arquitetura `v1.3` (`T0`–`T25`), grafo de pré-requisitos, `TEMPLATE_CURSO.md`, `TEMPLATE_AULA.md` e `LISTA_VIVA_CURSOS.md`. | `Markdown` · `Git` | `Em execução` |
| [`T0-LOG-01`](https://www.google.com) | Lógica & Circuitos | Lógica proposicional, Leis de De Morgan, Mapas de Karnaugh, derivação a partir de `NAND` e ULA de 8 bits sem sinal. | `Python (Stdlib)` | `Próximo` |
| [`T0-NUM-01`](https://www.google.com) | Aritmética Binária | Complemento de dois, flags `N`/`V`, anatomia IEEE 754 (`NaN`, `Inf`, *subnormals*) e biblioteca de ponto fixo. | `Python` · `C` | `Especificado` |
| [`T0-ALG-01`](https://www.google.com) | Algoritmos & FSM | Teorema de Böhm-Jacopini, invariantes de laço, notação assintótica ($O, \Omega, \Theta$) e analisador léxico via AFD. | `Python` · `C` | `Especificado` |
| [`T0-MEM-01`](https://www.google.com) | Organização de Memória | Modelos Von Neumann/Harvard, *endianness*, alinhamento (*padding*) e alocadores estáticos (`Arena` e `Pool`). | `C99` | `Especificado` |
| [`T0-EST-01`](https://www.google.com) | Estruturas Lineares | Vetores estáticos, listas ligadas intrusivas, pilhas, filas e *Ring Buffers* sobre buffers pré-alocados. | `C99` | `Especificado` |
| [`T0-REC-01`](https://www.google.com) | Indução & Árvores | Indução matemática finita, remoção de recursão com pilha explícita e Árvore AVL auto-balanceada. | `C99` · `Python` | `Especificado` |
| [`T0-INT-01`](https://www.google.com) | Hash & Integridade | Funções de dispersão (FNV-1a), *Linear Probing*, aritmética polinomial em $GF(2)$ e validação CRC-16/CRC-32. | `C99` · `Python` | `Especificado` |
| [`T0-ORD-01`](https://www.google.com) | Ordenação & Busca | Teorema Mestre, *MergeSort*, *HeapSort in-place*, Busca Binária à prova de *overflow* e *Min-Heap*. | `C99` · `Python` | `Especificado` |
| [`T0-GRF-01`](https://www.google.com) | Teoria dos Grafos | Representação compacta CSR (sem ponteiros dinâmicos), BFS/DFS, ordenação topológica (DAG), Dijkstra e A\*. | `C99` · `Python` | `Especificado` |
| [`T0-MAT-01`](https://www.google.com) | Matemática Discreta | Lógica de predicados, combinatória, Teorema de Bayes e confiabilidade de sistemas redundantes ($k$-de-$n$, MTBF). | `Python` | `Especificado` |
| [`T1-ARQ-01`](https://www.google.com) | Arquitetura de CPU | Ciclo *Fetch-Decode-Execute*, registradores (`PC`, `SP`), interrupções, MMIO, *Assembler* e emulador RISC-16. | `C` · `Python` | `Especificado` |
| [`T1-CLC-01`](https://www.google.com) | Linguagem C | Compilação/linking, aritmética de ponteiros, `volatile`, sanitizadores (`ASan`/`UBSan`) e despachante C99/C11. | `C99/C11` | `Especificado` |
| [`T1-PYT-01`](https://www.google.com) | Python Internals | Anatomia de `PyObject`, contagem de referências, GIL, `ctypes`, `mmap` e manipulação binária *zero-copy*. | `Python` · `C` | `Especificado` |
| [`T1-RST-01`](https://www.google.com) | Rust de Sistemas | *Ownership*, *Borrowing*, *Lifetimes*, tipos algébricos e roteador determinístico em ambiente `#![no_std]`. | `Rust` | `Especificado` |
| [`T2-CMP-01`](https://www.google.com) | Compiladores | Expressões regulares formais, gramáticas BNF, análise descendente recursiva (*Recursive Descent*) e AST. | `C` · `Rust` | `Especificado` |

---

### Matriz Tecnológica do Tronco Comum

<p align="left"> <img src="https://img.shields.io/badge/C\_(C99/C11)-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C"/> <img src="https://img.shields.io/badge/Rust\_(no__std)-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust"/> <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/> <img src="https://img.shields.io/badge/QEMU-FF6600?style=for-the-badge&logo=qemu&logoColor=white" alt="QEMU"/> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/> <img src="https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white" alt="LaTeX"/> <img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown"/> </p>

---

### Relação com o Ecossistema FORSYD

A **FORSYD Academy** atua como a fundação teórica e didática de um ecossistema dividido em três organizações complementares:

* **`FORSYD-Academy`** *(Esta organização)* — Currículo técnico (`T0`–`T25`), deduções formais e implementações de referência a partir dos primeiros princípios.
* **`FORSYD-Systems`** — Engenharia de software voltada a produção, motores de armazenamento *local-first*, protocolos binários e sistemas distribuídos.
* **`FORSYD-Labs`** — Computação científica, simulação física 6-DOF, firmware *bare-metal* e modelos de Pesquisa Operacional.

Para contribuições técnicas, abertura de *Issues* de auditoria ou acesso ao índice mestre de projetos, visite o **[Perfil Principal — Yuri Sidney Forjaz](https://github.com/Yuri-Sidney-Forjaz)**.
