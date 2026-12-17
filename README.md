# Embedded Systems — Chronological Notes & Curated Study Plan

This folder contains embedded systems notes collected from multiple sources, now renamed in **chronological study order (`01`–`20`)** so you can read them front-to-back without getting lost.

> [!NOTE]
> **About `00_REF_ES_Software_Notes_6th_Sem_21p.pdf`:**
> This PDF is **last year's notes (6th Sem)**, so it omits the Hardware Design topics (`02`–`05`, `20`). However, for the **Software / Real-Time Systems & Scheduling** half (pp. 1–20), it is **cleaner and more detailed** than `06`–`19`—including Relative vs. Absolute Deadline, Checkpoint & Rollback Recovery, the $\gcd(F, P_i)$ proof, and extra solved RMA/DMA examples. See **Section 6** below for the exact best-source-per-topic map.

---

## 1. Chronological File Index

### Day 1 — Introduction, System Structure, Processors & Design Flow
| Order | File | Topics Covered |
| :--- | :--- | :--- |
| 01 | `01_Day1_Intro_Structure_Processor_Types.jpeg` | Characteristics of embedded systems, general block diagram (Sensor → A/D → Processor → D/A → Actuator), processor types (GPP, Single-Purpose, ASIP) |
| 02 | `02_Day1_ASIP_DSP_IC_Tech_PLD_FPGA.jpeg` | ASIP (Microcontroller, DSP), A/D intro, IC layers (transistors/logic/circuit), PLD, FPGA, PAL overview |
| 03 | `03_Day1_Design_Process_HW_SW_Codesign.jpeg` | Embedded system design process (Specification → HW/SW Codesign → Hardware/Software Design → System) |

### Day 2 — Single-Purpose Processor Design (GCD)
| Order | File | Topics Covered |
| :--- | :--- | :--- |
| 04 | `04_Day2_Single_Purpose_Processor_GCD_FSMD_FSM.pdf` *(9 pages)* | Converting a C-like GCD program to FSMD, building the Datapath, FSMD-to-FSM state encoding, Controller + Datapath integration |
| 04b | `04b_Day2_Book_p38_Single_Purpose_Processor_Intro.jpeg` | Textbook (Sec 2.4, p. 38): Custom single-purpose processor intro (controller + datapath) |
| 04c | `04c_Day2_Book_p39_GCD_FSMD_Intro.jpeg` | Textbook (p. 39): Datapath/controller roles, GCD problem setup, FSMD intro |
| 04d | `04d_Day2_Book_p40_GCD_Code_FSMD_Fig2_9.jpeg` | Textbook (p. 40): Fig 2.9 — GCD black-box, C code, and FSMD state diagram |
| 04e | `04e_Day2_Book_p41_FSMD_Templates_Datapath_Steps.jpeg` | Textbook (p. 41): Fig 2.10 — FSMD statement templates (assign, `while`, `if/else`) + 4-step datapath rules |
| 04f | `04f_Day2_Book_p42_GCD_Controller_Datapath_Fig2_11.jpeg` | Textbook (p. 42): Fig 2.11 — Complete GCD Controller, Datapath, and Controller implementation model |

### Day 3 — IC Technology, PLA, PAL & FPGA
| Order | File | Topics Covered |
| :--- | :--- | :--- |
| 05 | `05_Day3_IC_Tech_PLA_PAL_FPGA_CLB.pdf` *(12 pages)* | 3-layer IC model, Full-custom vs. Semi-custom, PLA & PAL worked examples, FPGA architecture, 8×1 MUX, CLB (LUT + D-FF + MUX), Switch Board (`SB1–SB5`) routing & bit tables |

### Day 4 — Real-Time Systems, Safety & Fault Tolerance
| Order | File | Topics Covered |
| :--- | :--- | :--- |
| 06 | `06_Day4_RealTime_Systems_Time_Constraints.jpeg` | Real-time vs. Logical time, time constraints (duration, delay, deadline) |
| 07 | `07_Day4_Characteristics_Safety_Criticality.jpeg` | Characteristics (time constraints, correctness criteria, safety-criticality), reliability, concurrency, distributed/fallback structure, task criticality |
| 08 | `08_Day4_FailSafe_Reliability_Error_Detection.jpeg` | Custom hardware, exception handling, fail-safe state, achieving reliability (error avoidance, error detection & removal) |
| 09 | `09_Day4_Fault_Tolerance_BIST_TMR_NVersion.jpeg` | Fault tolerance: hardware (BIST, TMR) and software (N-version programming) |
| 10 | `10_Day4_Recovery_Block_Hard_Firm_Tasks.jpeg` | Recovery block, Hard vs. Firm real-time tasks |
| 11 | `11_Day4_Soft_Tasks_Periodic_Aperiodic_Sporadic.jpeg` | Soft real-time tasks; Periodic ($\phi_i, P_i, e_i, d_i$), Aperiodic ($g_i = 0$), and Sporadic ($g_i \neq 0$) tasks |

