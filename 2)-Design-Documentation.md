## 0. Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)
  - [2.1 System Architecture](#21-system-architecture)
  - [2.2 Class Diagrams & Data Models](#22-class-diagrams--data-models)
- [3. Implementation Details](#3-implementation-details)
  - [3.1 Backend API (ver.2)](#32-backend-api-ver2)
    - [Auth API](#auth-api)
    - [Assignment API](#assignment-api)
    - [Quiz API](#quiz-api)
    - [Personal Assignment API](#personal-assignment-api)
    - [Student API](#student-api)
    - [Class API](#class-api)
    - [Message API](#message-api)
    - [Subject API](#subject-api)
    - [Progress Report API](#progress-report-api)
    - [Error Codes](#error-codes)
- [4. Testing Plan (Iteration 3+)](#4-testing-plan-iteration-3)
  - [4.1 Unit Testing & Integration Testing](#41-unit-testing--integration-testing)
  - [4.2 Acceptance Testing](#42-acceptance-testing)
- [5. External Libraries](#5-external-libraries)

## 1. Document Revision History
| Version | Date       | Message              |
|---------|------------|----------------------|
| 0.1     | 2025-10-02 | Initial draft created |
| 1.1     | 2025-10-14 | Update api specification |
| 1.2     | 2025-10-14 | Add Table of Contents |
| 1.3     | 2025-10-16 | Update Testing Plan & ERD|
| 1.4     | 2025-10-16 | Update Frontend class diagram|
| 2.1     | 2025-10-23 | Update Testing Plan|
| 2.2     | 2025-10-30 | Update API specification(ver.2) | 
| 2.3     | 2025-10-30 | Update ERD & Data models|
| 2.4     | 2025-10-30 | Update architecture diagram |
| 2.5     | 2025=11-01 | Update Iter3 final ERD & API specification(ver.2) |
| 2.6     | 2025-11-02 | Update Testing Plan & Results |
| 2.7     | 2025-11-09 | Added detailed architecture, data flow, and DevOps specifications |

---

## 2. System Design
### 2.1 System Architecture
- **Frontend**: Jetpack Compose + Retrofit
- **Backend**: Django + MySQL  
- **AI API**: ChatGPT API & Google Cloud STT API
- **Pattern**: Client–Server with API integration  

#### Runtime Components

| Layer | Component | Responsibility | Tech Stack | Observability |
|-------|-----------|----------------|------------|---------------|
| Presentation | Android App (Jetpack Compose) | Render dashboards, offline caching, microphone capture, local analytics | Kotlin, Compose, Hilt, Room | Firebase Crashlytics, Timber structured logs |
| API Gateway | Nginx + Gunicorn | TLS termination, rate limiting, static asset caching | Nginx, Gunicorn | Prometheus exporter, request tracing headers |
| Application | Django services (`accounts`, `courses`, `assignments`, `questions`, `reports`, `submissions`, `feedbacks`) | Role-based access, orchestration of AI pipelines, PDF parsing, quiz lifecycle | Python 3.12, Django REST Framework, Celery | Sentry, OpenTelemetry traces, health-check endpoints |
| Data | MySQL (RDS) + Redis | Persist transactional data, cache hot datasets (subjects, curriculum codes, dashboard aggregations) | MySQL 8, Redis 7 | AWS CloudWatch metrics, slow query log alerts |
| AI Worker | Celery workers + GPU/TPU endpoints | STT processing, prompt generation, evaluation scoring, tail-question chaining | Celery, FastAPI microservice for inference, OpenAI GPT-4 Turbo, Google Cloud STT | Custom metrics (latency, confidence), model drift monitoring |
| Storage | AWS S3 | Store PDFs, audio artifacts, generated reports | S3 Intelligent-Tiering | Object access logs, lifecycle policies |

#### Deployment Topology
- **Environments**: `dev` (feature flags, mocked external services), `staging` (full integration, nightly data refresh), `production` (multi-AZ, blue/green deployments).
- **Network Segmentation**: Private subnets for application and database tiers; public subnet only exposes load balancer; VPC peering with AI microservice.
- **Secrets Management**: AWS Secrets Manager with automatic rotation; short-lived IAM roles for worker nodes; no secrets checked into repo.
- **CI/CD**: GitHub Actions → automated tests → Docker build → security scanning → staging deploy → manual approval → production rollout with canary 10% traffic shift.

#### Data Flow Overview
1. Teacher uploads PDF → file stored temporarily in S3 pre-signed location → background job extracts text, chunks semantic sections, and generates AI summary/questions.
2. Students launch quiz → mobile app fetches assignment metadata and preloads question queue from `/personal_assignments/next`.
3. Student records response → audio chunk encrypted and uploaded → STT job transcribes (Google Cloud) → Django processes transcript, prompts GPT for evaluation and tail question.
4. Results stored in `submissions` with correctness, certainty, timestamps → push notifications issued via Firebase.
5. Teacher dashboards aggregate progress using materialized views refreshed by Celery beat tasks every 15 minutes.

#### Adaptive Feedback Pipeline
1. **Feature Extraction (`extract_all_features`)**: Runs Google STT, prosodic analysis (`extract_acoustic_features`), and semantic coherence metrics (`extract_features_from_script`). Acoustic cues (pause ratios, f0 slope, silence %) and semantic embeddings feed downstream models, embodying Hasan et al.’s affect perception requirements.
2. **Confidence Inference (`run_inference`)**: XGBoost regression produces a continuous certainty score (1–8) and letter grade from the multimodal feature vector, following Pelánek & Jarušek’s guidance to combine behavioral and linguistic signals.
3. **Semantic Planner (`planner_node`)**: A temperature-0 GPT-4o-mini call with minimal JSON prompt returns `{"is_correct": true|false}` based solely on meaning equivalence between model answer and transcript, tolerant of ASR artifacts.
4. **Rule-based Routing (`decide_bucket_confidence`)**: Correctness × confidence yields buckets A–D with configurable high/low threshold (default 3.45). This enforces the four-quadrant scaffold aligned with Abar et al.’s ZPD scaffolding findings.
5. **Strategy Selection (`decide_plan`)**: Adjusts follow-up frequency by bucket and `recalled_time`; high-performing learners can graduate to correctness-only responses after repeat success.
6. **Tail Question Actor (`actor_node`)**: Bucket-specific strategy strings plus few-shot exemplars guide GPT to emit concise Korean JSON payloads (topic, question, model answer, explanation, difficulty). Sanitizers enforce JSON validity and strip LaTeX/backslash artifacts for real-time use.
7. **State Graph Orchestration (`langgraph.StateGraph`)**: Planner → derive → actor/only_correct nodes compiled once and invoked via `generate_tail_question()`, enabling deterministic flows and granular unit tests.

| Bucket | Planner Verdict | Confidence Range | Strategy Focus | Actor Difficulty |
|--------|-----------------|------------------|----------------|------------------|
| A | Correct | ≥ high_thr | Enrichment / cross-concept transfer | hard |
| B | Correct | < high_thr | Reinforcement & confidence building | medium |
| C | Incorrect | ≥ high_thr | Misconception diagnosis & correction | medium |
| D | Incorrect | < high_thr | Foundational scaffolding & guided recall | easy |

#### External Integrations
- **OpenAI**: GPT-4 Turbo for quiz generation, scoring rubric alignment, and tail question creation; usage throttled via per-teacher quotas.
- **Google Cloud STT**: Enhanced phone model with domain-specific phrase hints to improve accuracy for science/maths terminology.
- **Firebase Cloud Messaging**: Real-time notifications for assignment publish, feedback delivered, report ready.
- **SendGrid**: Transactional emails (invitations, password reset, guardian reports) with localized templates.

<img src="https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-03/refs/heads/main/docs/images/architecture_diagram_iter3.png" width="800">

---

### 2.2 Class Diagrams & Data Models
- **Frontend**: Show class diagram (BookListPage, BookViewerPage, SummaryPage, QuizPage, SettingsPage).
![Class Diagram Front](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-03/main/docs/images/class%20diagram_front.png)
- **Backend**: Show service/entity structure.
![Class Diagram Back](https://github.com/snuhcs-course/swpp-2025-project-team-03/blob/main/docs/images/class%20diagram_backend.png)
- **Database**
![ERD_prototype](https://github.com/snuhcs-course/swpp-2025-project-team-03/blob/main/docs/images/ERD_iter3_final.png)
The following diagram illustrates an Entity Relationship Diagram (ERD) outlining the Django models for our tutoring and AI quiz service. Each entity corresponds to a key feature in the platform, and the relationships define how classes, assignments, and personalized learning are connected. Accounts are distinguished by role (student or teacher), and students register for classes through enrollments. Each class contains a foreign key to the subject. And assignments are created under these classes with structured deadlines and question sets. Materials such as PDFs can be attached to assignments for learning support. Students receive personalized assignments that track progress and completion, while individual questions include explanations, and model answers. Answers are stored with correctness and grading information, enabling both automatic evaluation and tail questions. Overall, schema enhances personalized learning by supporting classroom management, customized tasks, AI-based scoring, and continuous feedback.

#### Data Dictionary Highlights

| Table | Purpose | Key Columns | Notes |
|-------|---------|-------------|-------|
| `accounts_user` | Stores teacher & student identities | `id`, `email`, `role`, `display_name`, `locale`, `is_active` | Email unique; soft-delete tracked via `is_active` |
| `courses_courseclass` | Represents a class/cohort | `id`, `teacher_id`, `subject_id`, `name`, `start_date`, `end_date`, `max_capacity` | Derived column `student_count` maintained via trigger |
| `assignments_assignment` | Assignment metadata | `id`, `course_class_id`, `title`, `due_at`, `grade`, `rubric_id`, `status` | `status` enum: `DRAFT`, `PUBLISHED`, `CLOSED`, `ARCHIVED` |
| `questions_question` | Canonical question bank entry | `id`, `assignment_id`, `content`, `answer`, `difficulty`, `curriculum_code` | Supports multilingual content using translation table |
| `personal_assignments_personalassignment` | Assignment per student | `id`, `assignment_id`, `student_id`, `status`, `progress`, `accuracy`, `tail_depth` | Index on (`assignment_id`, `student_id`) for quick lookup |
| `submissions_submission` | Individual answer attempt | `id`, `personal_assignment_id`, `question_id`, `audio_url`, `transcript`, `is_correct`, `certainty_score`, `latency_ms` | Stores AI verdict + timestamps for analytics |
| `reports_progressreport` | Aggregated performance view | `id`, `class_id`, `student_id`, `overall_accuracy`, `achievement_statistics` (JSON) | Denormalized JSON for rapid dashboard rendering |
| `feedbacks_message` | Teacher ↔ student communications | `id`, `teacher_id`, `class_id`, `student_id`, `content`, `channel`, `delivered_at` | Channel enum: `IN_APP`, `EMAIL`, `PUSH` |

#### Derived Views & Materializations
- `vw_teacher_dashboard` aggregates assignments, submissions, accuracy per curriculum code; refreshed every 15 minutes.
- `vw_student_progress` surfaces streaks, completion rate, and recent tail questions; used by mobile dashboard.
- `vw_ai_usage_metrics` (JSON_EXTRACT) compiles prompt/response tokens, latency, and cost for audit & optimization.

#### Domain Events
- `AssignmentPublished`: triggers personal assignment creation, push notifications, and AI job scheduling.
- `SubmissionEvaluated`: records AI verdict, updates personal assignment status, emits analytics event to Kafka topic `analytics.submissions`.
- `StudentRemoved`: revokes class access, cancels pending assignments, notifies teacher & guardian.
- `ReportGenerated`: stores PDF location, queues email dispatch, logs compliance event.
- `FeedbackBucketAssigned`: captures correctness/confidence pair, chosen bucket, and LLM latency for observability dashboards.

---

## 3. Implementation Details
### 3.1 Backend API (ver.2)

**Authentication**
- JWT Token-based authentication
- Use `Authorization: Bearer <token>` header

**Response Format**
```json
{
 "success": boolean,
 "data": object | array | null,
 "message": string | null,
 "error": string | null
}
```

#### API Design Principles
- **Versioning**: Current base path `/api/v1/`; breaking changes require new version with sunset policy announced ≥ 2 iterations ahead.
- **Idempotency**: Mutating endpoints accept `Idempotency-Key` header; server stores recent keys for 24 hours to prevent duplicate submissions.
- **Validation**: Request serializers enforce field-level validation; error payload uses `VALIDATION_ERROR` code with per-field messages.
- **Pagination**: Collection endpoints default to cursor-based pagination (`?cursor=`) to maintain stable ordering for large datasets.
- **Rate Limiting**: Default 120 requests/min per user; bursts handled via Redis sliding window counter; 429 responses include retry headers.
- **Caching**: GET endpoints with static content (subjects, curriculum) leverage Redis caching with 1-hour TTL and ETag support.

#### Background Job Orchestration
- **Celery Queues**: `default` (fast API tasks), `ai_generation` (long-running GPT question generation), `reporting` (PDF exports), `notifications` (FCM/Email dispatch).
- **Scheduling**: Celery Beat triggers nightly report rollups, stale assignment cleanup, and AI accuracy drift checks.
- **Failure Handling**: Tasks retry up to 3 times with exponential backoff; failure escalated to Slack Ops channel with contextual payload (teacher id, assignment id).
- **Observability**: Flower dashboard exposed internally for worker health; metrics exported to Prometheus (queue length, success rate, P95 latency).

#### Tail Question Service (Code Modules)
- `submissions/utils/feature_extractor/*`: Audio ↔ text pipeline and semantic feature computation.
- `submissions/utils/inference.py`: XGBoost wrapper returning continuous confidence grade and letter bucket.
- `submissions/utils/tail_question_generator/generate_questions_routed.py`: Planner/actor LangGraph with bucket routing, reusable via `generate_tail_question()`.
- `submissions/views.py::AnswerSubmitView`: End-to-end orchestration—stores audio, extracts features, invokes inference, generates tail questions, and persists results with plan (`ASK` vs `ONLY_CORRECT`).
- Unit tests under `submissions/tests/test_answer_submit_view.py` and `test_feature_extractor.py` cover pipeline permutations, mocking LLM/stt when needed.

---

### Auth API

**1. Login**
**POST** `/auth/login/`

**Request Body:**
```json
{
  "email": "string",
  "password": "string"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "email": "hong@example.com",
    "display_name": "홍길동",
    "is_student": false,
    "role": "TEACHER"
  },
  "token": "jwt_token_string",
  "message": "성공",
  "error": null
}
```

**2. Signup**
**POST** `/auth/signup/`

**Request Body:**
```json
{
  "email": "string",
  "password": "string",
  "name": "string",
  "role": "TEACHER" | "STUDENT",
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "email": "hong@example.com",
    "display_name": "홍길동",
    "is_student": true,
    "role": "STUDENT",
  },
  "token": "jwt_token_string",
  "message": "성공",
  "error": null
}
```

**3. Logout**
**POST** `/auth/logout/`

**Response:**
```json
{
  "success": true,
  "message": "로그아웃 성공",
  "error": null
}
```

---

### Assignment API

**1. Get All Assignments**
**GET** `/assignments/`

**Query Parameters:**
- `teacherId` (optional): Teacher ID
- `classId` (optional): Class ID
- `status` (optional): Assignment status

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "title": "호흡 단원 과제",
      "description": "호흡 운동의 원리의 이해도를 평가하는 과제입니다.",
      "total_questions": 0,
      "created_at": "2025-10-25T08:35:32.359528Z",
      "visible_from": "2025-10-25T08:35:32.358516Z",
      "due_at": "2025-10-27T08:35:32.358519Z",
      "course_class": {
        "id": 1,
        "name": "과학 기초반",
        "description": "중등 과학을 예습하는 반입니다.",
        "subject": {
          "id": 4,
          "name": "과학"
        },
        "teacher_name": "김선생",
        "start_date": "2025-10-25T08:35:32.333397Z",
        "end_date": "2026-01-23T08:35:32.333400Z",
        "student_count": 2,
        "created_at": "2025-10-25T08:35:32.334289Z"
      },
      "subject": {
        "id": 4,
        "name": "과학"
      },
      "grade": "중학교 2학년"
    },
  ],
  "message": null,
  "error": null
}

```

**2. Get Specific Assignment**
**GET** `/assignments/{id}/`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "title": "호흡과 배설 단원 과제",
    "description": "호흡 운동의 원리와 배설의 과정의 이해도를 평가하는 과제입니다.",
    "total_questions": 0,
    "created_at": "2025-10-25T08:35:32.359528Z",
    "visible_from": "2025-10-25T08:35:32.358516Z",
    "due_at": "2025-10-27T08:35:32.358519Z",
    "course_class": {
      "id": 1,
      "name": "과학 기초반",
      "description": "중등 과학을 예습하는 반입니다.",
      "subject": {
        "id": 4,
        "name": "과학"
      },
      "teacher_name": "김선생",
      "start_date": "2025-10-25T08:35:32.333397Z",
      "end_date": "2026-01-23T08:35:32.333400Z",
      "student_count": 2,
      "created_at": "2025-10-25T08:35:32.334289Z"
    },
    "subject": {
      "id": 4,
      "name": "과학"
    },
    "materials": [
      {
        "id": 1,
        "kind": "pdf",
        "s3_key": "test_materials/assignment_1_respiration_excretion_combined.pdf",
        "bytes": 5304,
        "summary": "summary of pdf",
        "created_at": "2025-10-25T08:35:32.375206Z"
      }
    ],
    "grade": "중학교 2학년"
  },
  "message":"과제 상세 조회 성공",
  "error": null
}
```

**3. Create Assignment**
**POST** `/assignments/create/`

**Request Body:**
```json
{
  "title": "string",
  "class_id": 0,
  "grade": "string",
  "subject": "string",
  "description": "string",
  "due_at": "2024-01-15T09:00:00Z"
}
```

**Response:**
```json
{
  "success": true,
	"data":{
	  "assignment_id": 1,
	  "material_id": 5,
	  "s3_key": "pdf/2/1/7b92f88e-5cba-4b0d-9c83-7e1a12a9f22b.pdf",
	  "upload_url": "https://s3.ap-northeast-2.amazonaws.com/voice-tutor/...&X-Amz-Expires=36000&X-Amz-SignedHeaders=..."
	}
  "message":"과제 상세 조회 성공",
  "error": null
}
```

**4. Update Assignment**
**PUT** `/assignments/{id}/`

**Request Body:**
```json
{
  "title": "string",
  "description": "string",
  "total_questions": 0,
  "visible_from": "2025-10-25T09:57:48.143Z",
  "due_at": "2025-10-25T09:57:48.143Z",
  "grade": "string",
  "subject": {
    "name": "string"
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 2,
    "title": "수정된 이름",
    "description": "수정된 설명",
    "total_questions": 0,
    "created_at": "2025-10-25T08:35:32.362958Z",
    "visible_from": "2025-10-25T09:57:48.143000Z",
    "due_at": "2025-10-25T09:57:48.143000Z",
    "course_class": {
      "id": 2,
      "name": "초등 수학 심화반",
      "description": "초등 수학을 심화 학습합니다.",
      "subject": {
        "id": 3,
        "name": "수학"
      },
      "teacher_name": "김선생",
      "start_date": "2025-10-30T08:35:32.333404Z",
      "end_date": "2026-02-02T08:35:32.333405Z",
      "student_count": 1,
      "created_at": "2025-10-25T08:35:32.337103Z"
    },
    "subject": {
      "id": 6,
      "name": "string"
    },
    "materials": [
      {
        "id": 2,
        "kind": "pdf",
        "s3_key": "test_materials/assignment_2_math_functions.pdf",
        "bytes": 755,
        "summary": "summary",
        "created_at": "2025-10-25T08:35:32.377896Z"
      }
    ],
    "grade": "string"
  },
  "message": "과제 수정 성공",
  "error": null
}
```

**5. Delete Assignment**
**DELETE** `/assignments/{id}/`

**Response:**
```json
{
  "success": true,
  "data": null,
  "message": "과제 삭제 성공",
  "error": null
}
```

**6. Check S3 pdf upload**
**POST** `/assignments/{id}/s3-check/`

**Response:**
```json
{
 "sucesss": true,
 "data":{
      "assignment_id": 1,
      "material_id": 2,
      "s3_key": "s3-key",
      "file_exists": true,
      "file_size": 200,
      "content_type": ,
      "last_modified": ,
      "bucket": "bucket_name",
  },
  "message":"S3 파일 확인 완료",
  "error": null
}
```

**7. Get Teacher's Dashboard statistics**
**GET** `/assignments/teacher-dashboard-stats/`

**Query Parameters:**
- `teacherId` (optional): Teacher ID

**Response:**
```json
{
  "success": true,
  "data": {
      "total_assignments": 3,
      "total_students": 3,
      "total_classes": 2,
	},
   "message": "대시보드 통계 조회 성공",
   "error": null,
}
```

---

### Quiz API

**1. PDF Summary & Base question Generation**
**POST** `/questions/create/`

**Request Body:**
```json
{
  "assignment_id": 0,
  "material_id": 0,
  "total_number": 0
}
```

**Response:**
```json
{
  "assignment_id": 0,
  "material_summary_id": 0,
  "summary_preview": "string",
  "questions": [
    {
      "id": 0,
      "number": 0,
      "question": "string",
      "answer": "string",
      "explanation": "string",
      "difficulty": "easy"
    }
  ]
}
```
---

### Personal Assignment API

**1. Get All Personal Assignments**
**GET** `/personal-assignments/`

**Query Parameters:**
- `assignment_id` (optional): Assignment ID
- `student_id` (optional): Student ID
- At least 1 parameter is required.

**Response:**
```json
{
  "success": true,
  "data": [
    {
    "student": {
      "id": 0,
      "display_name": "string",
      "email": "user@example.com"
    },
    "assignment": {
      "id": 0,
      "title": "string",
      "description": "string",
      "total_questions": 90,
      "visible_from": "2025-10-25T11:50:48.066Z",
      "due_at": "2025-10-25T11:50:48.066Z",
      "grade": "string"
    },
    "status": "NOT_STARTED",
    "solved_num": 0,
    "started_at": "2025-10-25T11:50:48.066Z",
    "submitted_at": "2025-10-25T11:50:48.066Z"
  }
  ],
  "message": "학생 목록 조회 성공",
  "error": null
}
```

**2. Get Specific Personal Assignment**
**GET** `/personal_assignments/{id}/`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 4,
      "number": 1,
      "question": "호흡 운동에서 가슴이 부풀어 오르는 이유는 무엇인가요?",
      "answer": "횡격막과 늑간근이 수축하여 흉강의 부피가 증가하기 때문입니다.",
      "explanation": "호흡 운동 시 횡격막과 늑간근의 수축으로 인해 증가합니다.",
      "difficulty": "medium"
    }
  ],
  "message": "개인 과제 문제 목록 조회 성공",
  "error": null
}
```

**3. Get Personal Assignment statistics**
**GET** `/personal_assignments/{id}/statistics/`

**Response:**
```json
{
  "success": true,
  "data": {
    "total_questions": 3,
    "answered_questions": 2,
    "correct_answers": 0,
    "accuracy": 0,
    "total_problem": 0,
    "solved_problem": 0,
    "progress": 0
  },
  "message": "개인 과제 통계 조회 성공",
  "error": null
}
```

**4. Submit Answer**
**POST** `/personal_assignments/answer/`

**Content-type: multipart/form-data**

**Request Body(form data)**
| Field | Type       | Description              |
|---------|------------|----------------------|
| studentId     | Int  | Student's ID |
| questionId     | Int | Question's Id |
| audioFile     | file(.wav) | Submitted audio file |

**Response:**
```json
{
  "success": true,
  "data": {
    "is_correct": true,
    "tail_question": [
      {
	      "id": 1,
	      "number" : "question_number",
		    "question": "1+1은?",
		    "answer": "2입니다.",
		    "explanation": "덧셈의 원리에 따라 2입니다.",
		    "difficulty" : "EASY"
      }
    ]
  },
  "message": "과제가 제출되었습니다",
  "error": null
}
```

**5. Get Next Question To Show**
**GET** `/personal_assignments/answer/`

**Query Parameters**
- `personal_assignment_id` (required): Personal Assignment ID

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 12,
    "number": "1-1",
    "question": "호흡할 때 가슴이 올라가는 이유는 무엇일까요? 근육이 어떻게 작용하나요?",
    "answer": "횡격막과 늑간근이 수축하면 흉강이 커져 가슴이 올라갑니다.",
    "explanation": "학생이 호흡 과정의 기본 원리를 이해하는 데 도움을 주기 위한 질문입니다.",
    "difficulty": "easy"
  },
  "message": "다음 문제 조회 성공",
  "error": null
}
```

**6. Set Personal Assignment's state to SuBMITTED**
**PUT** `/personal_assignments/{id}/complete/`

**Response:**
```json
{
  "success": true,
  "data": null,
  "message": "",
  "error": null
}
```

**7. Get Recently Submitted Personal Assignment**
**GET** `/personal_assignments/recentanswers/`


**Response:**
```json
{
  "success": true,
  "data": {
    "personal_assignment_id": 42,
    "next_question_id": 128
  },
  "message": "최근 진행 과제 조회 성공",
  "error": null
}
```

**8. Get Answer Correctness Info **
**GET** `/personal_assignments/{id}/correctness/`

**Response:**
```json
{
  "success": true,
  "data": [
	  {
	    "question_content": "1+1은?",
	    "question_model_answer": "2입니다",
	    "is_correct": true,
	    "answered_at": "2025-10-25T08:35:31.972121Z",
	  },
  ]
  "message": "답안 정답 여부 정보 조회 성공",
  "error": null
}
```
---

### Student API

**1. Get All Students**
**GET** `/courses/students/`

**Query Parameters:**
- `teacherId` (optional): Teacher ID
- `classId` (optional): Class ID

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 2,
      "email": "student@voicetutor.com",
      "display_name": "이학생",
      "is_student": true,
      "role": "STUDENT",
      "created_at": "2025-10-25T08:35:31.972121Z"
    },
  ],
  "message": "학생 목록 조회 성공",
  "error": null
}
```

**2. Get Specific Student**
**GET** `/courses/students/{id}/`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 2,
    "email": "student@voicetutor.com",
    "display_name": "이학생",
    "is_student": true,
    "role": "STUDENT",
    "created_at": "2025-10-25T08:35:31.972121Z",
    "enrollments": [
      {
        "id": 1,
        "name": "과학 기초반",
        "description": "중등 과학을 예습하는 반입니다.",
        "subject": {
          "id": 4,
          "name": "과학"
        },
        "teacher_name": "김선생",
        "start_date": "2025-10-25T08:35:32.333397Z",
        "end_date": "2026-01-23T08:35:32.333400Z",
        "student_count": 2,
        "created_at": "2025-10-25T08:35:32.334289Z"
      }
    ]
  },
  "message": "학생 상세 조회 성공",
  "error": null
}
```

**3. Get Student's Statistics**
**GET** `/courses/students/{id}/statistics/`

**Response:**
```json
{
  "success": true,
  "data": {
    "total_assignments": 1,
    "submitted_assignments": 0,
    "in_progress_assignments": 0,
    "not_started_assignments": 0
  },
  "message": "학생 진도 통계량 조회 성공",
  "error": null
}
```

**4. Update Student Information**
**PUT** `/courses/students/{id}`

**Request Body:**
```json
{
  "display_name": "string",
  "email": "user@example.com"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 2,
    "email": "new@example.com",
    "display_name": "홍길동",
    "is_student": true,
    "role": "STUDENT"
  },
  "message": "학생 정보 수정 성공",
  "error": null
}
```

**5. Delete Student**
**DELETE** `/courses/students/{id}`

**Request Body:**
```json
{
  "reason": "string"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "success": true,
    "message": "학생이 성공적으로 삭제되었습니다."
  },
  "message": "학생 삭제 성공",
  "error": null
}
```

---

### Class API

**1. Get Class List**
**GET** `/courses/classes/`

**Query Parameters:**
- `teacherId` (optional): Teacher ID

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "과학 기초반",
      "description": "중등 과학을 예습하는 반입니다.",
      "subject": {
        "id": 4,
        "name": "과학"
      },
      "teacher_name": "김선생",
      "start_date": "2025-10-25T08:35:32.333397Z",
      "end_date": "2026-01-23T08:35:32.333400Z",
      "student_count": 1,
      "created_at": "2025-10-25T08:35:32.334289Z"
    },
  ],
  "message": "클래스 목록 조회 성공",
  "error": null
}
```

**2. Get Specific Class**
**GET** `/courses/classes/{id}/`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "과학 기초반",
    "description": "중등 과학을 예습하는 반입니다.",
    "subject": {
      "id": 4,
      "name": "과학"
    },
    "teacher_name": "김선생",
    "start_date": "2025-10-25T08:35:32.333397Z",
    "end_date": "2026-01-23T08:35:32.333400Z",
    "student_count": 1,
    "created_at": "2025-10-25T08:35:32.334289Z"
  },
  "message": "클래스 상세 조회 성공",
  "error": null
}
```

**3. Get Class Student List**
**GET** `/courses/classes/{id}/students/`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 3,
      "email": "mma@narasarang.or.kr",
      "display_name": "나굳건",
      "is_student": true,
      "role": "STUDENT",
      "created_at": "2025-10-25T08:35:32.310867Z"
    }
  ],
  "message": "클래스 학생 목록 조회 성공",
  "error": null
}
```

**4. Create Class**
**POST** `/courses/classes/`

**Request Body**
```json
{
  "name": "string",
  "description": "string",
  "subject_name": "string",
  "teacher_id": 0,
  "start_date": "2025-10-25T10:34:08.640Z",
  "end_date": "2025-10-25T10:34:08.640Z"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 4,
    "name": "과학 심화반",
    "description": "과학을 깊게 공부하는 반입니다",
    "subject": {
      "id": 6,
      "name": "과학 심화"
    },
    "teacher_name": "김선생",
    "start_date": "2025-10-25T10:34:08.640000Z",
    "end_date": "2025-10-25T10:34:08.640000Z",
    "student_count": 0,
    "created_at": "2025-10-25T10:35:39.576676Z"
  },
  "message": "클래스 생성 성공",
  "error": null
}
```

**5. Modify Class**
**PUT** `/courses/classes/{id}/`

**Request Body**
```json
{
  "name": "string",
  "description": "string",
  "subject": {
    "name": "string"
  },
  "start_date": "2025-10-25T10:37:46.211Z",
  "end_date": "2025-10-25T10:37:46.211Z"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "과학 기초반",
    "description": "과학의 기초를 배웁니",
    "subject": {
      "id": 4,
      "name": "과학"
    },
    "teacher_name": "김선생",
    "start_date": "2025-10-25T10:37:46.211000Z",
    "end_date": "2025-10-25T10:37:46.211000Z",
    "student_count": 1,
    "created_at": "2025-10-25T08:35:32.334289Z"
  },
  "message": "클래스 정보 수정 성공",
  "error": null
}
```

**6. Delete Class**
**DELETE** `/courses/classes/{id}/`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "과학 기초반",
  },
  "message": "클래스가 성공적으로 삭제되었습니다.",
  "error": null
}
```

**7. Enroll students to class**
**PUT** `/courses/classes/{id}/students/`

**Query Parameters:**
- `studentId` (optional): Teacher ID
- `name` (optional): Student name
- `email` (optional): Student email

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 2,
    "student_name": "나굳건",
    "class_name": "과학 기초반",
    "status": "ENROLLED"
  },
  "message": "학생이 클래스에 성공적으로 등록되었습니다.",
  "error": null
}
```

---

### Message API

**1. Send Message**
**POST** `/feedbacks/messages/send/`

**Request Body:**
```json
{
  "teacher_id": 0,
  "class_id": 0,
  "student_id": 0,
  "content": "string"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "course_class": {
      "id": 2,
      "name": "초등 수학 심화반"
    },
    "student": {
      "id": 3,
      "display_name": "나굳건",
      "email": "mma@narasarang.or.kr"
    },
    "teacher": {
      "id": 1,
      "display_name": "김선생",
      "email": "teacher@voicetutor.com"
    },
    "content": "메세지 내",
    "created_at": "2025-10-25T11:15:33.875364Z"
  },
  "message": "메시지 전송 성공",
  "error": null
}
```

**2. Get Class Messages**
**GET** `/feedbacks/messages/{classId}/`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "course_class": {
        "id": 2,
        "name": "초등 수학 심화반"
      },
      "student": {
        "id": 3,
        "display_name": "나굳건",
        "email": "mma@narasarang.or.kr"
      },
      "teacher": {
        "id": 1,
        "display_name": "김선생",
        "email": "teacher@voicetutor.com"
      },
      "content": "메세지 내용",
      "created_at": "2025-10-25T11:15:33.875364Z"
    }
  ],
  "message": "클래스 메시지 조회 성공",
  "error": null
}
```

