# Wasil (واصل) — AI Assistant for Public Transit Passengers

A training AI agent that helps passengers of **Darb** (درب), a **fictional** transit authority, in Arabic and English. Wasil checks trip status, explains fare and refund policies with source citations, and creates complaint tickets in a simulated environment.

> **Training prototype.** Darb is a fictional authority. All trips, policies, and complaints are **synthetic data**. The project runs on a scripted simulator, so **no API key is required**.

**Program:** Building AI Agent Systems (بناء أنظمة وكلاء الذكاء الاصطناعي) — SDAIA Academy, based on the AE-203 labs
**Author (individual work):** Fai Nasser Almuteb
**Final version:** [v1.0](https://github.com/faii2ifi/Fai-almuteb-Building-AI-Agent-Systems-SDAIA/releases/tag/v1.0)

---

## 1. Project Idea, Problem, and Scope

### The problem
A passenger may write: *"My trip was delayed yesterday, do I qualify for a refund? I also want to file a complaint."*
This one message contains three separate jobs:

1. Identify the trip and verify what happened (trip data)
2. Check the refund conditions (policy documents)
3. Register a complaint (complaint log)

If an assistant relies on fluent wording alone, it may state a condition the policy does not support, or tell the passenger a complaint was filed when the registration actually failed.

### The solution
Wasil combines trip lookup, policy search, and ticket creation in one experience. It reports the result of each action separately, so the passenger knows what succeeded, what failed, and what is still needed.

### Who benefits
| Beneficiary | Value |
|---|---|
| Passengers | Ask in natural language (Arabic or English) and get a clear answer or action result |
| Customer service team | Clearer escalations with the reason and minimum required details |
| Operating authority | Test how well repetitive inquiries can be automated |
| Technical team | Track the effect of changes to instructions, tools, and retrieval settings |

### Scope
**What Wasil does**
- Understands the request: extracts route, date, complaint type, and refund request; asks for clarification when something important is missing
- Checks trip status with the `get_trip_status` tool
- Explains policies using RAG, with verifiable source IDs
- Creates complaint tickets with the `create_ticket` tool and returns the ticket reference on success
- Abstains or guides the passenger when evidence is weak or a tool fails

**Out of scope:** real financial transactions, integration with real ticketing systems, and public deployment.

---

## 2. How It Works

```
Receive message → Validate data → Call tool → Retrieve evidence → Return result
```

1. **Receive and understand:** extract structured fields from the passenger's message
2. **Validate:** check the fields before sending them to any tool; limited repair for structure errors, clarification for missing information
3. **Call the right tool:** trip status or ticket creation, within a maximum number of steps
4. **Retrieve evidence (RAG):** search policy documents and answer with source IDs; abstain if evidence is insufficient
5. **Return the result:** state what was verified, what the tool recorded, and what is still needed

The project also compares a **fixed workflow** with a **bounded agent loop** on the same cases.

---

## 3. Requirements and Setup

**Requirements**
- Python 3.10+
- Dependencies listed in `requirements.txt` (including FastAPI)
- No API key, paid plan, or GPU

**Install**
```bash
git clone https://github.com/faii2ifi/Fai-almuteb-Building-AI-Agent-Systems-SDAIA.git
cd Fai-almuteb-Building-AI-Agent-Systems-SDAIA
pip install -r requirements.txt
```

**Run the service**
```bash
# Replace with the exact command from your Lab 4.4 generated run instructions
uvicorn student_service:app --reload
```

**Endpoints**
| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Service status, team name, and run mode |
| POST | `/ask` | Send a passenger question and receive the result |

---

## 4. Example Requests and Responses

> Replace the example responses below with your **actual outputs** from the running service.

**Policy question (English)**
```json
POST /ask
{ "message": "What is the refund policy for a delayed trip?" }
```
Expected behavior: explains the refund condition found in the policy and includes the source ID.

**Trip status + complaint (Arabic)**
```json
POST /ask
{ "message": "تأخرت رحلتي أمس، هل أستحق استردادًا؟ وأريد تسجيل شكوى" }
```
Expected behavior: if the route is missing, Wasil asks for the route or trip number. Once identified, it checks the trip status, explains the refund condition with its source, and returns the ticket reference if registration succeeds.

**Abstention case**
```json
POST /ask
{ "message": "Will Darb give me a refund for a trip I took last year?" }
```
Expected behavior: when the policy documents do not give enough evidence, Wasil does not decide. It states what is missing and guides the passenger to the support channel.

> In the training scenario, relative dates are resolved against the reference date **15 November 2026**, so "yesterday" means 14 November 2026.

---

## 5. Tests, Results, and Limits

**Run the tests**
```bash
python -m pytest -q verify_service.py
```

**Evaluation set:** at least 40 reference cases (15 data extraction, 10 tool calls, 15 policy answers). See `/eval`.

**Results summary** *(fill in from your own runs)*
| Measure | Result |
|---|---|
| Evaluation cases passed | X / Y |
| Abstention threshold used | Z |
| Maximum agent steps | N |
| Tool success / failure cases | ... |
| Citation correctness | ... |
| Estimated cost per 1,000 requests | ... (educational estimate; assumptions in `/docs`) |

**Limits**
- Runs on a scripted simulator with synthetic data; results reflect behavior on training samples only
- Cost figures are educational estimates
- Before any real deployment: test with a live model, verify trip and policy sources, define ticket-creation permissions, and measure impact on real operations

---

## 6. Repository Structure

```
├── README.md              # Overview, setup, results, limits
├── docs/                  # Technical documentation and settings effects
├── student_service.py     # FastAPI service: /health and /ask
├── project.json           # Team settings (instructions, step limit, abstention threshold)
├── requirements.txt       # Dependencies
├── eval/                  # Evaluation cases and run results
├── tests/                 # Service, tool, and safety tests
├── checkpoints/           # Wasil_Day1.zip ... Wasil_Day4.zip
└── .gitignore
```

Technical details (components, request flow, tool inputs/outputs, retrieval, abstention rules, error handling, and the effect of each setting) are in [`/docs`](docs/).

---

## 7. Course Labs and My Contribution

This project is built on the SDAIA Academy **AE-203** course labs:
- Course reference repository: https://github.com/SDAIAAcademy/ae-203
- SDAIA Academy on GitHub: https://github.com/SDAIAAcademy
- Student workspace used: https://almiyead-rgb.github.io/wasil-ae203-student-labs/

**Used from the labs:** the 16 Colab labs and the supplied simulator, tool, and service components.

**My contribution** *(edit to match your work)*
- Wasil's identity and instruction versions (Day 1)
- Step limit chosen: N, with the effect on ticket creation (Day 2)
- Abstention threshold chosen: Z (Day 3)
- Evaluation, safety checks, and final service export (Day 4)

---

## Security Note

No access keys or real personal data are included in this repository or its Git history.
