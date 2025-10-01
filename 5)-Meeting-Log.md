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