**3. Get User Messages**
**GET** `/feedbacks/messages/`

**Query Parameters:**
- `userId`: User ID
- `limit` (optional): Number of items to retrieve (default: 50)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "course_class": {
        "id": 2,
        "name": "초등 수학 심화반"
      },
      "student": {
        "id": 3,
        "display_name": "나굳건",
        "email": "mma@narasarang.or.kr"
      },
      "teacher": {
        "id": 1,
        "display_name": "김선생",
        "email": "teacher@voicetutor.com"
      },
      "content": "string",
      "created_at": "2025-10-25T11:15:33.875364Z"
    }
  ],
  "message": "사용자 메시지 조회 성공",
  "error": null
}
```

---

### Subject API

**1. Get Subject Info**
**GET** `/catalog/subjects/`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "국어"
    },
    {
      "id": 2,
      "name": "영어"
    },
    {
      "id": 3,
      "name": "수학"
    },
    {
      "id": 4,
      "name": "과학"
    },
    {
      "id": 5,
      "name": "사회"
    }
  ],
  "message": "과목 목록 조회 성공"
}
```

---

### Progress Report API

**1. Get Progress Report**
**GET** `/reports/{class_id}/{student_id}`

**Response:**
```json
{
  "success": true,
  "data": {
    "total_questions": 1,
    "total_correct": 1,
    "overall_accuracy": 100.0,
    "achievement_statistics": {
		    "9과12-04": {
      "total_questions": 1,
      "correct_questions": 1,
      "accuracy": 100,
      "content": "문장을 듣고 주요 내용을 파악할 수 있다."
	    }, 
		    "9과12-05": {
      "total_questions": 3,
      "correct_questions": 2,
      "accuracy": 66.66666667,
      "content": "문장을 요약하여 발표할 수 있다."
	    }
    }
  },
  "message": "성취기준 분석이 완료되었습니다.",
  "error": null
}
```

