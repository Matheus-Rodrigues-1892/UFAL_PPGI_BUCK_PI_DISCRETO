# UFAL PPGI — Pacote Didático Typhoon HIL: Conversor Buck com PI Discreto

Repositório acadêmico desenvolvido no âmbito do **Programa de Pós-Graduação em Informática (PPGI)** do Instituto de Computação (IC) da **Universidade Federal de Alagoas (UFAL)** para a disciplina de **Simulação em Tempo Real e Hardware-in-the-Loop (2026.2)**.

> **Idioma:** Todo o desenvolvimento técnico e os rascunhos iniciais estão sendo conduzidos em **português**. Na **Semana 3–4**, os itens 1 a 5 (README em PDF de 1 página, Manuais do Aluno, Gabaritos, Modelo e Painel SCADA) serão traduzidos e revisados para **inglês**, conforme diretriz da atividade.

---

## 1. Objetivo e Escopo Técnico

Produzir um pacote didático completo para execução na licença gratuita do **Typhoon HIL (Virtual HIL)**, estruturado em **duas práticas sobre o mesmo modelo unificado (`Models/Buck.tse`)**:

* **Prática 1 (Malha Aberta):** Caracterização da planta do conversor CC-CC Buck em Modo de Condução Contínua (MCC), avaliando a resposta de $V_{\text{out}}$ a **degraus de razão cíclica ($k$)** e **degraus de carga ($R$)**, além da exportação de dados para identificação caixa-cinza (*grey-box*).
* **Prática 2 (Malha Fechada):** Projeto e implementação de um **controlador PI discreto em C** (`core/C function`, discretização *Backward Euler*, $T_s = 40\,\mu\text{s}$, com anti-windup por *clamping* e *bumpless transfer*), validado **frente a degraus de carga** ($V_{\text{ref}} = 5.0\,\text{V}$ fixo).

### Decisão de Modelagem Documentada (`R_L = 0.30 Ω`)
O circuito de potência adota os parâmetros nominais $V_s = 12.0\,\text{V}$, $V_{\text{ref}} = 5.0\,\text{V}$, $R_{\text{nom}} = 5.0\,\Omega$, $R_{\text{step}} = 2.5\,\Omega$, $L = 388.89\,\mu\text{H}$, $C = 75.00\,\mu\text{F}$, $R_{\text{esr}} = 1.0\,\text{m}\Omega$ e $f_{\text{sw}} = 25\,\text{kHz}$ ($T_s = T_{\text{sw}} = 40\,\mu\text{s}$), **incluindo explicitamente uma resistência série realista no indutor $R_L = 0.30\,\Omega$ (DCR)**:

* **Justificativa física:** indutores comerciais de potência de $\sim 390\,\mu\text{H} / 3\,\text{A}$ possuem resistência série (DCR) típica nessa faixa.
* **Justificativa didática:** em um Buck sem perdas ($R_L = 0\,\Omega$), o erro estacionário em malha aberta após degrau de carga é nulo ($V_{\text{out}} = k V_s$), mascarando o papel da ação integral do PI. Com $R_L = 0.30\,\Omega$, a tensão em malha aberta cai permanentemente para $4.717\,\text{V}$ ($5.0\,\Omega$) e $4.464\,\text{V}$ ($2.5\,\Omega$, erro de $-535.7\,\text{mV}$), tornando clara a necessidade de identificação da planta na P1 e a eliminação completa do erro estacionário ($e_{ss} = 0\,\text{V}$) pelo controlador PI na P2.

> **Regra de ouro do pacote:** todo valor numérico dos manuais e gabaritos deve sair da simulação em `Models/Buck.tse` e conferir com a teoria em `Analysis/buck.ipynb` (**erro relativo $\le 5\%$**).

---

## 2. Versão do Software e Pré-requisitos

* **Typhoon HIL Control Center:** versão **2026.3** (execução em **Virtual HIL / VHIL+**, utilizando apenas componentes da biblioteca gratuita `core/` — sem toolboxes pagos).
* **Sistema Operacional:** Windows 11.
* **Ambiente Analítico:** Python 3.13 + Jupyter Notebook (dependências em `Analysis/requirements.txt`: `numpy`, `pandas`, `matplotlib`, `scipy`, `jupyterlab`).