### Day 5 — Real-Time Scheduling (Clock-Driven)
| Order | File | Topics Covered |
| :--- | :--- | :--- |
| 12 | `12_Day5_Scheduling_Valid_Feasible_Proficient.jpeg` | Valid schedule, Feasible schedule, Proficient scheduler |
| 13 | `13_Day5_Optimal_Scheduler_Algo_Tree_Clock_Driven.jpeg` | Optimal scheduler, Real-time scheduling tree (Clock-driven vs. Event-driven), Clock-driven scheduling intro |
| 14 | `14_Day5_Table_Driven_Scheduling_Example.jpeg` | Table-driven scheduling worked example ($TS=\{T_1, T_2, T_3\}$, major cycle = $\text{LCM}(7,3,5) = 105$) |
| 15 | `15_Day5_Cyclic_Scheduler_Frame_Size_Table_Min.jpeg` | Cyclic scheduler, frame boundaries, $\max\{e_i\} < F$, table size minimization ($M/F$) |
| 16 | `16_Day5_Cyclic_Scheduler_Deadline_Condition.jpeg` | Deadline satisfaction condition: $2F - \Delta t \le d_i$ with $\min(\Delta t) = \gcd(F, P_i)$ |
| 17 | `17_Day5_Cyclic_Scheduler_Example1_F2.jpeg` | Cyclic scheduler Example 1 ($T_1=(1,4), T_2=(1,5), T_3=(1,20), T_4=(2,20) \implies F=2$) |
| 18 | `18_Day5_Cyclic_Scheduler_Example2_No_Valid_F.jpeg` | Cyclic scheduler Example 2 ($T_1=(1,4), T_2=(2,5), T_3=(5,20)$, testing $F=10, 20$; rotated landscape) |

### Day 6 — Real-Time Scheduling (Event-Driven)
| Order | File | Topics Covered |
| :--- | :--- | :--- |
| 19 | `19_Day6_Event_Driven_EDF_RMA_DMA.pdf` *(4 pages)* | EDF, Rate Monotonic Algorithm (RMA), Liu & Layland test, Lehoczky test, Deadline Monotonic Algorithm (DMA) + worked examples |

### Day 7 — A/D & D/A Converters
| Order | File | Topics Covered |
| :--- | :--- | :--- |
| 20 | `20_Day7_ADC_DAC_Smartboard_Notes.pdf` *(3 pages)* | Smartboard photos: Flash A/D converter, Successive Approximation ADC, D/A converter |
| 20b | `20b_Day7_Book_p91_Sample_Hold_Flash_ADC_Intro.jpeg` | Textbook (Sec 3.2.3, p. 91): Fig 3.4 Sample-and-hold circuit + Flash A/D converter intro |
| 20c | `20c_Day7_Book_p92_Flash_ADC_SAR_Intro.jpeg` | Textbook (p. 92): Fig 3.5 Flash A/D converter + complexity ($n-1$ comparators) + Successive approximation intro |
| 20d | `20d_Day7_Book_p93_Successive_Approx_ADC.jpeg` | Textbook (p. 93): Fig 3.6 Successive approximation ADC ($O(\log_2 n)$ steps) |

### Reference & Exam Files
- `00_REF_Compiled_Class_Notes_27p.pdf` — Compiled 27-page notebook PDF (has rotation/omission/mismatch issues listed below; use `01`–`20` first).
- `00_REF_ES_Software_Notes_6th_Sem_21p.pdf` — Last year's 6th Sem notes (possible syllabus differences).
- `99_EXAM_ES_2026_Question_Paper.pdf` — 2026 University Question Paper (`IT/601`).

---