---

### Error Codes

**HTTP Status Codes**
- `200`: Success
- `400`: Bad Request
- `401`: Authentication Failed
- `403`: Forbidden
- `404`: Not Found
- `500`: Server Error

**Error Response Example**
```json
{
  "success": false,
  "data": null,
  "message": "Request failed",
  "error": "INVALID_CREDENTIALS"
}
```

**Common Error Codes**
- `INVALID_CREDENTIALS`: Invalid authentication information
- `USER_NOT_FOUND`: User not found
- `ASSIGNMENT_NOT_FOUND`: Assignment not found
- `STUDENT_NOT_FOUND`: Student not found
- `CLASS_NOT_FOUND`: Class not found
- `INSUFFICIENT_PERMISSIONS`: Insufficient permissions
- `VALIDATION_ERROR`: Input data validation failed
- `SERVER_ERROR`: Internal server error

---

### 3.2 Frontend Architecture & State Management
- **Layering**: MVVM with `ViewModel` mediating between UI Composables and repository layer. Repository abstracts Retrofit services, Room cache, and offline-first sync orchestration.
- **Navigation**: `NavHost` with nested graphs for student vs teacher flows; deep links support class invitation acceptance.
- **State Handling**: `UiState` sealed classes capture loading/error/success; Compose `rememberSaveable` preserves quiz progress through configuration changes.
- **Offline Strategy**: Room database caches assignments, quizzes, and pending submissions. Pending audio uploads persisted in `UploadQueue` table with exponential backoff worker.
- **Dependency Injection**: Hilt modules for API clients, repositories, use-cases. Testing leverages `@TestInstallIn` to swap fake implementations.
- **Analytics Hooks**: Events dispatched via shared `AnalyticsManager` (Firebase + Amplitude) with structured payloads (screen, action, metadata).