---

## 3. Estrutura Oficial de Arquivos do Repositório

```text
UFAL_PPGI_BUCK_PI_DISCRETO/
│
├── Analysis/
│   ├── buck.ipynb                          # Cálculos analíticos, identificação, projeto do PI e validação HIL (P1 e P2)
│   ├── requirements.txt                    # Dependências Python do notebook
│   ├── topologia_buck.png                  # Diagrama da topologia do conversor Buck
│   └── data/                               # Dados (.csv/.svc) exportados do Capture/Scope do Typhoon HIL
│
├── Models/
│   ├── Buck.tse                            # Modelo unificado (P1 Malha Aberta + P2 Malha Fechada com C Function)
│   └── Buck_scada.cus                      # Painel HIL SCADA com seletor P1/P2, displays e presets de osciloscópio
│
├── docs/
│   ├── Lab_Manual_Buck_P1_Student.docx     # Manual do Aluno — Prática 1 (exportar também .pdf)
│   ├── Lab_Manual_Buck_P2_Student.docx     # Manual do Aluno — Prática 2 (exportar também .pdf)
│   └── solutions/
│       ├── Lab_Manual_Buck_P1_Solution.docx # Gabarito — Prática 1 (exportar também .pdf)
│       └── Lab_Manual_Buck_P2_Solution.docx # Gabarito — Prática 2 (exportar também .pdf)
│
├── .gitignore
└── README.md                               # Documentação operacional (exportar README.pdf de 1 página em inglês na entrega)
```

---

## 4. Equipe, Papéis e Divisão de Responsabilidades

| Integrante | Papel(éis) | Entregáveis Principais | Status / Foco Atual |
| :--- | :--- | :--- | :--- |
| **Roberto** | Coordenação, Modelagem, Painel SCADA (co-autoria) e Projeto Analítico | `README.md` / `README.pdf`, `Models/Buck.tse`, `Models/Buck_scada.cus`, `Analysis/buck.ipynb` | Modelo `Buck.tse`, painel `Buck_scada.cus` e validação dos 8 casos em Virtual HIL (erro $\le 0.59\%$) concluídos; apresentar checkpoint S2, apoiar a equipe na S3 e preparar `README.pdf`. |
| **Matheus** | Painel SCADA (co-autoria), Apoio à Modelagem P1 e Verificação | `Models/Buck_scada.cus`, apoio em `docs/solutions/*` | Painel SCADA ; revisar layout/capturas no HIL SCADA e apoiar Manoel na verificação dos manuais e preenchimento dos gabaritos. |
| **Rangel** | Redação — Prática 1 | `docs/Lab_Manual_Buck_P1_Student.{docx,pdf}` | Redigir o Manual do Aluno da P1 (4–8 páginas, 10 seções obrigatórias, sem respostas, lacunas `___`), usando os resultados já validados em `Analysis/buck.ipynb`. |
| **Pedro** | Redação — Prática 2 | `docs/Lab_Manual_Buck_P2_Student.{docx,pdf}` | Redigir o Manual do Aluno da P2 (4–8 páginas, 10 seções obrigatórias, edição de `Kp`/`Ki` no `C Function`, apenas degrau de carga, lacunas `___`). |
| **Manoel** | Verificação & Gabaritos (P1 e P2) | `docs/solutions/Lab_Manual_Buck_P1_Solution.{docx,pdf}` e `P2_Solution.{docx,pdf}` | Executar os rascunhos de Rangel e Pedro como aluno no `Buck.tse`/`Buck_scada.cus` (com apoio de Matheus), preencher cálculos/tabelas/capturas/erros comuns e listar divergências. |

### Fluxo de Dependências da Equipe

```mermaid
flowchart TD
    S2A["Roberto: Buck.tse (R_L=0.30, Ts=40us, PI em C) + buck.ipynb"] --> S2B["Roberto + Matheus: Buck_scada.cus (Displays + 3 Presets)"]
    S2A --> S2C["Validação Virtual HIL: 4 casos P1 e 4 casos P2 (Erro <= 0.59%)"]
    S2B --> S2C
    S2C -->|"Checkpoint Semana 2"| S3A["Rangel: Manual P1 (Student)"]
    S2C -->|"Checkpoint Semana 2"| S3B["Pedro: Manual P2 (Student)"]
    S3A --> S3C["Manoel + Matheus: Verificação & Gabarito P1 + Divergências"]
    S3B --> S3D["Manoel + Matheus: Verificação & Gabarito P2 + Divergências"]
    S3C -->|"Checkpoint Semana 3"| S4A["Teste Cego (avaliador externo)"]
    S3D -->|"Checkpoint Semana 3"| S4A
    S4A --> S4B["Todos: Correções + Revisão Inglês + README.pdf + Entrega .zip"]
```

