# [Conventions]

### Branch Name Convention
ex) feat/user-auth-error
|Type|feature|
|------|---|
|feat|Add a new feature|
|fix|Fix a bug|
|hotfix|Fix an **urgent** bug|


### Commit Message Convention
ex) feat; create login page
|Type|feature|
|------|---|
|feat|Add a new feature|
|fix|Fix a bug|
|refactor|Refactor code (no change in behavior, only internal structure)|
|style|Change code style (formatting, adding/removing semicolons, etc.)|
|docs|Update documentation (e.g., README, comments, etc.)|
|test|Add or update test code|
|chore|Update build settings, package manager settings, etc.|


---
# [Meeting Logs]

---

<details>
<summary> Date: 2025-09-25</summary>

## Meeting Goal
- Define detailed tasks and deadlines for the MVP phase
- Finalize logging, communication, and branching strategies
- Review current prototype and assign conversion tasks
- Share key research findings and discuss their implications

## Key Discussion Points & Action Items

### 1. Task & Deadline Planning
- ✅ Set deadlines for each task and ensure accountability.
- ✅ Decide on logging format and tool stack for task management.
  - Options discussed:
    - a. Notion, Git – possible double tracking  
    - b. Slack, Discord, KakaoTalk – too fragmented → need consolidation

---

### 2. Prototype Review & Next Steps
- **Current version review:** Shared screen to demonstrate existing features – `Junha`  
- Plan to deliver `.zip` version to team members if needed.

**Next steps:**  
- ✅ Build **wireframe** – `Junha`

---

### 3. Paper Review & Insights
- Discussed current research direction and insights.  
- **Key points shared:**
  - “Total duration” feature in existing research is **not relevant** for our project.
  - How to **personalize speech habits/characteristics**? (e.g., normalization by speaker)
  - During signup, consider collecting **personal questions** that don’t add difficulty but allow personalization.
  - Define **value metrics per feature** (importance and impact).
  - Most research is **English-centric** — plan small **beta tests with students** for contextual validation.

---

### 4. Git Workflow & Branching Plan
- **Branch structure:**  
  - `main` → split into `front/` and `back/` folders → each folder contains feature-specific branches.  

- **Front-end plan:**  
  - Create feature branches and incrementally push Kotlin-converted code.  
  - Use `pre-commit` for code formatting and style checks.

- **Back-end plan:**  
  - `9/25 (Thu)` – Push initial Django project version  
  - `9/26 (Fri)` – Pull updates and set up pre-commit hooks  

---

## Decisions & Next Steps
- 📍 Consolidate communication and logging tools to avoid fragmentation.
- 📍 Continue Kotlin conversion and wireframe building in parallel.
- 📍 Review signup flow and personalization approach based on research insights.
- 📍 Beta test the system with a small student group for qualitative feedback.


</details>

---

<details>
<summary> Date: 2025-09-19</summary>

## Meeting Goal
- Validate the **core idea at MVP level**
- Finalize initial development and research directions
- Define goals and responsibilities for **Iteration 1**

## Key Discussion Points & Action Items

### 1. Project Setup & Management
- **Branching Strategy** – `Junha` (1.5hr)  
  - Define main branches: `main`, `dev`  
  - Establish naming rules for feature, bugfix, and release branches
- **GitHub Commit Bot Setup** – `Junha` (1.5hr)  
- **GitHub Issue Format Setup** – `Jiho` (0.5hr)  
- **GitHub Wiki Template Setup** – `Jiho` (0.5hr)  
  - Prepare templates for Requirements & Specifications  
- **Commit Message & PR Convention** – `Junha`  
  - Examples: `feat: add new feature`, `fix: typo`

---

### 2. Research & Technology Review
- **Literature Review – Signal Processing for Verbal Response Analysis** – `Suhan`, `Junyoung` (4hr)  
- **Research on AI Interviews & Follow-up Question Techniques** – `Doyeon` (4hr)  
- **Speech Processing (ARS) Technology Review** – `Jiho` (4hr)  
  - Includes Speech-to-Text capabilities  
- **Speech Processing Prototype Development** – `Suhan`, `Doyeon` (4hr)  
- **Metric Definition** – Team discussion on how to track progress and measure outcomes

---

### 3. Early Prototype Design
- **Core Flow Sketch (Figma)** – `Jiho` (3hr)  
  - Flow: “Microphone → Question → Read Answer → Follow-up Question”  
- **Basic Wireframe Design** – `Jiho` (3hr)  
- **DB Architecture Design (RDS + S3)** – `Suhan` (3hr)  
  - End-to-end flow: Android ↔ Django ↔ LLM API ↔ TTS  
- **ERD Design (Q&A Log Model)** – `Junyoung` (2hr)  
  - Entities: User, Question, Answer, Log

---

### 4. Code Quality & Workflow Setup
- **Linter / Formatter Setup** – `Junyoung` (0.5hr)  
- **Pre-commit Workflow Setup** – `Junyoung` (0.5hr)

---

### 5. Documentation & Deliverables
- **Requirements & Specifications Drafting** – `Junha` (2hr)  
- **Design Documentation (Post-Iteration)** – `Jiho` (2hr)  
- **Iteration 1 Presentation Material** – `Junha` (3.5hr)  
  - Include front-end screens, Django code based on ERD  
  - Demonstrate prototype results based on literature review or initial tests

---

## Decisions & Next Steps

- 📍 **Kickoff Meeting:** Scheduled for next Tuesday  
- 📍 **Iteration 1 Goal:** Deliver a functional MVP to validate the core idea  
- 📍 **Future Iterations (2–5):** Will focus on expanding functionality and improving system sophistication  


 

</details>

---