### 3.3 DevOps, Observability & Governance
- **Infrastructure as Code**: Terraform modules provision VPC, RDS, Elasticache, ECS services; consistent tagging for cost allocation.
- **Monitoring Stack**: Prometheus + Grafana dashboards (API latency, Celery queue depth, STT success rate). Alertmanager routes P1 incidents to on-call rotation (PagerDuty).
- **Logging**: Structured JSON logs forwarded to ELK stack; sensitive fields (email, transcripts) masked; correlation IDs propagate from client to backend.
- **Security Controls**: AWS WAF for OWASP Top 10 protection, CloudTrail for audit, IAM least privilege policies, S3 bucket policies enforcing encryption.
- **Backup & Recovery**: Automated MySQL snapshots every 6 hours, point-in-time recovery enabled; S3 cross-region replication for critical artifacts; quarterly disaster recovery drills.
- **Compliance**: Data Processing Agreement templates ready for B2B customers; records of processing documented; DPIA maintained for AI features.

---

## 4. Testing Plan (Iteration 3+)
- We use pre-commit to automatically enforce code quality before each commit.
### 4.1 Unit Testing & Integration Testing

**Schedule & Frequency**
- **When**: 
    - Conducted continuously during feature development.
    - Each developer must run unit tests before creating a PR to develop.
    - Integration tests are executed every weekend.