## 2. Why `00_REF_Compiled_Class_Notes_27p.pdf` Mismatches the Other Notes

1. **Orientation:** All 27 pages are rotated 90° counterclockwise (landscape), making diagrams and formulas harder to read.
2. **Missing Day 4 Intro (`06_Day4_RealTime_Systems_Time_Constraints.jpeg`):** At **page 12**, it jumps abruptly from FPGA Switch Boards to *"Real-time system: Safety-criticality"* with a margin note *"From ES Software notes 6th sem pdf"*, completely skipping real-time vs. logical time and time constraints (duration, delay, deadline).
3. **Different Numerical Examples & Scribbled Edits:**
   - **Page 16 (Table-driven scheduling):** Uses $T_1=(1,3), T_2=(2,3), T_3=(3,5)$ with $\text{LCM}=15$, whereas `14_Day5_Table_Driven_Scheduling_Example.jpeg` uses $T_1=(1,7), T_2=(2,3), T_3=(3,5)$ with $\text{LCM}=105$.
   - **Page 19 (Cyclic scheduler Example 2):** Tests $F=5$ (which is borderline/violates $F > \max\{e_i\} = 5$ in `18_Day5...`) alongside $F=10, 20$.
   - **Page 20 (EDF example):** Uses $T_2=(5,50)$ ($U = 620/700 \approx 0.88$), whereas `19_Day6_Event_Driven_EDF_RMA_DMA.pdf` writes $T_2=(5,30)$ in the task list by mistake but still calculates with $5/50$.
   - **Page 22 (RMA schedulability check):** Utilization math is scribbled/crossed out (`1.185` vs `0.8`), whereas `19_Day6_Event_Driven_EDF_RMA_DMA.pdf` (page 3) shows the clean derivation ($\frac{10}{35} + \frac{15}{20} + \frac{30}{200} \ge 1$) and Condition 3 failure for $T_2$.
   - **Pages 25–27 (A/D & D/A):** Rougher handwritten copies of the smartboard slides in `20_Day7_ADC_DAC_Smartboard_Notes.pdf` (use `20` for cleaner diagrams, and `00_REF_Compiled_Class_Notes_27p.pdf` pp. 25–27 only if you need the written formulas for the weighted-resistor DAC).

---

## 3. Curated Study Plan (Concept-First, Exam-Aligned)

Follow this **5-Phase Plan** to build intuition from hardware up to scheduling, then verify with `99_EXAM_ES_2026_Question_Paper.pdf`:

### Phase 1: Embedded System Foundations & Design Flow
- **Read:** `01` → `02` → `03`
- **Focus on understanding:**
  - Why embedded systems are *single-function, tightly constrained, and reactive/real-time*.
  - The closed-loop hardware picture: **Sensor → A/D → Processor → D/A → Actuator**.
  - Trade-offs between **GPP**, **ASIP** (Microcontroller, DSP), and **Single-Purpose Processor** (cost, power, flexibility, speed).
- **Check yourself (`99_EXAM`):** Answer Q2(a) and Q4(a).

### Phase 2: Custom Hardware — Single-Purpose Processor & Programmable Logic
- **Read:** `04` + `04b`–`04f` (Day 2) → `05` (Day 3)
- **Focus on understanding:**
  - **Program → FSMD → Controller & Datapath (`04`, `04b`–`04f`):** Use the textbook pages (`04b`–`04f`, especially Fig 2.9–2.11) for clean explanations of *how* statements map to FSMD states, variables become registers, operations become functional units/MUXes, and FSMD becomes a pure FSM controller.
  - **PLA vs. PAL vs. FPGA (`05`):**
    - **PLA:** Programmable AND + programmable OR; implement SOP functions by programming minterm connections (`05` pp. 3–4).
    - **PAL:** Programmable AND + fixed OR (`05` pp. 5–6).
    - **FPGA:** Grid of **CLBs** (LUT + D-FF + MUX) + **Switch Boards** (`SB`). Practice implementing a function/circuit using CLB LUT bits (`05` pp. 7–12).
- **Check yourself (`99_EXAM`):** Answer Q3(a), Q3(b), and Q4(b).

