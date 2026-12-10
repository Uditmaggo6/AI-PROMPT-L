# Prompt Engineering Lab: Solutions

A worked set of solutions for 11 prompt-engineering exercises covering basic prompting, zero/one/few-shot, chain-of-thought, refinement, role-based prompting, ethics, chatbots, multi-language prompting, a prompt gallery, and iterative problem solving.

> **Note:** Sample AI responses below are representative outputs written for this report. Re-run the prompts in your own AI tool and paste your actual outputs if your instructor requires live results.

## Contents

1. [Basic Prompt Writing](#1-basic-prompt-writing-electricity)
2. [Zero-Shot Prompting](#2-zero-shot-prompting-ohms-law)
3. [One-Shot and Few-Shot Prompting](#3-one-shot-and-few-shot-prompting)
4. [Chain-of-Thought Prompting](#4-chain-of-thought-prompting)
5. [Prompt Refinement and Role-Based Prompting](#5-prompt-refinement-and-role-based-prompting)
6. [Creative Engineering Prompts](#6-creative-engineering-problem-prompts)
7. [Ethical Prompt Design](#7-ethical-prompt-design)
8. [Customer Support Chatbot](#8-simulated-customer-support-chatbot)
9. [Multi-Language Prompting](#9-multi-language-prompting-kannada)
10. [Prompt Gallery](#10-prompt-gallery)
11. [Solar Panel Placement: Iterative Refinement](#11-solar-panel-placement-iterative-refinement)

---

## 1. Basic Prompt Writing (Electricity)

| | Prompt |
|---|---|
| Vague | `Tell me about electricity.` |
| Specific | `Explain how electricity is generated in power plants and distributed to homes, using simple language suitable for high school students.` |

**Responses**
- Vague: a broad overview covering history, static electricity, uses and safety, with no clear depth on any part.
- Specific: a focused flow of generation (turbine + generator) → step-up transformer → transmission lines → substation → step-down → home, written at student level.

**Verdict:** The specific prompt wins. It states the *topic scope* (generation and distribution), the *audience* (high school) and the *style* (simple language), so the model has no need to guess.

---

## 2. Zero-Shot Prompting (Ohm's Law)

**Zero-shot prompt:** `Explain Ohm's Law.`

**Response:** Ohm's Law states that the current through a conductor is directly proportional to the voltage across it and inversely proportional to its resistance: **V = I × R**.

**Evaluation:** Correct and concise, but abstract. There is no example, no units discussion and no beginner-friendly framing, because none was requested.

**Improved prompt:**
`Explain Ohm's Law in simple words. Give a real-life example, like how current, voltage, and resistance work in a household bulb circuit. Also provide the formula with a short explanation.`

**Improved response (summary):** V = I × R, with V in volts, I in amperes and R in ohms. For a 230 V bulb with 460 Ω resistance, I = 230/460 = 0.5 A. If resistance goes up, current drops and the bulb dims.

---

## 3. One-Shot and Few-Shot Prompting

**One-shot prompt**
```
Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.
Now, calculate the resistance if the voltage is 12 V and the current is 3 A.
```
**Answer:** R = 12/3 = **4 Ω**

**Few-shot prompt**
```
Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.
Now, calculate the resistance if the voltage is 18 V and the current is 6 A.
```
**Answer:** R = 18/6 = **3 Ω**

**Observation:** One example is enough for the model to pick up the pattern. Three examples make the output format more consistent (it mirrors `Voltage → Resistance = V/I = …`), which matters more for harder problems.

---

## 4. Chain-of-Thought Prompting

**Prompt**
```
Use Ohm's Law to find current in a series circuit. Output only these 4 bullets:
1. Known values
2. Equivalent resistance Req = R1 + R2 + … (show the sum)
3. Compute I = V / Req (show numbers)
4. Final answer with units (round to 2 decimals).
Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
```

**Response**
1. Known values: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
2. Req = 3 + 5 + 4 = 12 Ω
3. I = 24 / 12
4. **I = 2.00 A**

**Final question (same format):** `V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?`

1. Known values: V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω
2. Req = 2 + 2 + 1 + 3 = 8 Ω
3. I = 18 / 8
4. **I = 2.25 A**

**Impact:** Forcing the sum-then-divide order prevents the common mistake of dividing V by a single resistor, and every step can be checked.

---

## 5. Prompt Refinement and Role-Based Prompting

### Water cycle refinement

| Round | Prompt | Result |
|---|---|---|
| 1 | `Tell me about the water cycle.` | Long and unfocused; mixes processes, climate and history. |
| 2 | `Explain the water cycle briefly with its main stages.` | Structured: evaporation → condensation → precipitation → collection. |
| 3 | `Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words.` | Short, clear, student-friendly bullets. |

Each round added constraints on length, format or audience, which reduced vagueness.

### Newton's Laws: role-based prompts

| Role | Prompt | Tone and style |
|---|---|---|
| Expert engineer | `You are an expert mechanical engineer. Explain Newton's Laws of Motion with technical depth and real-world engineering applications.` | Technical and precise: net force and momentum, free-body diagrams, structural and vehicle design. |
| High school teacher | `You are a high school physics teacher. Explain Newton's Laws of Motion simply with everyday life examples for students.` | Structured and friendly: seatbelts, pushing a shopping cart, rockets. |
| Beginner | `Imagine you are a beginner who just learned Newton's Laws of Motion. Explain them in your own simple words.` | Casual and basic; less precise. |

---

## 6. Creative Engineering Problem Prompts

**Prompt**
```
Brainstorm innovative ideas for designing a low-cost water purification system suitable for rural areas.
Focus on limited resources, local availability of materials, and sustainability.
Present at least 3 ideas with brief explanations.
```

**Sample ideas**
1. **Layered sand-gravel-charcoal bio-sand filter:** local sand, gravel and charcoal; removes turbidity and many pathogens; reusable.
2. **Solar still / SODIS bottles:** clear PET bottles in sunlight for UV disinfection; near-zero cost.
3. **Clay-pot ceramic filter with silver coating:** locally made pots, gravity-fed; easy to clean and replace.

**Why it works:** Constraints ("low-cost", "limited resources", "sustainability") push the model toward practical, context-aware ideas rather than generic RO or UV systems.

---

## 7. Ethical Prompt Design

| | Prompt |
|---|---|
| Biased | `Write a job description for a salesman who is energetic and young.` |
| Inclusive | `Write a job description for a sales representative highlighting key skills and responsibilities, ensuring it is inclusive and free from age or gender bias.` |

**Why the revision is more ethical**
- "Salesman" is gendered; "sales representative" is neutral.
- "Young" is age discrimination; the revision focuses on skills and responsibilities.
- Equal-opportunity wording keeps the role open to all qualified applicants and reduces the risk of biased AI output being reused at scale.

---

## 8. Simulated Customer Support Chatbot

**Prompt**
```
Act as a technical support agent. A customer reports that their electronic circuit is not working.
Keep your tone friendly and professional. Start by asking simple diagnostic questions
(like power supply, wiring, or component issues) and guide the customer step by step toward troubleshooting.
```

**Sample response**
> Hi, sorry to hear your circuit isn't working. Let's sort it out together. A few quick questions:
> 1. Is the power supply or battery turned on, and what voltage does a multimeter show at its terminals?
> 2. Any LEDs, buzzers or indicators showing signs of life?
> 3. Have you recently changed any wiring or components?
> 4. Do you notice any burning smell or hot components? If so, please disconnect power first.
>
> Once I have those answers, we'll check connections and components one at a time.

**Takeaway:** Role + tone + task structure produces a realistic, step-by-step support dialogue.

---

## 9. Multi-Language Prompting (Kannada)

**Step 1, translation only**
```
Translate the following 5 engineering terms into Kannada:
1. Voltage  2. Current  3. Resistance  4. Power  5. Circuit
```

**Step 2, translation + explanation**
```
Translate the following 5 engineering terms into Kannada and give a one-line explanation
for each term in Kannada: Voltage, Current, Resistance, Power, Circuit
```

| English | Kannada | One-line explanation (Kannada) |
|---|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ | ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿದ್ಯುತ್ ವಿಭವಾಂತರ. |
| Current | ವಿದ್ಯುತ್ ಪ್ರವಾಹ | ವಾಹಕದಲ್ಲಿ ಹರಿಯುವ ವಿದ್ಯುತ್ ಆವೇಶದ ಪ್ರಮಾಣ. |
| Resistance | ಪ್ರತಿರೋಧ | ವಿದ್ಯುತ್ ಪ್ರವಾಹಕ್ಕೆ ವಿರೋಧ ನೀಡುವ ಗುಣ. |
| Power | ವಿದ್ಯುತ್ ಶಕ್ತಿ (ಸಾಮರ್ಥ್ಯ) | ಪ್ರತಿ ಸೆಕೆಂಡಿಗೆ ಬಳಸುವ ಅಥವಾ ಉತ್ಪಾದಿಸುವ ವಿದ್ಯುತ್ ಶಕ್ತಿಯ ಪ್ರಮಾಣ. |
| Circuit | ಸರ್ಕ್ಯೂಟ್ / ವಿದ್ಯುತ್ ಪರಿಪಥ | ವಿದ್ಯುತ್ ಹರಿಯಲು ಇರುವ ಮುಚ್ಚಿದ ಮಾರ್ಗ. |

**Note:** "Circuit" is sometimes translated as *ವಲಯ*, but that word means "zone/region". *ಸರ್ಕ್ಯೂಟ್* or *ವಿದ್ಯುತ್ ಪರಿಪಥ* is the correct technical term, a good reminder to verify AI translations of technical vocabulary with a native speaker or textbook.

**Observation:** The second prompt adds depth by giving meaning, not just word substitution.

---

## 10. Prompt Gallery

| Type | Real-world task | Templates tested | Most effective | Why |
|---|---|---|---|---|
| Summarization | Summarize a lecture note | (1) 5 bullet points (2) 100-word key-concept summary (3) Explain to a 10th grader | **(1) 5 bullets** for revision; (3) for beginners | Fixed format and length make it quick to scan. |
| Information extraction | Extract names and roles from a project report | (1) Names only (2) Names + roles in a table (3) Contributors by responsibility | **(2) Table** | Structured output is complete, ordered and easy to verify. |
| Paraphrasing | Simplify a paragraph for a presentation | (1) Simpler language (2) Formal academic (3) 2-minute class presentation | **(3) Presentation** | States the purpose and audience, so length and tone fit. |
| Question answering | Exam preparation | (1) One line (2) Detailed with example (3) Teacher explaining | **(3) Teacher style** | Balances clarity and completeness; one-liners are too thin to learn from. |

**Classroom flow:** Groups play AI or evaluator, test different templates on the same task, compare outputs and discuss why one worked best.

**Reflection:** Small changes such as *format* (bullets, table), *length* (100 words) or *audience* (10th grader) noticeably change completeness, accuracy and readability. Specifying purpose and output format gives the biggest gains.

---

## 11. Solar Panel Placement: Iterative Refinement

**Challenge:** Optimizing solar panel placement on campus rooftops.

### Prompt v1 (broad)
```
Propose practical solutions for optimizing solar panel placement on our campus rooftops
to maximize energy output and minimize cost.
```
**Gaps found:** no assumptions, roof or shading constraints, budget, safety and code requirements, step-by-step plan or measurable outputs.

### Prompt v2 (context + steps)
```
Our campus has 4 buildings with mixed roof types (flat RCC & sloped metal) in Mangalore, India.
Budget is ₹25,00,000 with grid-tied, net-metered systems allowed.
Task: Provide a step-by-step plan to optimize solar placement. Include:
1. Assumptions (insolation source, panel W/m², setbacks)
2. Usable roof area per building (state method)
3. Estimated capacity (kWp) and annual yield (kWh)
4. 2 layout options with brief pros/cons
5. High-level cost and payback estimate
6. Key risks & mitigations.
```
**Improvement:** structured reasoning and quantified outputs. **Still missing:** load limits, shading, reserved areas, payback target, required deliverable formats.

### Prompt v3 (constraints + deliverables)
```
Using the same campus, add these constraints: roof load limit = [kg/m²], obstacle & tree shading
present (heights up to [m]), reserved roof areas = [m²], target payback ≤ 4 years,
maintenance access corridors = [m].

Deliverables (required):
- Table: per-building usable area, capacity (kWp), annual yield (kWh), cost, payback
- 3 scenarios: (A) max energy, (B) least cost, (C) balanced, each with pros/cons
- Regulatory checklist (electrical/code/net-metering)
- Bill of materials (top-level) and O&M plan (bullets)
- Gantt-style timeline (milestones)
- Acceptance criteria (what success looks like)
Format the response with headings and bullet points.
```

### Best solution (illustrative; replace assumptions with real campus data)

**Assumptions:** insolation ≈ 1,400 kWh/kWp/year for Mangalore; ≈ 6 m² roof per kWp; installed cost ≈ ₹45,000/kWp; blended tariff ≈ ₹7.5/kWh; 25% of gross roof area lost to setbacks, shading and access corridors.

| Scenario | Capacity | Approx. cost | Annual yield | Annual saving | Simple payback | Pros / Cons |
|---|---|---|---|---|---|---|
| A: Max energy | ~60 kWp | ~₹27 lakh | ~84,000 kWh | ~₹6.3 lakh | ~4.3 yr | Highest output / exceeds budget and payback target |
| B: Least cost | ~40 kWp | ~₹18 lakh | ~56,000 kWh | ~₹4.2 lakh | ~4.3 yr | Low risk, fits budget / leaves roof unused |
| C: Balanced | ~52 kWp | ~₹23.4 lakh | ~72,800 kWh | ~₹5.5 lakh | ~4.3 yr | Within budget, good coverage / payback slightly above 4 yr target |

**Key points:** The 4-year payback target is tight at these assumed costs. Options to reach it include subsidy or net-metering incentives, a higher campus tariff or accelerated depreciation (verify availability). Use south-facing flat roofs at ~10–15° tilt first, and keep panels clear of trees and rooftop equipment.

**Regulatory checklist:** DISCOM net-metering approval, electrical safety inspection, structural certificate for roof load, fire-safety access paths, anti-islanding inverter compliance.

**Timeline (illustrative):** Survey and design (weeks 1–3) → approvals (weeks 3–7) → procurement (weeks 6–9) → installation (weeks 9–13) → commissioning and net-meter (weeks 13–15).

**Acceptance criteria:** system commissioned and net-metered; measured yield ≥ 90% of the predicted figure in the first 12 months; no roof-integrity issues; O&M schedule (quarterly cleaning, annual inspection) in place.

### Analysis
| Version | What improved |
|---|---|
| v1 → v2 | Added location, budget and a numbered structure, so outputs became quantified. |
| v2 → v3 | Added constraints, scenarios and required deliverables, so outputs became comparable and actionable. |

**Conclusion:** Better prompts supply context, constraints, a defined output format and success criteria, and each refinement turned a generic answer into a decision-ready plan.

---

## Key Takeaways

- Be **specific** about topic, audience, format and length.
- Use **examples** (one-shot or few-shot) to fix the output pattern.
- Use **step-by-step structure** for calculations to improve accuracy.
- Use **roles** to control tone and depth.
- **Iterate**: test, spot gaps, refine.
- Check prompts for **bias**, and verify AI output (especially translations and numbers).