- **Frequency**:
    - Unit Tests → Daily (local development)
    - Integration Tests → Weekly (managed by PM)

**Responsibilities**
- **Developers**:
    - Write and maintain unit tests for their assigned modules.
    - Ensure tests pass before opening PRs.
- **PM**:
    - Reviews PRs and enforces testing compliance.
    - Execute weekly integration tests.

#### 4.1.1 Backend Testing
- **Frameworks**: Pytest
- **Architecture** : MTV, but templates are not used on backend (API-only).
- **Coverage goal**: > 90% coverage per component.  

- Testing Result
  - Passed 532 tests and achieved total 92% total coverage.
  - Per component coverage: Models:100%, Views: 97.7%
  - Excluded manage.py, migrations, commands for dummy db, test files, and few files/lines that do not need to be included in tests. 
```
---------- coverage: platform win32, python 3.13.7-final-0 -----------
Name                                                                     Stmts   Miss  Cover   Missing
------------------------------------------------------------------------------------------------------
accounts\admin.py                                                           12      0   100%
accounts\apps.py                                                             4      0   100%
accounts\models.py                                                          32      0   100%
accounts\request_serializers.py                                             13      0   100%
accounts\serializers.py                                                     31      0   100%
accounts\urls.py                                                             3      0   100%
accounts\views.py                                                           67      0   100%
assignments\admin.py                                                         4      0   100%
assignments\apps.py                                                          4      0   100%
assignments\models.py                                                       31      0   100%
assignments\request_serializers.py                                          17      0   100%
assignments\serializers.py                                                  26      0   100%
assignments\urls.py                                                          3      0   100%
assignments\views.py                                                       184      0   100%
catalog\admin.py                                                             3      0   100%
catalog\apps.py                                                              4      0   100%
catalog\models.py                                                            6      0   100%
catalog\request_serializers.py                                               3      0   100%
catalog\serializers.py                                                       6      0   100%
catalog\urls.py                                                              4      0   100%
catalog\views.py                                                            15      0   100%
core\admin.py                                                                0      0   100%
core\apps.py                                                                 4      0   100%
core\models.py                                                               0      0   100%
core\urls.py                                                                 4      0   100%
core\views.py                                                               13      0   100%
courses\admin.py                                                             4      0   100%
courses\apps.py                                                              4      0   100%
courses\models.py                                                           27      0   100%
courses\request_serializers.py                                              22      0   100%
courses\serializers.py                                                      53      0   100%
courses\urls.py                                                              3      0   100%
courses\views.py                                                           202      0   100%
feedbacks\admin.py                                                           3      0   100%
feedbacks\apps.py                                                            4      0   100%
feedbacks\models.py                                                         13      0   100%
feedbacks\request_serializers.py                                            28      0   100%
feedbacks\serializers.py                                                    24      0   100%
feedbacks\urls.py                                                            3      0   100%
feedbacks\views.py                                                         118     17    86%   51, 61-68, 78-79, 89, 99-106, 248, 302, 309, 319, 329, 339, 349
questions\admin.py                                                           3      0   100%
questions\apps.py                                                            4      0   100%
questions\models.py                                                         23      0   100%
questions\request_serializers.py                                            11      0   100%
questions\serializers.py                                                    23      0   100%
questions\urls.py                                                            3      0   100%
questions\utils\base_question_generator.py                                  53     13    75%   129, 162-170, 177-179, 184
questions\utils\pdf_to_text.py                                              35      1    97%   12
questions\views.py                                                         108      0   100%
reports\admin.py                                                             0      0   100%
reports\apps.py                                                              4      0   100%
reports\models.py                                                            0      0   100%
reports\serializers.py                                                      17      0   100%
reports\urls.py                                                              4      0   100%
reports\utils\analyze_achievement.py                                       133      0   100%
reports\views.py                                                            27      0   100%
submissions\admin.py                                                         4      0   100%
submissions\apps.py                                                          4      0   100%
submissions\models.py                                                       37      0   100%
submissions\serializers.py                                                  30      0   100%
submissions\urls.py                                                          3      0   100%
submissions\utils\feature_extractor\extract_acoustic_features.py           189     53    72%   13, 22, 26, 55, 74, 81, 89, 103-104, 140, 156-195, 216, 247, 274-284, 292-294, 306, 311-319
submissions\utils\feature_extractor\extract_all_features.py                 36      2    94%   50-51
submissions\utils\feature_extractor\extract_features_from_script.py        285     67    76%   33-34, 121, 144, 168-173, 179-200, 240, 256, 259, 279, 300, 318-319, 392, 443, 448, 501, 521-524, 538, 543-546, 560, 566-569, 577, 605-639
submissions\utils\feature_extractor\extract_semantic_features.py            76      0   100%
submissions\utils\inference.py                                              36      3    92%   45, 47, 51
submissions\utils\tail_question_generator\generate_questions_routed.py     103     47    54%   22, 476-493, 498-502, 528-536, 541-547, 552-571, 576-585, 590, 618-649
submissions\utils\wave_to_text.py                                           41      4    90%   20, 26, 47-48
submissions\views.py                                                       303      7    98%   296, 564-566, 679-682
voicetutor\settings.py                                                      43      0   100%
voicetutor\urls.py                                                           7      0   100%
------------------------------------------------------------------------------------------------------
TOTAL                                                                     2646    214    92%


=================================== 532 passed, 416 warnings in 217.01s (0:03:37) ===================================
```