### Phase 3: Real-Time Concepts, Safety & Fault Tolerance
- **Read:** `06` → `07` → `08` → `09` → `10` → `11`
- **Focus on understanding:**
  - **Time constraints:** *Duration*, *Delay*, *Deadline* (relative vs. absolute).
  - **Safety & Reliability:** Fail-safe state, Error avoidance vs. Detection vs. Fault tolerance (Hardware: **BIST, TMR**; Software: **N-version programming, Recovery block**).
  - **Task taxonomy:** Hard vs. Firm vs. Soft; Periodic ($\phi_i, P_i, e_i, d_i$) vs. Aperiodic ($g_i=0$) vs. Sporadic ($g_i \neq 0$).
- **Check yourself (`99_EXAM`):** Answer Q5(a), Q5(b), and Q6(a).

### Phase 4: Real-Time Scheduling (The Numerical Core)
- **Read:** `12` → `13` → `14` → `15` → `16` → `17` → `18` → `19`
- **Focus on understanding:**
  1. **Definitions (`12`–`13`):** Valid vs. Feasible vs. Proficient vs. Optimal scheduler.
  2. **Clock-Driven (`14`–`18`):**
     - Table-driven: Major cycle = $\text{LCM}(P_i)$.
     - Cyclic scheduler: Frame size $F$ must satisfy:
       1. $F \ge \max\{e_i\}$ (or $> \max\{e_i\}$ per class convention)
       2. $M / F$ is an integer (divides major cycle)
       3. $2F - \gcd(F, P_i) \le d_i$ for every task
  3. **Event-Driven (`19`):**
     - **EDF:** Utilization test $\sum \frac{e_i}{\min(P_i, d_i)} \le 1$.
     - **RMA:** Priority $\propto 1/P_i$. Check Condition 1 ($U \le 1$), then either Liu & Layland ($U \le n(2^{1/n}-1)$) or **Lehoczky's test** (remember: take **ceiling** $\lceil \cdot \rceil$ for interfering higher-priority instances).
     - **DMA:** Priority $\propto 1/d_i$ (more proficient than RMA when $P_i \neq d_i$).
- **Check yourself (`99_EXAM`):** Solve Q6(b), Q7(a), and Q7(b) from scratch without looking at `19` or `00_REF_Compiled_Class_Notes_27p.pdf`.

### Phase 5: Interfacing — A/D and D/A Converters
- **Read:** `20` + `20b`–`20d` (and cross-check weighted-resistor DAC formulas in `00_REF_Compiled_Class_Notes_27p.pdf` p. 27)
- **Focus on understanding:**
  - **Sample & Hold (`20b`):** Transistor switch + capacitor to hold $V_x$ steady during conversion.
  - **Flash A/D (`20b`–`20c`, `20`):** $n-1$ comparators + resistor ladder + priority encoder (fast, no clock needed, high hardware complexity).
  - **Successive Approximation A/D (`20c`–`20d`):** Binary search using SAR + DAC + comparator ($O(\log_2 n)$ steps).
  - **Weighted-Resistor D/A (`20`, `00_REF_Compiled` p. 27):** Binary-weighted resistors ($R, 2R, 4R, 8R$) into an inverting summing op-amp (note: `20b`–`20d` stop before D/A, so rely on `20` and `00_REF_Compiled` p. 27 here).
- **Check yourself (`99_EXAM`):** Answer Q1 and Q2(b).

---

## 4. Time Estimates & 1-Day Cram Plan