---

## 5. Guia Prático por Integrante (O que Fazer Agora)

### Roberto (Coordenação + Modelagem + Painel SCADA + Projeto Analítico)
* **Concluído na Semana 2:**
  * `Models/Buck.tse` unificado (P1 Malha Aberta + P2 Malha Fechada com `PI Controller` em C, `R_L = 0.30 Ω`, `Ts = 40 us`, sinais `V_out`, `V_ref`, `I_L`, `I_out`, `duty_ref`, `load_step`).
  * `Models/Buck_scada.cus` atualizado em conjunto com Matheus (seletor P1/P2, entradas com faixas/unidades, 6 displays digitais, LEDs, macros comentadas e 3 presets: `P1_Duty_Step`, `P2_Load_Step` e `P2_Load_Relief`).
  * 8 CSVs exportados do Virtual HIL em `Analysis/data/` e validados integralmente em `Analysis/buck.ipynb` (**erro relativo máximo de `0.59%`**, muito abaixo da meta de `5%`).
* **Próximas ações (Semanas 3 e 4):**
  * Validar o Checkpoint da Semana 2 com o professor e apoiar Rangel, Pedro, Manoel e Matheus em dúvidas técnicas do modelo/notebook.
  * Produzir o `README.pdf` (1 página, em inglês), coordenar o teste cego, conferir o checklist da Seção 7 e empacotar o `.zip` final.

### Matheus (Painel SCADA em co-autoria + Apoio à Verificação & Gabaritos)
* **Concluído na Semana 2 (em conjunto com Roberto):**
  * Apoio à modelagem P1 e construção/atualização do painel `Models/Buck_scada.cus` (layout `752 × 416` dentro de `1920 × 1080`, 6 displays digitais, controles independentes de duty e carga e 3 presets no `Capture/Scope`).
* **Próximas ações (Semanas 3 e 4):**
  * Validar a usabilidade do painel `Models/Buck_scada.cus` durante os ensaios da Semana 3 e ajustar rótulos/idioma quando ocorrer a tradução para inglês.
  * Apoiar **Manoel** na execução dos rascunhos de Rangel e Pedro, na coleta das capturas de tela limpas do HIL SCADA/`Capture/Scope` e no preenchimento dos Gabaritos (`P1_Solution` e `P2_Solution`).

### Rangel (Redação — Manual do Aluno P1: `Lab_Manual_Buck_P1_Student`)
* **Pode iniciar imediatamente** as Seções 1, 2, 3, 4, 5, 9 e 10 usando as equações numeradas (Eq. 1–9) e a Tabela de Especificação já prontas em `Analysis/buck.ipynb`!
* **Estrutura obrigatória (10 seções na ordem exata, 4 a 8 páginas, executável em $\le 2\text{ h}$):**
  1. **Header:** instituição, disciplina, título, autores (todos os 5), professor, data e versão (`Typhoon HIL 2026.3`).
  2. **Overview and objectives:** 1 parágrafo + 3 a 5 objetivos mensuráveis (*implement, compare, estimate*).
  3. **Pre-lab:** 3 perguntas + cálculos prévios ($k$, $L$, $C$, $L_c$, $V_{a,\text{real}}$ com $R_L = 0.30\,\Omega$).
  4. **Theory:** 1–2 páginas com equações numeradas (MCC, modelo médio com $R_L$, $G_{vk}(s)$, $Z_{\text{out}}(s)$).
  5. **System specification:** tabela (Parâmetro | Símbolo | Valor | Unidade) idêntica a `buck.ipynb`.
  6. **Procedure:** Parte A (modelo/modo P1), Parte B (painel SCADA) e Parte C com os **4 casos**:
     * **P1.1:** Regime permanente nominal ($k=0.4167, R=5.0\,\Omega$).
     * **P1.2:** Degrau de razão cíclica ($k: 0.4167 \to 0.5000$, $R=5.0\,\Omega$, preset `P1_Duty_Step`) + exportação do CSV para P2.
     * **P1.3:** Degrau de carga ($R: 5.0 \to 2.5\,\Omega$, $k=0.4167$, preset `P2_Load_Step`).
     * **P1.4:** Alívio de carga ($R: 2.5 \to 5.0\,\Omega$, $k=0.4167$, preset `P2_Load_Relief`).
  7. **Data table:** valores analíticos, simulados, erro absoluto e erro relativo — **com lacunas `___` (sem respostas!)**.
  8. **Post-lab questions:** 3 a 5 perguntas de interpretação (ex.: impacto de $R_L$, erro estacionário na P1.3, margem MCC).
  9. **Report to submit and rubric:** entregáveis do aluno e rubrica somando **100 pontos**.
  10. **References.**