- Backend Integration Test Summary
  - Verified end-to-end workflows for both teacher and student flows.
  - Checked error handling for invalid requests, missing parameters, and unknown resources.
  - Ensured proper linking across modules (auto personal assignment creation, enrollment relations).
  - Confirmed cascade delete rules function correctly.


#### 4.1.2 Frontend Testing
- **Frameworks**: JUnit
- **Architecture** : MVVM
- **Coverage goal**: > 80% coverage per component.  

- Testing Result
  - Passed 417 tests.
  - Per component coverage: Viewmodel: 95%, Models: 87%
  - As we are chaning our UI, we decided to implement UI(View) unit test in next iteration.
![frontend test](https://github.com/snuhcs-course/swpp-2025-project-team-03/blob/main/docs/images/frontend_test_iter3.png)

- Frontend Integration Test Summary
  - Implemented integration test for authentication workflows.
  - Verified form validation, user input and login flows.
  - Ensured UI state transitions.

### 4.1.3 AI Evaluation Testing
- **Golden Set**: Curated dataset of 200 annotated responses (science, math, language) with human rubrics; baseline agreement ≥ 85%.
- **Regression Guardrails**: Each AI prompt/template change triggers automated comparison against the golden set with statistical significance check (McNemar’s test).
- **Stress Scenarios**: Evaluate STT + scoring pipeline with noisy audio, code-switching, and long pauses; ensure graceful degradation and clear feedback to users.
- **Explainability Review**: Random sample of AI feedback audited weekly by pedagogy lead; flagged feedback enters retraining backlog.

### 4.1.4 Non-Functional Validation
- **Load Testing**: k6 scenarios simulate 10k concurrent quiz submissions; KPIs tracked (API latency, queue depth, error rate).
- **Chaos Testing**: Inject failures (S3 outage, STT timeout) in staging to verify retries, fallbacks, and incident alerts.
- **Security Validation**: Quarterly vulnerability scans, manual pen test scripts, JWT spoofing attempts, privilege escalation checks.
- **Accessibility Audit**: AXE automated scan + manual screen reader walkthrough; track issues in accessibility backlog with SLA 2 iterations.
- **Localization QA**: Snapshot tests for KR/EN strings, date/number formatting, pluralization; fallback to English when translation missing.

### 4.2 Acceptance Testing
Selected User Stories

1. User signs up & logs in
- Given I am on the sign-up page
- When I register with name, email, password, and role (teacher or student) and then log in
- Then I should be redirected to my role-specific home screen

2. Teacher registers a new class
- Given I am logged in as a teacher
- When I create a new class with title, description, and schedule
- Then the class appears on my teacher dashboard, and I can manage contents and the student list

3. Teacher uploads a PDF to generate a quiz
- Given I am a teacher with an existing class that has enrolled students
- When I upload a PDF for that class
- Then a quiz is generated from the PDF, and enrolled students can access conversational review sessions based on its content

4. Student participates in a voice quiz session
- Given I am a student enrolled in the class and there is an active quiz
- When I start a voice-based quiz session and submit my spoken answers (converted to text via STT)
- Then my submission is recorded, and I receive AI-generated follow-up questions tailored to my weak areas

5. Teacher views student performance on the dashboard
- Given students have submitted quiz answers
- When I open the teacher dashboard for the class
- Then I can see each student’s statistics and reports based on Korean curicculum

**Schedule & Frequency**
- **When**: 
    - Conducted at the end of iteration and before major release milestones.
- **Frequency**:
    - Once per iteration.
    - Additional ad-hoc testing after significant feature updates.

**Responsibilities**
- **PM**:
    - Plan and coordinate acceptance testing sessions.
    - Verify that each selected user story meets acceptance criteria.
- **Developers**:
    - Support setup, fix identified bugs, and assist in validation.

---

## 5. External Libraries
- **Frontend**: Jetpack Compose, Retrofit, Room, Hilt  
- **Backend**: Django
- **AI**: OpenAI, Google Cloud STT

## 6. Risk Management & Mitigation
| Risk | Impact | Likelihood | Mitigation Strategy | Owner |
|------|--------|------------|---------------------|-------|
| AI scoring drift produces biased feedback | High | Medium | Weekly golden-set evaluation, automated drift alerts, human review queue | AI Lead |
| STT outage or degraded accuracy | High | Medium | Multi-region STT endpoints, fallback provider (Naver CLOVA), pre-cached prompts for manual transcription | Backend Lead |
| PDF parsing failure on complex documents | Medium | Medium | Graceful fallback to manual question creation, PDF preprocessing heuristics, validation before publish | Content Team |
| Mobile app offline submission backlog | Medium | High | Background uploader with conflict resolution, dashboard alert for pending submissions > 24h | Mobile Lead |
| Data breach of stored audio files | Critical | Low | Encryption at rest, signed URL expiry (5 min), access logging, quarterly security audit | Security Officer |
| Regulatory change (PIPA/GDPR updates) | Medium | Medium | Legal watchlist, configurable retention policies, fast track for policy updates | Compliance Officer |

## 7. Glossary & References
- **Tail Question**: Follow-up AI question triggered when accuracy/confidence below threshold.
- **Certainty Score**: Probability (0-1) returned by evaluation model representing confidence in correctness classification.
- **Curriculum Code**: Identifier aligned with Korean national curriculum competency mapping (e.g., `9과12-04`).
- **Guardian Consent**: Verified authorization from legal guardian for minors, stored with versioned policy reference.
- **Golden Set**: Curated dataset of labeled student responses used to evaluate AI performance.

**References**
- Korean Ministry of Education Curriculum Standards (2022 revision)
- OWASP ASVS v4.0.3
- WCAG 2.1 AA Guidelines
- ISO/IEC 27001 Control Mapping for Education Technology
