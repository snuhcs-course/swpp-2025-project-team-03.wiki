## 0. Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. Project Abstract](#2-Project-Abstract)
- [3. Customer](#3-Customer)
- [4. Competitive Landscape](#4-Competitive-Landscape)
- [5. Functional Requirements](#5-Functional-Requirements)
  - [User Stories](#User-Stories)
  - [User Acceptance Criteria](#User-Acceptance-Criteria)
- [6. Non-Functional Requirements](#6-Non-Functional-Requirements)
- [7. User Interface Requirements](#7-User-Interface-Requirements)
  - [Wireframes](#Wireframes)
  - [Failure Cases](#Failure-cases)
  - [Key Screens Overview](#Key-Screens-Overview)
- [8. Data Governance & Ethics](#8-data-governance--ethics)
- [9. Release & QA Checklist](#9-release--qa-checklist)

---

## 1. Document Revision History
| Version | Date       | Message              |
|---------|------------|----------------------|
| 0.1     | 2025-09-24 | Initial draft created |
| 0.2    | 2025-09-30 | Added login, roles, class & assignment flows |
| 0.3    | 2025-10-01 | Revised user stories, added user acceptance criteria |
| 0.4    | 2025-10-03 | Updated customer (persona) |
| 0.5    | 2025-10-04 | Updated competitive landscape |
| 1.1    | 2025-10-14 | Revised project abstract |
| 1.2    | 2025-10-14 | Add table of contents |
| 2.1    | 2025-10-30 | Minor revisions |
| 2.2    | 2025-11-01 | Revised project abstract & Non-functional requirements |
| 2.3    | 2025-11-02 | Added failure cases & Updated Wireframe |
| 3.0    | 2025-11-09 | Expanded detailed requirements, KPIs, and compliance criteria |
| 3.1    | 2025-11-11 | Updated Failure case, User Stories, Release & QA Checklist|
---

## 2. Project Abstract
This platform is an **AI-powered learning and assignment management system**.  
Users (students and teachers) can register with role-based accounts, manage courses and assignments, and interact with AI-driven personalized assessments. The AI-driven personalized assessments are conducted in a conversational format. The AI generates open-ended questions, analyzes students’ verbal responses, and then creates adaptive follow-up quizzes as part of the review process. The system integrates a Jetpack Compose frontend, Django backend. Key features include AI-generated continuous question-answer quizzes, STT (Speech-to-Text) based student responses, and detailed performance reports aligned with Korean national curriculum.

---

## 3. Customer
### Students (Primary)
- **Who they are**: Elementary and middle school students in after-school academies or private tutoring programs.  
- **Current pain**: Lessons are often one-directional; students memorize procedures but struggle to explain concepts, making it unclear if they truly understand.  
- **Why VoiceTutor**: Encourages verbal explanation with AI feedback, helping students strengthen comprehension, build confidence, and close knowledge gaps.  

### Teachers (Primary)
- **Who they are**: Instructors at academies or schools managing large groups with diverse comprehension levels.  
- **Current pain**: Difficult to individually assess conceptual understanding; most evaluation relies only on written tests.  
- **Why VoiceTutor**: Provides structured insights into verbal explanations, making it easier to identify weak areas and adapt teaching strategies.

### Educational Institutions (Secondary)
- **Who they are**: Academies, schools, or edu-tech providers seeking to improve learning outcomes with innovative tools.  
- **Current pain**: Lack standardized methods to evaluate comprehension and communication skills across students.  
- **Why VoiceTutor**: Delivers AI-enhanced comprehension and evaluation tools that integrate with existing programs for scalable, consistent measurement.  

---

## 4. Competitive Landscape
| Feature | Kahoot! | Vocal Image | Quizlet | Google Classroom | VoiceTutor |
|---------|---------|-------------|---------|------------------|--------------------------|
| Role-based sign-up (student/teacher) | O | X | O | O | O |
| STT-based voice submission | X | O | X | X | O |
| AI-based comprehension feedback | X | △  | X | X | O |
| PDF & curriculum-based quiz generation | O | X | O  | X | O |

- Kahoot!, Quizlet  
  They are known for their quiz platforms, offering students a flexible way to practice and review materials.  
  However, they mainly focus on multiple-choice answers, not verbal explanations.

- Vocal Image  
  It specializes in voice-based analysis for communication skills, particularly pronunciation and emotional tone detection.  
  It provides only surface-level analysis of voice without linking to academic content or structured curriculum.

- Google Classroom  
  It is strong in logistics and assignment management.  
  However, it lacks advanced assessment tools, AI-driven feedback, and voice-based evaluation.

- VoiceTutor  
  VoiceTutor uniquely combines the strengths of existing solutions while addressing their limitations.  
  Unlike Kahoot! and Quizlet, it goes beyond memorization and competition, focusing on students’ verbal explanations to measure true comprehension.  
  Unlike Vocal Image, it doesn’t stop at voice analytics. It connects voice responses directly to curriculum content, generating AI-based follow-up questions.



---

## 5. Functional Requirements
### User Stories
1. **Account & Roles**  
   - As a user, I can sign up with my name, email, password, and role (student/teacher).  
   - As a user, I can log in with email and password.  
   - As a user, I can check settings, including Help, App Information, my email address, and my role.

2. **Teacher Role**  
   - As a teacher, I can access my dashboard and see all created assignments. 
   - As a teacher, I can create assignments with a title, class selection, description, due date, open date, number of questions, and an option to assign them to all students.
   - As a teacher, I can upload pdf files, so that students can participate in conversational review sessions based on the pdf files.
   - As a teacher, I can register classes to manage both the class content and the students who participate, including adding or removing students within each class.
   - As a teacher, I can view student submissions, check their correctness, analyze performance by achievement criteria, and see how each student answered correctly or incorrectly for each assignment.

3. **Student Role**
   - As a student, I can receive assigned homework and submit before the deadline.  
   - As a student, I can record my voice answers. The app converts them via STT into text + timestamps.  
   - As a student, I receive AI-generated follow-up questions based on my previous answers.
   - As a student, I can check my learning status, so that I can make sure that my review was done well.  
   - As a student, I can review my performance report: answers, model answers, and score.  

4. **AI Features**  
   - AI generates quizzes based on PDF material.  
   - AI evaluates answers based on model's answer.  
   - AI provides tailored follow-up questions to reinforce weak areas.

### User Acceptance Criteria
**Scenario: Teacher uploads PDF file after the class**

- **Given** that I am a teacher logged into the system. I have a class with 5 students.
And I have a PDF file prepared for class,
- **when** I upload the PDF file,
- **then** five students participating in my class are able to access conversational review sessions based on the PDF content.

**Scenario: Teacher registers a new class**

- **Given** that I am logged in as a teacher,
- **when** I create a new class with required information (title, description, schedule etc.),
- **then** the class should appear in my teacher dashboard, and I should be able to manage class contents and student list.

**Scenario: Teacher invites students**

- **Given** that I have created a class,
- **when** I register students to the class,
- **then** those students become members of that class, and I should be able to assign future assignments to them.

**Scenario: Teacher removes student**

- **Given** that a student has enrolled in my class,
- **when** I choose to remove the student,
- **then** the student should no longer have access to the class materials or sessions.

**Scenario: Teacher want to check generated reports**

- **Given** that students have completed voice quiz sessions,
- **when** I request a report of their academic achievement,
- **then** the system should generate a report. And the report should include each student’s performance based on verbal responses. So I can analyze and use it for teaching.

**Scenario: Teacher checks a student's performance report**

- **Given** that I am a teacher reviewing a student’s completed assignment,
- **when** I open the student’s report,
- **then** I should be able to see an analysis of the student’s performance by curriculum criteria, including the percentage achieved in each criterion and which areas are weak.

**Scenario: Student participates in a voice quiz session**

- **Given** that I am a student enrolled in a class,
- **when** I start a voice-based quiz session,
- **then** the system should listen to my verbal responses, and provide feedback to teacher’s app.

**Scenario: Student checks their report**

- **Given** that I am a student who has completed quiz sessions,
- **when** I open my report tab,
- **then** I should see a report showing which questions I got wrong, what answers I selected, the correct answers, and my overall score.

---

### Additional Functional Detail

**Information Architecture**

| Domain Area | Entities & Key Attributes | Primary Actions |
|-------------|---------------------------|-----------------|
| Accounts | `User(id, role, email, displayName, locale, consentVersion)` | Sign up, log in/out, password reset, consent renewal |
| Classes | `Class(id, teacherId, subjectId, name, schedule, maxCapacity, visibility)` | Create, update, archive, invite/kick students, export roster | 
| Assignments | `Assignment(id, classId, title, dueAt, rubricId, materialId)` | Create, duplicate, publish, close, archive |
| Personal Assignments | `PersonalAssignment(id, assignmentId, studentId, status, solvedNum, startedAt, submittedAt)` | Fetch next question, submit answer, resume session |

**Adaptive Feedback Buckets**
- We classify every verbal response along two axes—semantic correctness and confidence score—to produce four rule-based feedback buckets (`A`: correct/high confidence, `B`: correct/low confidence, `C`: incorrect/high confidence, `D`: incorrect/low confidence). This structure operationalizes Hasan et al. (2020) Affective Tutoring System (ATS) by combining knowledge state with affective cues, and Pelánek & Jarušek’s recommendation to incorporate paralinguistic signals (pauses, prosody) alongside semantic meaning.
- Confidence is inferred by an XGBoost regression model trained on acoustic (pause ratios, f0 slopes, silence %) and semantic coherence features (adjacent sentence similarity, topic drift) extracted during feature processing. Semantic correctness is judged by an LLM “planner” prompted to return a minimal JSON verdict while tolerating STT noise and paraphrases.
- The four buckets enable differentiated scaffolding consistent with Abar et al. (2025): `A` routes to enrichment prompts, `B` reinforces concepts to build self-efficacy, `C` targets misconception repair, and `D` re-teaches foundational ideas. Each bucket maps to tailored follow-up strategies, difficulty levels, and tone so learners receive feedback that matches their zone of proximal development.


### Backend API Surface
All REST endpoints are served under `/api/` and return `{ "success": bool, "data": …, "message": str | null, "error": str | null }`.

**Core**

| Method | Path | Description |
| --- | --- | --- |
| GET | `/core/health/` | Health check endpoint |
| GET | `/core/error/` | Intentionally raises an error (debug/testing) |
| GET | `/core/logs/tail` | Return the last `n` lines of `nohup.out` (`n` query param required) |

**Authentication**

| Method | Path | Description |
| --- | --- | --- |
| POST | `/auth/signup/` | Create teacher/student account and issue JWT pair |
| POST | `/auth/login/` | Authenticate and obtain JWT pair |
| POST | `/auth/logout/` | Client-initiated logout (stateless) |

**Assignments**

| Method | Path | Description |
| --- | --- | --- |
| GET | `/assignments/` | List assignments (`teacherId`, `classId`, `status` filters) |
| POST | `/assignments/create/` | Create assignment and return S3 presigned upload URL |
| GET | `/assignments/{id}/` | Retrieve assignment detail (materials included) |
| PUT | `/assignments/{id}/` | Update assignment metadata |
| DELETE | `/assignments/{id}/` | Delete assignment |
| POST | `/assignments/{id}/submit/` | Placeholder endpoint for manual submission workflow |
| GET | `/assignments/{id}/questions/` | List generated/base questions |
| GET | `/assignments/{id}/results/` | Completion summary for personal assignments |
| GET | `/assignments/{assignment_id}/s3-check/` | Validate uploaded PDF in S3 |
| GET | `/assignments/teacher-dashboard-stats/` | Aggregate counts for teacher dashboard |

**Questions**

| Method | Path | Description |
| --- | --- | --- |
| POST | `/questions/create/` | Generate base questions/summary from uploaded material |

**Courses – Students**

| Method | Path | Description |
| --- | --- | --- |
| GET | `/courses/students/` | List students (filter by `teacherId`/`classId`) |
| GET | `/courses/students/{id}/` | Student profile with enrolments |
| PUT | `/courses/students/{id}/` | Update student fields |
| DELETE | `/courses/students/{id}/` | Delete student (requires reason body) |
| GET | `/courses/students/{id}/statistics/` | Assignment progress counts |

**Courses – Classes**

| Method | Path | Description |
| --- | --- | --- |
| GET | `/courses/classes/` | List classes (optional `teacherId`) |
| POST | `/courses/classes/` | Create class |
| GET | `/courses/classes/{id}/` | Class detail |
| PUT | `/courses/classes/{id}/` | Update class metadata |
| DELETE | `/courses/classes/{id}/` | Delete class |
| GET | `/courses/classes/{id}/students/` | List enrolled students |
| PUT | `/courses/classes/{id}/students/` | Enrol student via id/name/email |
| GET | `/courses/classes/{classId}/students-statistics/` | Per-student completion stats |
| GET | `/courses/classes/{id}/completion-rate/` | Overall completion rate |

**Personal Assignments & Submissions**

| Method | Path | Description |
| --- | --- | --- |
| GET | `/personal_assignments/` | List personal assignments (`student_id` or `assignment_id` required) |
| GET | `/personal_assignments/{id}/questions/` | Base + tail questions for personal assignment |
| GET | `/personal_assignments/{id}/statistics/` | Aggregated stats |
| POST | `/personal_assignments/{id}/complete/` | Mark as submitted |
| POST | `/personal_assignments/answer/` | Upload WAV answer (multipart) |
| GET | `/personal_assignments/answer/` | Fetch next question (`personal_assignment_id` query) |
| GET | `/personal_assignments/{id}/correctness/` | List answered questions with correctness |
| GET | `/personal_assignments/recentanswer/` | Most recent in-progress assignment for student |

**Feedbacks & Messaging**

| Method | Path | Description |
| --- | --- | --- |
| POST | `/feedbacks/messages/send/` | Teacher sends message |
| GET | `/feedbacks/messages/` | Messages for current user (`userId`, `limit`) |
| GET | `/feedbacks/messages/{classId}/` | Class message history |
| GET | `/feedbacks/dashboard/stats/` | Teacher dashboard stats |
| GET | `/feedbacks/dashboard/recent-activities/` | Latest activity feed |
| POST | `/feedbacks/analysis/student/` | Placeholder analytics endpoint |
| POST | `/feedbacks/analysis/class/` | Placeholder analytics endpoint |
| POST | `/feedbacks/analysis/subject/` | Placeholder analytics endpoint |
| GET | `/feedbacks/reports/progress/` | Placeholder progress report (`teacherId`, `classId`, `period`) |

**Reports & Catalog**

| Method | Path | Description |
| --- | --- | --- |
| GET | `/reports/{class_id}/{student_id}/` | Curriculum analysis report generated on demand |
| GET | `/catalog/subjects/` | List available subjects |

---

### Extended Acceptance Criteria

- **Scenario: Teacher edits AI-generated question before publish**
  - **Given** an AI-generated question set exists,
  - **when** the teacher modifies question text, answer, or difficulty,
  - **then** version history captures the edit, AI baseline remains accessible, and students only see the latest approved version.

- **Scenario: Student recovers from upload failure**
  - **Given** an audio upload fails due to connectivity,
  - **when** the device regains connection within 2 minutes,
  - **then** upload resumes automatically without losing recorded audio and the student receives success confirmation.

- **Scenario: Guardian requests monthly participation report**
  - **Given** the guardian has verified access,
  - **when** they request a report,
  - **then** the system generates a PDF summarizing attendance, quiz attempts, accuracy trend, and AI recommendations.

- **Scenario: Accessibility compliance**
  - **Given** accessibility mode is enabled,
  - **when** the student navigates any view,
  - **then** all controls expose TalkBack/VoiceOver labels, respect high-contrast palettes, and maintain minimum 48dp touch targets.

- **Scenario: Teacher bulk imports roster**
  - **Given** a CSV roster follows the template,
  - **when** it is uploaded,
  - **then** valid rows create invitations, invalid rows produce inline errors with suggested fixes, and duplicates are ignored with notice.

- **Scenario: Class analytics export**
  - **Given** a teacher filters dashboard data,
  - **when** they export analytics,
  - **then** a CSV including curriculum codes, accuracy, certainty, completion rate, and timestamps is generated within 60 seconds.

- **Scenario: AI follow-up question moderation**
  - **Given** content moderation flags a follow-up question,
  - **when** the teacher reviews it,
  - **then** they can approve, edit, or reject; rejected content is removed from queue and logged for AI policy review.

- **Scenario: Adaptive bucket routing produces tailored follow-up**
  - **Given** a student submits a voice answer,
  - **when** the system evaluates semantic correctness via the planner and confidence via the multimodal model,
  - **then** it assigns one of four buckets (A–D) and delivers the corresponding follow-up strategy (enrichment, reinforcement, misconception repair, or scaffolding) with a question generated specifically for that bucket.

---

## 6. Non-Functional Requirements
- **Latency**: AI feedback (quiz or evaluation) in < 15 seconds.  
- **Reliability**: Ensure submission integrity (voice files, STT transcription, evaluation logs).  
- **Usability**: Simple onboarding for both students and teachers. 
- **Scalability**: Supports multiple concurrent quiz sessions 

**Additional Quality Attributes**

- **Availability**: Single-node deployment (Gunicorn + PostgreSQL); uptime tracked manually, with planned migration to monitored hosting.
- **Security**: JWT authentication (30-minute access tokens, 1-day refresh); secrets loaded from `.env`; HTTPS termination handled by Nginx.
- **Privacy & Compliance**: Voice and transcript data stored in PostgreSQL/S3; retention window configurable via admin scripts; guardian consent tracked in user profile.
- **Observability**: Django structured logging to stdout; log aggregation/alerting TBD (currently manual tail and Sentry backlog item).
- **Accessibility**: UI follows Material accessibility guidelines; backend returns localized error messages (KR) where applicable.
- **Internationalization**: Current locale support KR/en-US; additional locales planned through resource bundles.
- **Device Support**: Android API 26+ (phones/tablets); handles intermittent connectivity with local caching of assignments.
- **Scalability**: Vertical scaling (larger VM) and request batching; asynchronous job queue is a roadmap item.
- **Resilience**: S3 interactions wrapped in try/except with user-facing fallbacks; no circuit breaker yet.
- **Maintainability**: Django ORM migrations; OpenAPI (drf-yasg) generated docs; API versioning policy to be formalized before next major release.
- **Data Store**: PostgreSQL 15 for transactional data; AWS S3 for PDFs/audio; Redis not yet in use.

**Operational Metrics**
- Track request latency and error rates via Django logs (exported weekly).
- STT transcription quality reviewed on sampled submissions; manual regrading for disputes.
- Tail-question latency monitored per request to keep total answer submission under 15 seconds.
- Incident log maintained in project wiki (includes root-cause notes and follow-up tasks).

---

## 7. User Interface Requirements
### Wireframes
**Teacher Wireframe**
![Teacher Wireframe](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-03/main/docs/images/Wireframe_teacher_iter3_fixed.png)

**Student Wireframe**
![Student Wireframe](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-03/main/docs/images/Wireframe_student_iter3_fixed.png)

### Failure Cases 

**Authentication**

| Trigger | Displayed copy (original string → English meaning) | Location |
| --- | --- | --- |
| Email field submitted empty | “이메일을 입력해주세요” → “Please enter your email.” | `LoginScreen`, email field support text |
| Password field submitted empty | “비밀번호를 입력해주세요” → “Please enter your password.” | `LoginScreen`, password field support text |
| Invalid credentials from API | “이메일 또는 비밀번호가 올바르지 않습니다. 다시 확인해주세요.” → “The email or password is incorrect. Please check again.” | `LoginScreen`, general error card |
| Account email not found | “해당 이메일로 등록된 계정을 찾을 수 없습니다. 회원가입을 진행하거나 이메일을 다시 확인해주세요.” | `LoginScreen`, general error card |
| Account locked by admin | “보안상의 이유로 계정이 잠겨 있습니다. 관리자에게 문의해주세요.” | `LoginScreen`, general error card |
| Server-side failure during login | “서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요.” | `LoginScreen`, general error card |
| Network failure during login | “네트워크 연결을 확인하고 다시 시도해주세요.” | `LoginScreen`, general error card |
| Unknown login failure | “로그인 중 알 수 없는 오류가 발생했습니다.” | `LoginScreen`, general error card |
| Name field submitted empty | “이름을 입력해주세요” → “Please enter your name.” | `SignupScreen`, name field support text |
| Email field submitted empty (sign-up) | “이메일을 입력해주세요” | `SignupScreen`, email field support text |
| Password field submitted empty (sign-up) | “비밀번호를 입력해주세요” | `SignupScreen`, password field support text |
| Confirm password field empty | “비밀번호 확인을 입력해주세요” | `SignupScreen`, confirm password field support text |
| Passwords do not match | “비밀번호가 일치하지 않습니다” | `SignupScreen`, confirm password field support text |
| Password shorter than six characters | “비밀번호는 최소 6자 이상이어야 합니다” | `SignupScreen`, password field support text |
| Duplicate email response | “이미 사용 중인 이메일입니다. 다른 이메일을 사용하거나 로그인하세요.” | `SignupScreen`, general error card |
| Server-side failure during sign-up | “서버에서 오류가 발생했습니다. 잠시 후 다시 시도해주세요.” | `SignupScreen`, general error card |
| Network failure during sign-up | “네트워크 연결을 확인하고 다시 시도해주세요.” | `SignupScreen`, general error card |
| Unknown sign-up failure | “회원가입 중 알 수 없는 오류가 발생했습니다.” | `SignupScreen`, general error card |

**Teacher Flow**

| Trigger | Displayed copy (original string → English meaning) | Location |
| --- | --- | --- |
| Assignment detail fetch fails or returns null | “과제 정보를 찾을 수 없습니다” → “Assignment information cannot be found.” | `TeacherAssignmentDetailScreen`, empty state |
| Assignment results list is empty | “제출된 과제가 없습니다” → “No submissions yet.” | `TeacherAssignmentResultsScreen`, empty state |
| Assignment report fetch fails (`error` non-null) | “오류가 발생했습니다” + backend message or “알 수 없는 오류” → “An error occurred / Unknown error.” | `AssignmentDetailedResultsScreen`, error state card |
| Assignment report has zero entries | “결과가 없습니다” → “No results available.” | `AssignmentDetailedResultsScreen`, empty state |
| Teacher student report API failure | “리포트를 불러올 수 없습니다” and fallback “알 수 없는 오류가 발생했습니다” | `TeacherStudentReportScreen`, error card |
| Teacher student report has no submissions | “제출한 과제가 없습니다” → “No submitted assignments.” | `TeacherStudentReportScreen`, empty state |
| Teacher student report has no analytics data | “리포트 데이터가 없습니다” → “No report data available.” | `TeacherStudentReportScreen`, empty state |
| Student assignment detail missing | “학생 결과를 찾을 수 없습니다” → “Student results cannot be found.” | `TeacherStudentAssignmentDetailScreen`, empty state |
| Class creation API returns an error | Server-supplied message (e.g., “Student not found”) displayed verbatim | `CreateClassScreen`, error banner under submit button |
| Assignment detail API returns an error string | Server-supplied message rendered in red text | `AssignmentDetailScreen`, error card |
| Edit-assignment validation: invalid date | “날짜 형식이 올바르지 않습니다.” → “Please use a valid date format.” | `EditAssignmentScreen`, “입력 오류” dialog |
| Edit-assignment validation: unknown assignment id | “수정할 과제 ID를 찾을 수 없습니다.” → “Unable to locate the assignment ID to edit.” | `EditAssignmentScreen`, “입력 오류” dialog |
| Edit-assignment validation: missing required fields | “필수 항목을 모두 입력하고 올바른 형식인지 확인해주세요.” → “Fill out all required fields in the correct format.” | `EditAssignmentScreen`, “입력 오류” dialog |
| Teacher dashboards with no data | “과제가 없습니다” / “반이 없습니다” / “학생이 없습니다” → “No assignments / No classes / No students.” | `TeacherDashboardScreen`, `TeacherClassesScreen`, `TeacherStudentsScreen`, `AllAssignmentsScreen`, `AllStudentsScreen`, `TeacherClassDetailScreen` empty states |
| Teacher student lists with no matches | “등록 가능한 학생이 없습니다.”, “삭제할 학생이 없습니다.”, “검색 결과가 없습니다.” | `TeacherStudentsScreen`, `TeacherClassDetailScreen` empty states |

**Student Flow**

| Trigger | Displayed copy (original string → English meaning) | Location |
| --- | --- | --- |
| Student dashboard has no assigned work | “과제가 없습니다” → “No assignments available.” | `StudentDashboardScreen`, empty state |
| No recent assignment to resume | “이어할 과제가 없습니다” → “Nothing to continue.” | `NoRecentAssignmentScreen`, empty state |
| Student report has no completed work | “완료한 과제가 없습니다” → “No completed assignments.” | `ReportScreen`, empty state |
| Assignment detailed report fetch fails | Same messaging as teacher flow: “오류가 발생했습니다” / “알 수 없는 오류” | `AssignmentDetailedResultsScreen`, when accessed by students |
| Assignment detailed report is empty | “결과가 없습니다” → “No results available.” | `AssignmentDetailedResultsScreen`, empty state |


### Key Screens Overview
- **Onboarding**: Role selection (student/teacher), sign-up/login.  
- **Settings**: Notifications, language, help, app info.  
- **Teacher**:  
  - **Landing & Sign-Up**: Teachers register and access their dashboard.
  - **Dashboard**: Overview of classes, quizzes, and student progress.
  - **Quiz Management**: Create, edit, or delete quizzes.
  - **Student Monitoring**: View student details, performance.
  - **Reports**: Check class-wide insights and learning trends.
- **Student**:  
  - **Landing & Sign-Up**: Users enter the app and create an account as a student.
  - **Dashboard**: Main hub showing quizzes, progress, and quick navigation.
  - **Quiz Details & Start**: View quiz info and begin solving.
  - **Recording & Results**: Answers are recorded and results shown with basic analytics.
  - **Reports & Profile**: Students can track performance trends and edit personal settings.  

---

## 8. Data Governance & Ethics
- **Consent Management**: Capture explicit guardian consent for minors; persist consent version, timestamp, and policy reference; re-consent triggered after substantive policy updates.
- **Data Minimization**: Collect only essential PII (name, email, role); redact STT transcripts before downstream analytics to remove sensitive phrases; anonymize aggregated reports.
- **Bias Monitoring**: Quarterly review of AI scoring across demographic cohorts; maintain fairness dashboard (gender, grade level, language proficiency); flag deviations greater than ±5%.
- **Audit Trail**: Immutable logs for role changes, assignment edits, AI override actions, and data exports; provide downloadable audit bundle for compliance reviews.
- **Incident Response**: 24-hour notification SLA for data incidents; conduct semiannual tabletop exercises; maintain breach communication templates and root-cause playbooks.

---

## 9. Release & QA Checklist
 - **Static & Formatting Checks**: GitHub Actions workflow `.github/workflows/precommit.yml` runs `pre-commit run --all-files` on every push/PR. Locally, contributors install the same hooks via `pre-commit install` (`DEVELOPMENT.md`).
 - **Backend Test Suite**: Pytest is the canonical runner (`requirements.txt` includes pytest/pytest-django). Integration coverage lives under `backend/tests/test_integration.py` and feature modules in `assignments/`, `courses/`, `submissions/`, etc. Command: `cd backend && pytest -q`.
 - **Frontend Instrumentation Tests**: Android UI and ViewModel tests reside in `frontend/app/src/androidTest/...` with a custom `HiltTestRunner`. Developers trigger them manually with `./gradlew connectedAndroidTest`; there is no CI job yet.
 - **Manual Smoke Tests**: README/DEVELOPMENT docs do not define formal UAT; current practice is to exercise teacher and student happy-paths using the Django API integration test as a guide.
 - **Release Process**: No automated deployment gate exists. Builds are produced manually from Android Studio / `./gradlew assembleRelease`, and backend is run via `python manage.py runserver`. Rollback, staging, and monitoring steps remain TODO.
 - **Documentation Handoff**: Release notes or FAQs are not generated by tooling. Changes are shared ad hoc in the repository; there is no localization pipeline for KR/EN strings beyond the hard-coded copy found in the Kotlin sources.