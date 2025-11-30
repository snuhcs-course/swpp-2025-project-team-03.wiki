## 0. Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. Project Abstract](#2-Project-Abstract)
- [3. Customer](#3-Customer)
- [4. Competitive Landscape](#4-Competitive-Landscape)
- [5. Adaptive Feedback Buckets](#5-Adaptive-Feedback-Buckets)
  - [Why voice?](#why-voice)
  - [Why 4 buckets?](#why-4-buckets)
- [6. Functional Requirements](#6-Functional-Requirements)
  - [User Stories & Acceptance Criteria](#user-stories--acceptance-criteria)
    - [Key Stories](#a-key-stories)
    - [Common](#b-common)
    - [Teacher Flow](#c-teacher-flow)
    - [Student Flow](#d-student-flow)
- [7. Non-Functional Requirements](#7-Non-Functional-Requirements)
- [8. User Interface Requirements](#8-User-Interface-Requirements)
  - [Key Screens](#Key-Screens)
  - [Wireframes](#Wireframes)
  - [Failure Cases](#Failure-cases)
- [9. Data Governance & Ethics](#9-data-governance--ethics)
- [10. Release & QA Checklist](#10-release--qa-checklist)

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
| 3.1    | 2025-11-11 | Updated User Stories, Release & QA Checklist|
| 3.2    | 2025-11-15 | Updated Failure case & WireFrame |
| 4.1    | 2025-11-26 | Updated User Acceptance Criteria |
| 4.2    | 2025-11-29 | Updated Adaptive Feedback Buckets |
| 4.3    | 2025-11-30 | Updated Failure cases |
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

## 5. Adaptive Feedback Buckets
To provide more meaningful and pedagogically grounded feedback, we classify each student response using a two-dimensional rubric: semantic correctness and predicted confidence. This results in four rule-based feedback buckets:
- `A`: correct & confident
- `B`: correct but unconfident
- `C`: incorrect but confident
- `D`: incorrect & unconfident

This design acknowledges that binary correctness alone is insufficient to capture a learner’s actual understanding or affective state. Confidence is inferred from acoustic and semantic features—such as silence ratio, pitch dynamics, and topic coherence—using a lightweight regression model. Correctness is evaluated via a robust LLM-based judgment function.

Each of the four cases triggers a distinct follow-up strategy:
- `A` encourages deeper or more challenging extensions,
- `B` focuses on affirming knowledge and reinforcing self-efficacy,
- `C` addresses potential misconceptions through guided reflection,
- `D` offers gentle re-teaching of foundational ideas.

By structuring feedback in this way, the system aligns with principles from affective tutoring and scaffolding theory—without overengineering complexity. This helps ensure that learners receive not only reactive corrections, but adaptive, confidence-aware prompts that are sensitive to both what they know and how sure they are about their understanding.

### Why voice?

We focus on voice-based features not only for convenience, but because speech naturally encodes metacognitive signals. A body of research—including work on prosodic markers of confidence and uncertainty (e.g., `pitch slope`, `silence ratio`, `RMS intensity`)—shows that hesitation, final intonation, and timing patterns reliably correlate with a speaker's internal confidence state. For example, rising terminal contours or extended silent pauses often reflect uncertainty, while clear falling intonation and steady pacing indicate stronger conviction. Such signals are especially salient around key content words and sentence endings, providing fine-grained cues that surface-level correctness cannot reveal.

Moreover, recent findings on pausing behavior suggest that unplanned pauses—particularly within clauses—often stem from cognitive or emotional load, such as lexical retrieval difficulty, conceptual confusion, or performance anxiety. In contrast, brief clause-final pauses can be strategic and communicative. By analyzing not just what was said but how it was delivered, our system captures these subtle yet pedagogically meaningful aspects of learner state.

In short, integrating prosodic and temporal speech features allows us to infer learner confidence more holistically, supporting feedback that respects both knowledge and fluency under uncertainty.

### Why 4 buckets?

We adopt a four-bucket framework—rather than a continuous scale or binary feedback—for both conceptual clarity and practical instructional value. This quadrant-based design allows the system to distinguish not only between correct and incorrect responses, but also between confident and unconfident delivery. These distinctions enable more targeted feedback strategies that reflect both cognitive understanding and metacognitive awareness.

For example, a confident but incorrect response (`C`) may indicate a misconception worth addressing directly, while an unconfident but correct response (`B`) may call for encouragement to strengthen self-efficacy. In contrast, learners who are both unconfident and incorrect (`D`) often require foundational support, whereas those who are correct and confident (`A`) benefit more from extension or challenge.

The four-category scheme also improves interpretability and actionability. Rather than relying on abstract or opaque model outputs, it provides discrete, pedagogically meaningful labels that simplify downstream decisions and make the system's behavior more transparent to both developers and educators. Educational research supports this kind of alignment between learner performance, confidence, and adaptive feedback—leading to better calibration, reflection, and long-term learning gains.

---

## 6. Functional Requirements
### User Stories & Acceptance Criteria

### A. Key Stories

**As a registered teacher user, I can create a new class with a title, subject, and description, and enroll students into the class, so that I can organize enrolled students and assignments separately by class.**
<details>
<summary>Acceptance Criteria</summary>
</details>

**As a registered teacher user who manages a class, I can upload a PDF learning material and generate a quiz assignment from it, so that enrolled students can view and take the quiz.**
<details>
<summary>Acceptance Criteria</summary>
</details>

**As a registered student user enrolled in the class, I can start a conversational quiz sessions and submit my spoken answers, so that my submission is recorded and I can receive AI-generated follow-up questions tailored to my weak areas.**
<details>
<summary>Acceptance Criteria</summary>
</details>

**As a registered student user enrolled in the class, I can review my completed assignment and view the report, so that I can understand which questions I answered correctly or incorrectly.**
<details>
<summary>Acceptance Criteria</summary>
</details>

**As a registered teacher user who manages the class, I can access each enrolled student's statistics and reports based on Korean curriculum standards, so that I can assess their understandings and identify weak areas.**
<details>
<summary>Acceptance Criteria</summary>
</details>

### B. Common
### Profile

**User Story:**
As a registered user (either teacher or student), I can view my profile so that I can confirm I'm logged into the correct account.

**Acceptance Criteria:**
- Given that a registered user (either teacher or student) is logged into the app
- And the user taps the profile icon in the top-right corner
- When the user is redirected to the account page
- Then the page displays the user's name, email, and role

### Account

**User Story:**
As a registered user (either teacher or student), I can log out of my account so that I can securely end my session and prevent unauthorized access to my information.

**Acceptance Criteria:**
- Given that a registered user (either teacher or student) is logged into the app
- And the user is on a screen where the logout button is visible in the top-right corner
- When the user taps the logout button
- Then a modal appears with the message "로그아웃하시겠습니까?" and two options: "취소" and "로그아웃"
- When the user selects the "로그아웃" button in the modal
- Then the user is successfully logged out
- And the app clears the user session and returns to the login screen

**User Story:**
As a registered user (either teacher or student), I can delete my account and all associated data, so that I have full control over my personal information and can permanently remove my presence from the app.

**Acceptance Criteria:**
- Given that a registered user (either teacher or student) is on the account page
- And a "Delete Account" button is visible at the bottom of the page
- When the user taps the "Delete Account" button
- Then a modal appears showing the message "계정을 삭제하시겠습니까? 삭제 후에는 복구할 수 없습니다"
- And the modal contains two options: "취소" and "계정 삭제"
- When the user selects the "계정 삭제" button
- Then the user's account and associated data are permanently deleted
- And the app logs the user out and returns to the login page

### Tutorial

**User Story:**
As a newly registered user, I can view an onboarding tutorial, so that I can learn how to use the service for the first time.

**Acceptance Criteria:**
- Given that a user has just completed registration and logged in for the first time
- When the app loads for the first time
- Then the onboarding tutorial screen appears automatically
- And the user can swipe left or right to navigate through the tutorial

**User Story:**
As a registered user, I can reset and rewatch the tutorial, so that I can revisit the onboarding instructions whenever I need them.

**Acceptance Criteria:**
- Given that a registered user is on the account page
- And a "Reset Tutorial" option is visible
- When the user taps the "Reset Tutorial" option
- Then a confirmation modal appears with reset options
- When the user confirms by selecting the reset button
- Then the tutorial is reset and the tutorial is shown right away

### App Info

**User Story:**
As a registered user, I can view information about the app (developer, build number, last update date, platform) and the inquiry email, so that I can verify app details and know how to contact support when needed.

**Acceptance Criteria:**
- Given that a registered user is on the account page
- And a menu item labeled "App Info" is visible
- When the user taps the "App Info" menu
- Then the user is redirected to the app info page
- And the page displays the developer name, build number, last update date, platform, and the inquiry email

### C. Teacher Flow
### Assignment

**User Story:**
As a registered teacher, I can view the list of assignments distributed to a class I manage so that I can easily track which tasks have been shared with that class.

**Acceptance Criteria:**
- Given that a registered teacher is on the class page
- And the teacher can see a list of class cards
- When the teacher taps a class card
- Then the teacher is redirected to the class management page
- And the page displays the list of assignments distributed to that class

**User Story:**
As a registered teacher, I can view the submission rate, average score, number of submitted students, and individual grading results for a specific assignment, so that I can understand the overall class performance and review how each student performed.

**Acceptance Criteria:**
- Given that a registered teacher is on the home screen or the class management page
- And the teacher can see a list of assignments
- When the teacher selects a specific assignment
- Then the teacher is redirected to the assignment detail page
- And the page displays the submission rate, average score, number of submitted students, and individual grading results for that assignment

**User Story:**
As a registered teacher, I can edit the title, description, and due date of an assignment I previously created, so that I can update or correct the assignment information when necessary.

**Acceptance Criteria:**
- Given that a registered teacher is on the assignment detail page
- And an "Edit Assignment" button is visible
- When the teacher taps the "Edit Assignment" button
- Then the teacher is redirected to the assignment edit page
- And the page displays a form with editable fields for title, description, and due date
- When the teacher enters the desired information in the form
- And the teacher taps the "Save" button at the bottom of the page
- Then the assignment information is updated
- And the teacher is redirected back to the assignment detail page with the updated information

**User Story:**
As a registered teacher, I can delete an assignment that I previously created, so that I can remove outdated or incorrect assignments from my class.

**Acceptance Criteria:**
- Given that a registered teacher is on the assignment detail page
- And the teacher taps the "Edit Assignment" button
- Then the teacher is redirected to the assignment edit page
- And a "Delete Assignment" button is visible at the bottom of the page
- When the teacher taps the "Delete Assignment" button
- Then a confirmation modal appears with the message "정말로 이 과제를 삭제하시겠습니까? 삭제된 과제는 복구할 수 없습니다"
- And the modal contains two options: "취소" and "삭제"
- When the teacher selects the "삭제" button
- Then the assignment is permanently deleted
- And the teacher is redirected back to the class management page

### Class

**User Story:**
As a registered teacher, I can delete a class I manage so that all assignments and student-related data associated with that class are removed together.

**Acceptance Criteria:**
- Given that a registered teacher is on the class management page
- And the teacher can see a list of class cards
- And each class card has a red trash icon button in the top-right corner
- When the teacher taps the trash icon button on a class card
- Then a confirmation modal appears with the message "수업을 삭제하시겠습니까? 삭제하면 되돌릴 수 없어요"
- And the modal contains two options: "취소" and "삭제하기"
- When the teacher selects the "삭제하기" button
- Then the class is permanently deleted
- And all assignments and student-related data associated with that class are removed
- And the class card is removed from the class list

**User Story:**
As a registered teacher, I can view the list of students in a class I manage and check the class's assignment submission rate, so that I can understand who is enrolled and how actively students are participating.

**Acceptance Criteria:**
- Given that a registered teacher is on the class management page
- And the teacher can see a list of class cards
- And each class card has a "Student Detail" button in the bottom-right corner
- When the teacher taps the "Student Detail" button on a class card
- Then the teacher is redirected to the student management page
- And the page displays the assignment submission rate and the list of students enrolled in that class

**User Story:**
As a registered teacher, I can remove a student from a class I manage, so that I can maintain accurate class membership and ensure that only the appropriate students remain assigned to the class.

**Acceptance Criteria:**
- Given that a registered teacher is on the student management page for a class they manage
- And a "Delete student" button is visible
- When the teacher taps the "Delete student" button
- Then a bottom sheet appears showing the list of students with checkboxes
- When the teacher checks the students they want to remove
- And the teacher taps the "Delete" button in the bottom sheet
- Then the selected students are removed from that class
- And the student list for that class is updated to reflect the removal

### D. Student Flow
### Assignment Results

**User Story:**
As a registered student, I can view the grading results, score, and submission date for an assignment I submitted, so that I can understand my performance, confirm when I turned in the assignment, and review which questions I got right or wrong.

**Acceptance Criteria:**
- Given that a registered student is on the home screen
- And the student taps the "Report" tab at the bottom
- Then the student is redirected to the learning report page
- And the page displays a list of completed assignments
- And each assignment in the list shows the submission date
- When the student taps the "View Report" button for a desired assignment
- Then the student is redirected to the assignment report page
- And the page displays the grading results, score, and detailed question-by-question results (correct/incorrect)

### Assignment List

**User Story:**
As a registered student, I can view all my assigned assignments categorized by status (all, not started, in progress), so that I can easily understand what tasks I need to start, continue, or complete.

**Acceptance Criteria:**
- Given that a registered student is on the home screen
- And filter buttons are visible: "전체" (All), "시작 안함" (Not Started), "진행 중" (In Progress)
- When the student taps one of the filter buttons
- Then the assignment list below is filtered to show only assignments matching the selected status
- And the filtered assignments are displayed with their status information

### Assignment Progress

**User Story:**
As a registered student, I can view the progress, total number of questions, and due date of each assignment, so that I can easily track how much work I have completed and plan my time before the deadline.

**Acceptance Criteria:**
- Given that a registered student is on the home screen
- And the student can see a list of assignment cards
- When the student taps an assignment card
- Then the student is redirected to the assignment detail page
- And the page displays the assignment's progress, total number of questions, and due date

### Continue Assignment

**User Story:**
As a registered student, I can continue an assignment that I previously started, so that I can resume my work without losing progress and complete the assignment at my own pace.

**Acceptance Criteria:**
- Given that a registered student is on the home screen
- And the student has an in-progress assignment
- When the student taps the "이어하기" (Continue) tab at the bottom
- Then the in-progress assignment information is displayed
- And a "Start Assignment" button is visible at the bottom
- When the student taps the "Start Assignment" button
- Then the student is redirected to the assignment screen
- And the assignment resumes from where the student left off, preserving all previous progress

---

## 7. Non-Functional Requirements
- **Latency**: AI feedback (quiz or evaluation) in < 15 seconds.  
- **Reliability**: Ensure submission integrity (voice files, STT transcription, evaluation logs).  
- **Usability**: Simple onboarding for both students and teachers. 
- **Scalability**: Supports multiple concurrent quiz sessions 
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

## 8. User Interface Requirements

### Key Screens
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

### Wireframes
**Teacher Wireframe**
[![teacher wireframe](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-03/main/docs/images/teacher-wireframe.png)](https://github.com/snuhcs-course/swpp-2025-project-team-03/blob/main/docs/images/teacher-wireframe.png)


**Student Wireframe**
[![student wireframe](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-03/main/docs/images/student-wireframe.png)](https://github.com/snuhcs-course/swpp-2025-project-team-03/blob/main/docs/images/student-wireframe.png)

---

### Risk Management & Dealing Failure Cases

The application provides user-friendly messages in all error scenarios. Backend APIs return structured error responses with Korean messages. Frontend ViewModels catch exceptions from Repository layers and display error messages to users. When network errors occur, the frontend generally displays "네트워크가 불안정합니다" (Network is unstable) either as a Toast or an in-screen message, distinct from generic error states.

**Note that backend error messages are written in clear, user-friendly language to help users understand the situation in a reassuring and helpful manner. They are not raw terminal or stacktrace logs**

Database operations are protected using Django's `transaction.atomic()` decorator/context manager (implemented in `backend/questions/views.py`). This ensures that multi-step operations either complete entirely or roll back completely, preventing partial saves or inconsistent database states.


**Authentication**

| Trigger                             | Displayed copy (original string → English meaning)                                  | Location                                                 |
| ----------------------------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Email field submitted empty         | “이메일을 입력해주세요” → “Please enter your email.”                                | `LoginScreen`, `SignupScreen`, email field error text    |
| Password field submitted empty      | “비밀번호를 입력해주세요” → “Please enter your password.”                           | `LoginScreen`, `SignupScreen`, password field error text |
| Name field submitted empty          | “이름을 입력해주세요” → “Please enter your name.”                                   | `SignupScreen`, name field error text                    |
| Confirm password field empty        | “비밀번호 확인을 입력해주세요” → “Please confirm your password.”                    | `SignupScreen`, confirm password field error text        |
| Passwords do not match              | “비밀번호가 일치하지 않습니다” → “Passwords do not match.”                          | `SignupScreen`, confirm password field error text        |
| Password shorter than 6 chars       | “비밀번호는 최소 6자 이상이어야 합니다” → “Password must be at least 6 characters.” | `SignupScreen`, password field error text                |
| Invalid credentials / General error | Backend message (e.g., "이메일 또는 비밀번호가 올바르지 않습니다")                  | `LoginScreen`, error card                                |
| Network failure during auth         | “네트워크 연결을 확인하고 다시 시도해주세요” (or similar backend msg)               | `LoginScreen`, `SignupScreen`, error card                |

**Teacher Flow**

| Trigger                               | Displayed copy (original string → English meaning)                         | Location                                                |
| ------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------- |
| Class list fetch fails (Network)      | “네트워크가 불안정합니다” → “Network is unstable.”                         | `TeacherClassesScreen`, empty state                     |
| Class list is empty                   | “반이 없습니다” → “No classes found.”                                      | `TeacherClassesScreen`, empty state                     |
| Assignment list fetch fails (Network) | “네트워크가 불안정합니다” → “Network is unstable.”                         | `TeacherAssignmentResultsScreen`, empty state           |
| Assignment results list is empty      | “제출된 과제가 없습니다” → “No submissions yet.”                           | `TeacherAssignmentResultsScreen`, empty state           |
| Detailed report fetch fails (Network) | “네트워크가 불안정합니다” → “Network is unstable.”                         | `AssignmentDetailedResultsScreen`, empty state          |
| Detailed report fetch fails (General) | “오류가 발생했습니다” + backend message                                    | `AssignmentDetailedResultsScreen`, error state card     |
| Student report fetch fails (Network)  | “네트워크가 불안정합니다” → “Network is unstable.”                         | `TeacherStudentReportScreen`, empty state               |
| Student report fetch fails (General)  | “리포트를 불러올 수 없습니다” + backend message                            | `TeacherStudentReportScreen`, error state card          |
| Student report has no data            | “리포트 데이터가 없습니다” → “No report data found.”                       | `TeacherStudentReportScreen`, empty state               |
| Student report has no submissions     | “제출한 과제가 없습니다” → “No submitted assignments.”                     | `TeacherStudentReportScreen`, empty state               |
| Student result fetch fails (Network)  | “네트워크가 불안정합니다” → “Network is unstable.”                         | `TeacherStudentAssignmentDetailScreen`, empty state     |
| Student result not found              | “학생 결과를 찾을 수 없습니다” → “Student result not found.”               | `TeacherStudentAssignmentDetailScreen`, empty state     |
| Class creation success                | “수업이 생성되었습니다.” → “Class created.”                                | `TeacherClassesScreen`, Toast                           |
| Class deletion success                | “{ClassName} 수업이 삭제되었어요” → “{ClassName} class deleted.”           | `TeacherClassesScreen`, Toast                           |
| Class deletion failure                | “수업 삭제에 실패했어요” → “Failed to delete class.”                       | `TeacherClassesScreen`, Toast                           |
| PDF upload failure                    | “PDF 업로드 실패: {message}”                                               | `CreateAssignmentScreen`, error banner                  |
| Assignment creation failure           | “과제 생성 실패: {message}”                                                | `CreateAssignmentScreen`, error banner                  |
| PDF file too large (>10MB)            | “파일 용량이 너무 큽니다. 최대 10MB까지 업로드 가능합니다.”                | `CreateAssignmentScreen`, file selection error          |
| Assignment title invalid char         | “'/' 문자는 사용할 수 없어요.” → “'/' character is not allowed.”           | `CreateAssignmentScreen`, title field error             |
| Invalid question count                | “문제 개수는 1 이상이어야 합니다” → “Question count must be at least 1.”   | `CreateAssignmentScreen`, question count error          |
| Class not selected warning            | “⚠️ 반을 먼저 선택해주세요” → “Please select a class first.”               | `CreateAssignmentScreen`, student selection area        |
| No students in selected class         | “해당 반에 학생이 등록되지 않았습니다.” → “No students enrolled in class.” | `CreateAssignmentScreen`, student selection area        |
| Edit assignment validation fail       | “필수 항목을 모두 입력하고 올바른 형식인지 확인해주세요.”                  | `EditAssignmentScreen`, Alert Dialog                    |
| Edit assignment missing ID            | “수정할 과제 ID를 찾을 수 없습니다.” → “Assignment ID not found.”          | `EditAssignmentScreen`, Alert Dialog                    |
| Edit assignment update success        | “과제가 성공적으로 수정되었습니다.”                                        | `EditAssignmentScreen`, Toast                           |
| Edit assignment update failure        | “과제 수정에 실패했습니다. 인터넷 연결을 확인하세요.”                      | `EditAssignmentScreen`, Toast                           |
| Assignment deletion success           | “과제가 성공적으로 삭제되었습니다.”                                        | `EditAssignmentScreen`, Toast                           |
| Assignment deletion failure           | “과제 삭제에 실패했습니다. 인터넷 연결을 확인하세요.”                      | `EditAssignmentScreen`, Toast                           |
| Network error (general)               | “네트워크가 불안정합니다.”                                                 | `EditAssignmentScreen`, `AssignmentDetailScreen`, Toast |


**Student Flow**

| Trigger                                     | Displayed copy (original string → English meaning)                       | Location                                          |
| ------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------- |
| Dashboard fetch fails (Network)             | “네트워크가 불안정합니다” → “Network is unstable.”                       | `StudentDashboardScreen`, empty state             |
| Dashboard has no assignments                | “과제가 없습니다” → “No assignments available.”                          | `StudentDashboardScreen`, empty state             |
| Recent assignment fetch fails (Network)     | “네트워크가 불안정합니다” → “Network is unstable.”                       | `NoRecentAssignmentScreen`, empty state           |
| No recent assignment                        | “이어할 과제가 없습니다” → “Nothing to continue.”                        | `NoRecentAssignmentScreen`, empty state           |
| Completed assignments fetch fails (Network) | “네트워크가 불안정합니다” → “Network is unstable.”                       | `ReportScreen`, empty state                       |
| No completed assignments                    | “완료한 과제가 없습니다” → “No completed assignments.”                   | `ReportScreen`, empty state                       |
| Assignment detail fetch fails (Network)     | “네트워크가 불안정합니다.” (Toast)                                       | `AssignmentDetailScreen`, Toast                   |
| Assignment detail fetch fails (General)     | Backend error message                                                    | `AssignmentDetailScreen`, error card (if no data) |
| Assignment statistics fetch fails           | “통계를 확인할 수 없습니다” → “Cannot verify statistics.”                | `AssignmentDetailScreen`, error card/Toast        |
| Incomplete assignment check                 | “아직 모든 문제를 완료하지 못했습니다.” → “All questions not completed.” | `AssignmentDetailScreen`, error card/Toast        |
| Submission/Recording error                  | Backend error message or “오류가 발생했습니다”                           | `AssignmentDetailScreen`, error card              |

**Notes**

- The application uses `ErrorMessageMapper` to detect network-related exceptions (timeouts, connection refused, etc.).
- When a network error is detected, the UI consistently presents "네트워크가 불안정합니다" (Network is unstable) to the user, distinguishing it from logical or server-side errors.
- For lists (dashboards, results), this message appears in the empty state area.
- For actions (saving, updating), it typically appears as a Toast message.

---

## 9. Data Governance & Ethics
- **Consent Management**: Planning to capture explicit guardian consent for minors; persist consent version, timestamp, and policy reference; re-consent triggered after substantive policy updates.
- **Data Minimization**: Collect only essential PII (name, email, role); redact STT transcripts before downstream analytics to remove sensitive phrases; anonymize aggregated reports.
- **Audit Logging**: We record key user actions such as account deletion, assignment edits, and role changes in server logs. These logs are preserved for debugging and accountability purposes.
- **Incident Response**: If something goes wrong, we keep a record and check it manually to fix the problem. Important issues are written down for later improvement.

---

## 10. Release & QA Checklist
 - **Static & Formatting Checks**: GitHub Actions workflow `.github/workflows/precommit.yml` runs `pre-commit run --all-files` on every push/PR. Locally, contributors install the same hooks via `pre-commit install` (`DEVELOPMENT.md`).
 - **Backend Test Suite**: Pytest is the canonical runner (`requirements.txt` includes pytest/pytest-django). Integration coverage lives under `backend/tests/test_integration.py` and feature modules in `assignments/`, `courses/`, `submissions/`, etc. Command: `cd backend && pytest -q`.
 - **Frontend Instrumentation Tests**: Android UI and ViewModel tests reside in `frontend/app/src/androidTest/...` with a custom `HiltTestRunner`.