* **Regras de escrita:** passos no imperativo (1 ação por passo), captura de tela nos passos difíceis, unidades e prefixos (`µ`, `m`, `k`) idênticos ao modelo/notebook, legenda em toda figura e tabela.

### Pedro (Redação — Manual do Aluno P2: `Lab_Manual_Buck_P2_Student`)
* **Pode iniciar imediatamente** as Seções 1, 2, 3, 4, 5, 9 e 10 usando as Seções 4–7 de `Analysis/buck.ipynb`!
* **Estrutura obrigatória (mesmas 10 seções, 4 a 8 páginas, executável em $\le 2\text{ h}$):**
  * **Pre-lab (Seção 3):** deve conectar explicitamente os resultados da **P1** (CSV do Caso P1.2 → identificação caixa-cinza de $K$, $\zeta$, $\omega_n$ e discretização $G_{vk}(z)$ em $T_s = 40\,\mu\text{s}$).
  * **Theory (Seção 4):** discretização do PI por *Backward Euler* (Eq. 11–12), margens de estabilidade ($PM$, $GM$) frente à ressonância $LC$, saturação e anti-windup por *clamping*.
  * **Procedure (Seção 6):**
    * Parte A: abrir o bloco `PI Controller` (`C Function`) no `Models/Buck.tse`, inspecionar o código C, configurar `Kp`/`Ki` e recompilar; selecionar modo `P2 - Malha Fechada` com $V_{\text{ref}} = 5.0\,\text{V}$ fixo.
    * Parte B: configurar o painel SCADA e os presets `P2_Load_Step` (degrau $5 \to 2.5\,\Omega$) e `P2_Load_Relief` (alívio $2.5 \to 5\,\Omega$) do `Capture/Scope`.
    * Parte C (**4 casos — apenas degrau de carga, sem degrau de duty!**):
      * **P2.1 (Nominal):** $K_p = 0.040$, $K_i = 60.0$ — degrau $5.0 \to 2.5\,\Omega$ (comparar diretamente com P1.3).
      * **P2.2 (Alívio):** $K_p = 0.040$, $K_i = 60.0$ — retorno $2.5 \to 5.0\,\Omega$.
      * **P2.3 (Conservador):** editar C Function para $K_p = 0.015$, $K_i = 15.0$, recompilar, testar $5.0 \to 2.5\,\Omega$.
      * **P2.4 (Agressivo):** editar C Function para $K_p = 0.060$, $K_i = 180.0$, recompilar, testar $5.0 \to 2.5\,\Omega$.
  * **Data table (Seção 7):** lacunas `___` (sem respostas!) para $V_{\text{pico}}$, $\Delta V_{\text{dip}}$, rebote, $V_{ss}$, $e_{ss}$, $t_s(\pm 1\%)$ e `duty_ref`.
  * **Post-lab (Seção 8):** 3 a 5 perguntas (eliminação de $e_{ss}$ vs. P1.3, trade-off entre P2.3/P2.1/P2.4, papel do anti-windup e efeito de $T_s$).

