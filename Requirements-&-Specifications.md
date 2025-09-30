## 1. Document Revision History
| Version | Date       | Message              |
|---------|------------|----------------------|
| 0.1     | 2025-09-24 | Initial draft created |
| 0.2    | 2025-09-30 | Added login, roles, class & assignment flows |

---

## 2. Project Abstract
This platform is an **AI-powered learning and assignment management system**.  
Users (students and teachers) can register with role-based accounts, manage courses and assignments, and interact with AI-driven personalized assessments. The system integrates a Jetpack Compose frontend, FastAPI backend with MySQL, and GPT-based AI server. Key features include AI-generated continuous question-answer quizzes, STT (Speech-to-Text) based student responses, and detailed performance reports.

---

## 3. Customer
- **Primary users**:  
  - **Students**: Complete assignments, record voice answers, receive AI-driven personalized follow-up questions, and review performance reports.  
  - **Teachers**: Manage classes, create/edit assignments, view student submissions, and send feedback.  

- **Secondary users**:  
  - Educational institutions seeking **AI-enhanced comprehension and evaluation tools**.

---

## 4. Competitive Landscape
| Feature                        | Baseline LMS | Competitor X | Our System |
|--------------------------------|---------------|--------------|------------|
| Role-based sign-up (student/teacher) | O             | O            | O          |
| Class & assignment dashboard   | O             | O            | O          |
| AI continuous Q&A quiz         | X             | X            | O          |
| STT-based voice submission     | X             | X            | O          |
| PDF & curriculum-based quiz generation | X       | X            | O          |
| Personalized performance report| X             | X            | O          |
| Messaging (teacher → class/student) | O         | X            | O          |

---

## 5. Functional Requirements
### User Stories
1. **Account & Roles**  
   - As a user, I can sign up with my name, email, password, and role (student/teacher).  
   - As a user, I can log in with email and password.  
   - As a user, I can update settings (notifications, language, help, app info).  

2. **Teacher Role**  
   - As a teacher, I can access my dashboard and see all created assignments.  
   - As a teacher, I can create/edit assignments with title, description, due date, class selection, type (PDF-based, curriculum-based).  
   - As a teacher, I can upload PDFs and select curriculum to let AI generate quiz questions.  
   - As a teacher, I can view student submissions, correctness, and certainty levels.  
   - As a teacher, I can send messages to the whole class or individual students.  

3. **Student Role**  
   - As a student, I can receive assigned homework and submit before the deadline.  
   - As a student, I can record my voice answers. The app converts them via STT into text + timestamps.  
   - As a student, I receive AI-generated follow-up questions based on my previous answers.  
   - As a student, I can review my performance report: answers, model answers, correctness, certainty, and score.  

4. **AI Features**  
   - AI generates continuous adaptive Q&A quizzes.  
   - AI evaluates answers based on correctness and certainty.  
   - AI provides tailored follow-up questions to reinforce weak areas.  

---

## 6. Non-Functional Requirements
- **Latency**: AI feedback (quiz or evaluation) in < 5 seconds.  
- **Scalability**: Support at least 10,000 concurrent users.  
- **Security**: Role-based authentication, encrypted passwords, secure storage of audio and text.  
- **Reliability**: Ensure submission integrity (voice files, STT transcription, evaluation logs).  
- **Usability**: Simple onboarding for both students and teachers.  

---

## 7. User Interface Requirements
### Wireframes (to be added)
- **Onboarding**: Role selection (student/teacher), sign-up/login.  
- **Settings**: Notifications, language, help, app info.  
- **Teacher Dashboard**:  
  - Assignment list view  
  - Assignment creation/edit form  
  - Student submission detail view (answer correctness, certainty, scores)  
  - Messaging interface (class/student level)  
- **Student Dashboard**:  
  - Assignment list (with due dates)  
  - Voice recording submission UI  
  - AI quiz interaction screen (continuous Q&A flow)  
  - Report screen (answers vs. model answers, review, scores).  
