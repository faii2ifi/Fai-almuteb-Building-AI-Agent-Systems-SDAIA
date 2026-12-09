# Fai-almuteb-Building-AI-Agent-Systems-SDAIA
Wasil · fai

Build Wasil, a training assistant for the fictional Darb transit service, in four days. Each day adds to the same project, from a first prompt to a tested, runnable FastAPI service.

Author: Fai Nasser Almuteb Program: SDAIA Academy · AE-203 Tags: sdaia ai-agents rag fastapi google-colab llm-evaluation

Repository: https://github.com/faii2ifi/Fai-almuteb-Building-AI-Agent-Systems-SDAIA Course workspace: https://almiyead-rgb.github.io/wasil-ae203-student-labs/

What you need
A browser
A Google account (Colab and Drive)
A GitHub account (team repository)
The labs run on a CPU runtime with synthetic training data and a scripted simulator. No API key, paid plan, or GPU is required.

Learning path
Day	Topic	What you build
1	Prompts & reliability	Wasil's identity, two instruction versions tested, retries and fallback for temporary failures
2	Schemas, tools & workflows	A valid structured request, a validated tool call, and a fixed workflow compared with a bounded agent loop
3	Retrieval, citations & abstention	Search over policy excerpts, cited evidence, and abstaining when evidence does not support an answer
4	Evaluation, safety & service	Two configurations compared, safety checks, and an exported runnable FastAPI service

Labs
Day 1: 1.1 Tokens and cost · 1.2 Three API response shapes · 1.3 Versioned prompt templates · 1.4 Retries and fallback

Day 2: 2.1 Structured extraction · 2.2 Repair and fallback · 2.3 Calling a validated tool · 2.4 Workflow vs. agent

Day 3: 3.1 Chunking policies · 3.2 Search and retrieval · 3.3 Citations · 3.4 When to abstain

Day 4: 4.1 Evaluation set · 4.2 Calibrate the grader · 4.3 Safety checks · 4.4 Serve and export the project

Notebooks live in labs/student/. Open them from the workspace site, or start with Lab 1.1 in Colab.
Getting started
Sign in with your own Google and GitHub accounts.
Create one team repository and initialize it with a README. Follow your instructor's visibility instructions. Never upload keys or real data.
Open the student Colab copy. Choose File → Save a copy in Drive, select CPU, and run from the first cell.
Practice saving. Download the checkpoint to your device, then record your progress with a GitHub commit.
A notebook saved in Drive does not keep files from the Colab runtime. Download each day's handoff ZIP before closing the session.
Two ways to work
Separate labs (default). Use the 16 individual notebooks. Each day ends with a handoff ZIP that you upload in the next day's final lab:

Wasil_Day1.zip → Wasil_Day2.zip → Wasil_Day3.zip → Wasil_Day4.zip

Day 4 also needs three evidence files: Wasil_D4_A.json, Wasil_D4_B.json, Wasil_D4_C.json.

One notebook. Keep a single Drive copy for the whole course. No ZIP transfers between days. See ONE_NOTEBOOK.md or open Wasil_One_Notebook.ipynb.

Do not combine the two routes.

Daily commits
Use the same team repository all four days. A commit saves your work in GitHub; downloading a ZIP does not.

Day	Commit message example
1	Day 1: Record prompt tests
2	Day 2: Record tool and step-limit tests
3	Day 3: Record retrieval and abstention checks
4	Day 4: Add final Wasil project
Add a short line to the Progress log in your team README each day: what did you build and verify?

Detailed guide (Arabic): SUBMISSION.md

Final submission (Day 4)
Export. In Lab 4.4, upload Wasil_Day3.zip with the three Day 4 JSON files and download Wasil_Day4.zip.
Extract and commit. Upload the files and folders from the ZIP to your team repository, keeping paths. Keep your progress log and add the generated run instructions to your README. Do not submit a ZIP-only repository.
Verify. Check project.json, runs.jsonl, evidence/, the service, and its tests:
pip install -r requirements.txt
python -m pytest -q verify_service.py
Tag the final commit as v1.0 in GitHub Releases.
Send your repository URL, the v1.0 link, and the actual Wasil_Day4.zip through your instructor's channel.
Details: SUBMISSION.md

Dataset
The project uses only synthetic training data about the fictional Darb transit service, so no real or personal data is involved.

Policy excerpts: short Darb policy texts used for chunking, search, citations, and abstention (Day 3).
Evaluation set: a fixed benchmark of 42 cases used to compare two configurations and run safety checks (Day 4).
Scripted simulator: replaces a live model API so the labs run without a key.
Results on this data are training observations, not evidence of performance on new data.

Repository
Path	Contents
fai_almuteb_building_ai_agent_systems.ipynb	My project notebook: open on GitHub
labs/student/	The 16 separate lab notebooks (course material)
labs/one-notebook/	The single-notebook route
glossary/	Bilingual (English/Arabic) daily glossaries
RUN_RESULTS.md	Reference results for all 16 labs
SUBMISSION.md	Detailed Arabic submission guide
ONE_NOTEBOOK.md	One-notebook guide

Reference material
Reference runs: RUN_RESULTS.md shows observed results for all 16 labs. Use them to compare, not as a grade. On the training benchmark, the default final comparison observed 37/42 at threshold 6 and 36/42 at threshold 4. These are scripted training data observations, not evidence of performance on new data.
Glossaries (English + Arabic): Day 1 · Day 2 · Day 3 · Day 4
Course reference: SDAIA AE-203

roubleshooting
Problem	Fix
Colab link will not open	Download the .ipynb from the lab's Notebook file link, then use File → Upload notebook in Colab.
Session reset or ZIP missing	Run setup in a fresh session and rerun the last export lab.
"Expected the day … checkpoint"	Lab 2.4 expects Day 1; Lab 3.4 expects Day 2. Renaming a ZIP does not change its contents.
Day 4 says files are missing	In the final cell, select the Day 3 ZIP and all three Day 4 JSON files at once. Rerun Labs 4.1–4.3 if a JSON is missing.


Progress log

Day 1: Built Wasil's identity prompt, tested two instruction versions, and added retries and fallback for temporary failures.

Day 2:  Created a validated structured request and tool call, and compared a fixed workflow with a bounded agent loop.

Day 3:  Built retrieval over policy excerpts with citations, and made Wasil abstain when evidence was weak.

Day 4: Compared two configurations, ran safety checks, and exported the FastAPI service with tests passing.