### Manoel (Verificação & Gabaritos P1 e P2 — com apoio de Matheus)
1. **A partir da entrega dos rascunhos de Rangel e Pedro (Semana 3):** executar cada manual passo a passo **como se fosse aluno**, usando exclusivamente `Models/Buck.tse` e `Models/Buck_scada.cus`.
2. **Preencher os Gabaritos (`Lab_Manual_Buck_P1_Solution` e `P2_Solution`):**
   * Mostrar todos os cálculos passo a passo.
   * Preencher as tabelas com valores obtidos **diretamente do modelo entregue**, informando tolerâncias (ex.: $\pm 2\%$ a $\pm 5\%$).
   * Inserir capturas de tela legíveis do `Capture/Scope` e do painel SCADA.
   * Redigir respostas modelo de **2 a 5 frases** para todas as perguntas de Pre-lab e Post-lab.
   * Incluir em cada gabarito **3 erros comuns do aluno e como reconhecê-los** (ex.: esquecer de trocar `control_mode`, não recompilar após editar `Kp`/`Ki` no `C Function`, usar trigger errado no `Capture/Scope`).
3. **Abrir lista de divergências** (unidades, passos confusos, valores fora da tolerância) para Rangel e Pedro corrigirem antes do teste cego.

---

## 6. Cronograma Operacional (4 Semanas)

| Semana | Foco | Atividades Principais | Checkpoint com o Professor | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Semana 1** | Ambiente, tema e papéis | Instalação do Typhoon HIL, aprovação do tema **Buck com PI Discreto**, definição dos papéis, estrutura do Git e cálculos analíticos iniciais. | Proposta aprovada, papéis definidos e coluna "analítico" preenchida. | Concluída |
| **Semana 2** | Modelo, painel e validação HIL | `Buck.tse` (`R_L=0.30 Ω`, `Ts=40 us`, P1/P2 separados, PI em C), `Buck_scada.cus`, 8 casos em Virtual HIL e validação completa em `buck.ipynb` (**erro máx. `0.59%`**). | **Erro entre analítico e simulado $\le 5\%$** (atingido: `0.59%`). | Concluída |
| **Semana 3** | Manuais, gabaritos e tradução | Rangel (P1) e Pedro (P2) redigem manuais (PT → EN); Manoel + Matheus executam rascunhos, preenchem gabaritos e listam divergências; Roberto prepara `README.pdf` (1 pág. em inglês). | Pacote completo em rascunho + lista de divergências. | **Próxima etapa** |
| **Semana 4** | Teste cego, ajustes e entrega | Teste cego por pessoa externa ($\le 2\text{ h}$/prática), correção de divergências, revisão de inglês, teste em PC limpo, fechamento do checklist, entrega `.zip` e apresentação de 10 min (todos). | Pacote final (`.zip`) e termos de autorização assinados. | Pendente |

---

## 7. Checklist de Entrega Final (Seção 8 da Atividade)

- [ ] Unidades e prefixos (`µ`, `m`, `k`) idênticos nos manuais, gabaritos, notebook e modelo.
- [ ] Todos os valores dos gabaritos reproduzidos com `Models/Buck.tse` e `Models/Buck_scada.cus` nos modos P1 e P2 (erro $\le 5\%$).
- [ ] Modelo compilado e testado em Virtual HIL num computador que nunca o abriu.
- [ ] Manuais do aluno sem respostas (lacunas `___`); toda figura e tabela com legenda própria.
- [ ] `README.pdf` (1 página, em inglês) com versão do software, uso de IA e registro de contribuições de todos os 5 autores.
- [ ] Pasta limpa: sem `.bak`, `.DS_Store`, pastas `Target files`, arquivos de compilação, enunciado interno ou caminhos absolutos.
- [ ] Inglês revisado nos itens 1 a 5; todo conteúdo de terceiros devidamente citado.
- [ ] Problemas identificados no teste cego corrigidos e validados.

---

## 8. Uso de Inteligência Artificial

Ferramentas de Inteligência Artificial (LLMs) foram utilizadas de forma auxiliar neste projeto para:
* Apoio na revisão matemática, análise de estabilidade discreta e estruturação de scripts Python no notebook `Analysis/buck.ipynb`.
* Apoio na organização documental, planejamento de cronograma e revisão textual/tradução para língua inglesa dos manuais e do README.

Todo o equacionamento, código C do controlador, simulações no Typhoon HIL e validação experimental são revisados e validados integralmente pela equipe.