### How Long Will It Take?
- **Core Notes (`01`–`20`, 44 pages) + `99_EXAM`:** **~10–13.5 hours** for full understanding and numerical practice.
- **Reading literally everything (including both `00_REF_` PDFs):** **~7–9 hours** (light read-through) or **~13.5–18 hours** (~2 full days for deep study).
  - `00_REF_Compiled_Class_Notes_27p.pdf` (27p): ~1.5–2 hrs (mostly duplicates `01`–`20`).
  - `00_REF_ES_Software_Notes_6th_Sem_21p.pdf` (21p): ~2–3 hrs (last year's syllabus; optional).

| Phase | Files | Estimated Time |
| :--- | :--- | :--- |
| 1. Foundations & Design Flow | `01`–`03` (3p) | 30–45 min |
| 2. Single-Purpose Processor & FPGA | `04` (9p) + `05` (12p) | 3–4 hrs |
| 3. Real-Time & Fault Tolerance | `06`–`11` (6p) | 1–1.5 hrs |
| 4. Real-Time Scheduling | `12`–`19` (11p) | 3–4 hrs |
| 5. A/D & D/A Converters | `20` (3p) | 1–1.5 hrs |
| 6. Full Exam Practice | `99_EXAM` (2p) | 1.5–2 hrs |

### 1-Day Battle Plan (~7.5 Hours, High-ROI for 5-of-7 Exam Questions)
1. **Block 1 — Scheduling Numericals (~2.5 hrs) → Q6 & Q7 (28 marks):**
   - Memorize Valid/Feasible/Proficient/Optimal (`12`–`13`, 20 min).
   - Table-driven ($\text{LCM}$) & Cyclic frame-size rules + examples (`14`–`18`, 1 hr).
   - EDF, RMA (Liu–Layland & Lehoczky with **ceiling**), and DMA (`19`, 1 hr).
2. **Block 2 — Real-Time Theory & Fault Tolerance (~1 hr) → Q5 (14 marks):**
   - Read `06`–`11`: time constraints, fail-safe state, BIST/TMR/N-version/Recovery block, Hard/Firm/Soft & Periodic/Aperiodic/Sporadic tasks.
3. **Block 3 — A/D & D/A + Basics (~1.5 hrs) → Q1 & Q2 (28 marks):**
   - Read `01`–`02` (20 min) for block diagram & processor comparison.
   - Read `20` (1 hr, + `00_REF_Compiled_Class_Notes_27p.pdf` p. 27 for DAC current math) for Sample & Hold, Flash ADC, SAR ADC, Weighted-Resistor DAC.
4. **Block 4 — Hardware Design Backup (~1.5 hrs) → Q3 & Q4:**
   - Trace GCD FSMD → Datapath + Controller (`04`, 45 min).
   - Study PLA vs. PAL vs. FPGA CLB (`05` pp. 1–9, 45 min; skip Switch Board transistor tables if short on time).
5. **Block 5 — Final Mock (~1 hr):**
   - Write out Q6(b) and Q7 numericals + sketch Q1, Q2, Q4(b) diagrams from `99_EXAM_ES_2026_Question_Paper.pdf` without looking at notes.
   - **Skip `00_REF_ES_Software_Notes_6th_Sem_21p.pdf`** on a 1-day crunch.

---

## 5. Coverage Check vs. Last Year's Question Paper (`99_EXAM_ES_2026_Question_Paper.pdf`)

Every single question (7 out of 7 — you only need to answer 5) is covered by `01`–`20` + `04b`–`04f` + `20b`–`20d`:

| Question | Topic | Covered By | Status |
| :--- | :--- | :--- | :--- |
| **Q1** (14m) | Sample & Hold + Flash A/D Converter | `20`, `20b`, `20c` | Covered |
| **Q2** (14m) | (a) Embedded system components diagram; (b) D/A Converter | `01`, `20`, `00_REF_Compiled` p. 27 | Covered |
| **Q3** (14m) | (a) PLA & FPGA; (b) Implement a function using each | `05` (pp. 3–4 PLA, pp. 6–12 FPGA/CLB) | Covered |
| **Q4** (14m) | (a) GPP vs. ASIP vs. Single-purpose; (b) Single-purpose processor for GCD | `01`, `02`, `04`, `04b`–`04f` | Covered |
| **Q5** (14m) | (a) Fail-safe state + 3 fault-tolerant techniques; (b) Hard/Firm/Soft, Relative/Absolute deadline, Periodic/Aperiodic/Sporadic | `06`–`11` *(note: Relative deadline $d_i$ is from release; Absolute deadline $D_i = r_i + d_i$)* | Covered |
| **Q6** (14m) | (a) Valid/Feasible/Proficient/Optimal schedules; (b) Table-driven & Cyclic frame size | `12`–`18` | Covered |
| **Q7** (14m) | RMA & DMA schedulability for `{(10,50,35), (15,100,20), (30,200,200)}` | `19` *(exact same task set solved)* | Covered |

---

## 6. Best-Source-Per-Topic Map (Zero-Confusion Study Path)

To avoid reading duplicates while getting the deepest, clearest explanation for every exam question:

| Topic | Exam Q | Best Primary Source | Why / Notes |
| :--- | :--- | :--- | :--- |
| **Embedded System Components** | Q2(a) | `00_REF_ES_Software_Notes_6th_Sem_21p.pdf` **pp. 1–2** | Clearer explanations of Sensor, A/D, Processor, Memory, D/A, Actuator than `01`. |
| **GPP vs. ASIP vs. Single-Purpose** | Q4(a) | `01` + `02` | Not covered in `00_REF_ES_Software_Notes_6th_Sem_21p.pdf`. |
| **Program → FSMD → Controller & Datapath (GCD)** | Q4(b) | `04b`–`04f` (book pp. 38–42) + `04` | Read `04b`–`04f` first to understand the rules & Fig 2.9–2.11, then skim `04`. |
| **PLA, PAL & FPGA Implementation** | Q3(a), Q3(b) | `05_Day3_IC_Tech_PLA_PAL_FPGA_CLB.pdf` | PLA (pp. 3–4), PAL (pp. 5–6), FPGA/CLB/Switch Boards (pp. 6–12). |
| **Real-Time Systems, Safety & Fault Tolerance** | Q5(a), Q5(b) | `00_REF_ES_Software_Notes_6th_Sem_21p.pdf` **pp. 2–9** | Replaces `06`–`11`. Includes Relative vs. Absolute Deadline (p. 8) and Checkpoint/Rollback (p. 6). |
| **Valid/Feasible/Proficient/Optimal & Cyclic Scheduler** | Q6(a), Q6(b) | `00_REF_ES_Software_Notes_6th_Sem_21p.pdf` **pp. 9–13** + `14`, `18` | `00_REF_ES_Software` pp. 9–13 has the $\gcd(F, P_i)$ proof & Example 1; use `14` for the table-driven timeline and `18` for Cyclic Example 2. |
| **Event-Driven Scheduling (EDF, RMA, DMA)** | Q7 | `00_REF_ES_Software_Notes_6th_Sem_21p.pdf` **pp. 14–20** | Replaces `19`. Cleanest Lehoczky derivations + solves the exact Q7 task set (pp. 17–18). *(Skip p. 21 Watchdog Timer unless you have spare time.)* |
| **Sample & Hold, Flash ADC, SAR ADC** | Q1 | `20b`–`20d` (book pp. 91–93) | Cleanest explanations and diagrams (Fig 3.4–3.6). |
| **D/A Converter (Weighted-Resistor)** | Q2(b) | `20` (p. 3) + `00_REF_Compiled_Class_Notes_27p.pdf` **p. 27** | `20b`–`20d` stop before D/A, so use `20` + p. 27 for the summing op-amp current math. |

### Fastest Complete Pass
1. **Hardware Half:** `01`–`02` → `04b`–`04f` (+ `04`) → `05` → `20b`–`20d` (+ `20` & `00_REF_Compiled` p. 27).
2. **Software / Real-Time Half:** `00_REF_ES_Software_Notes_6th_Sem_21p.pdf` **pp. 1–20** (+ `14` and `18`).
3. **Verify:** Solve `99_EXAM_ES_2026_Question_Paper.pdf` (all 7 questions are 100% covered).

---

## 7. Recommended Study Order (Easiest → Hardest, ~6.5–7.5 Hours)

Instead of starting cold on Day 2 (GCD FSMD) and Day 3 (FPGA), follow this **Easiest → Highest-ROI → Hardest** sequence to lock in **5 full exam questions** early:

1. **Step 1 — Day 1 + Day 4: Easy Theory & Definitions *(~1 hr, unlocks ~25 marks: Q2a, Q4a, Q5a, Q5b)***
   - **Read:** `01` → `02` (15 min) + `00_REF_ES_Software_Notes_6th_Sem_21p.pdf` **pp. 1–9** (45 min).
   - **Why first:** Zero math, super intuitive, and covers block diagram, GPP/ASIP/SPP, real-time vs. logical time, fail-safe, fault tolerance (BIST, TMR, N-version, Recovery block, Checkpoint), and task/deadline types.
2. **Step 2 — Day 5 + Day 6: Scheduling Numericals *(~2 hrs, unlocks 28 marks: Q6 & Q7)***
   - **Read:** `00_REF_ES_Software_Notes_6th_Sem_21p.pdf` **pp. 9–20** + `14` (table-driven timeline) + `18` (Cyclic Example 2).
   - **Why next:** Builds directly on Step 1's task types using 4 repeatable formulas (Table-driven $\text{LCM}$, Cyclic 3 rules, EDF, RMA/DMA Lehoczky). *(After 3 hours, ~53/70 marks are already covered!)*
3. **Step 3 — Day 7: A/D & D/A Converters *(~1 hr, unlocks 22 marks: Q1 & Q2b)***
   - **Read:** `20b` → `20c` → `20d` (textbook pp. 91–93) + `20` (p. 3) + `00_REF_Compiled_Class_Notes_27p.pdf` **p. 27**.
   - **Why here:** Only 4 clean circuits (Sample & Hold, Flash ADC, SAR ADC, Weighted-Resistor DAC). *(At ~4 hours in, you can already answer **5 full questions: Q1, Q2, Q5, Q6, Q7**!)*
4. **Step 4 — Day 3: PLA, PAL & FPGA *(~1–1.5 hrs, unlocks 14 marks: Q3)***
   - **Read:** `05_Day3_IC_Tech_PLA_PAL_FPGA_CLB.pdf` **pp. 1–9** first (PLA, PAL, FPGA/CLB basics), then **pp. 10–12** (Switch Board bit tables) if time permits.
5. **Step 5 — Day 2: Single-Purpose Processor / GCD Design *(~1–1.5 hrs, unlocks 9 marks: Q4b)***
   - **Read:** `04b`–`04f` (textbook pp. 38–42) first, then skim `04`.
6. **Step 6 — Quick Mock Check *(~30–45 min)***
   - Solve **Q1, Q2, Q5, Q6, Q7** on `99_EXAM_ES_2026_Question_Paper.pdf` without looking at notes.

---

## 8. Day 1–7 Comparison vs. Last Year's Notes (`00_REF_ES_Software_Notes_6th_Sem_21p.pdf`)

| Day | What's Missing in Last Year's Notes | What's Better/Extra in Last Year's Notes | Action |
| :--- | :--- | :--- | :--- |
| **Day 1** (`01`–`03`) | Tightly constrained & Reactive (`01`); **GPP/ASIP/SPP** (`01`–`02`, Exam Q4a); IC 3 layers & PLD/FPGA/PAL (`02`); Design Process (`03`). | Clearer definition, components, and detailed functions of Sensor, A/D, Processor, Memory, D/A, Actuator (pp. 1–2). | Read `01`–`03` + `00_REF_ES_Software` pp. 1–2. |
| **Day 2** (`04`, `04b`–`04f`) | **100% missing** (no GCD, FSMD, Datapath, Controller, or FSM). | — | Read `04b`–`04f` first, then skim `04`. |
| **Day 3** (`05`) | **100% missing** (no IC layers, PLA, PAL, FPGA, CLB, or Switch Boards). | — | Read `05_Day3_IC_Tech_PLA_PAL_FPGA_CLB.pdf`. |
| **Day 4** (`06`–`11`) | **Nothing missing** (fail-safe example: traffic light in `08` vs. elevator in p. 4). | **Relative vs. Absolute Deadline** diagram (p. 8, Q5b), Checkpoint & Rollback (p. 6), formal Delay/Deadline/Duration inequalities (p. 7), Firm/Soft utility graphs (p. 6). | Read `00_REF_ES_Software` pp. 2–9 instead of `06`–`11`. |
| **Day 5** (`12`–`18`) | Table-driven worked numerical + timeline (`14`); Cyclic Example 2 where no $F$ works (`18`). | Cleaner definitions (Valid/Feasible/Proficient/Optimal/Jitter), **$\gcd(F, P_i)$ proof** (pp. 12–13), Cyclic Example 1 (p. 13). | Read `00_REF_ES_Software` pp. 9–13, then `14` & `18`. |
| **Day 6** (`19`) | EDF worked numerical (`19` p. 1; last year's p. 19 has formula only). | RMA Pros/Cons (p. 16), clean **exact Q7 RMA+DMA problem** (pp. 17–18), general Lehoczky formula (p. 18). *(p. 21 Watchdog Timer is extra.)* | Read `00_REF_ES_Software` pp. 14–20 + `19` p. 1 (EDF). |
| **Day 7** (`20`, `20b`–`20d`) | **100% missing** (no Sample & Hold, Flash ADC, SAR ADC, or DAC). | — | Read `20b`–`20d` + `20` (p. 3) + `00_REF_Compiled` p. 27. |




