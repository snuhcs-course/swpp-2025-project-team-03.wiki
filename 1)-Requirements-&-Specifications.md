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
   - As a user, I can update settings (notifications, help, app info).  

2. **Teacher Role**  
   - As a teacher, I can access my dashboard and see all created assignments.  
   - As a teacher, I can create assignments with title, description, due date, class selection.
   - As a teacher, I can upload pdf files, so that students can participate in conversational review sessions based on the pdf files.
   - As a teacher, I can set the curriculum of a class, so that I can notice curriculum of a class to students.
   - As a teacher, I can register classes, so that I can manage contents of classes and students who participate in my classes.
   - As a teacher, I can view student submissions, correctness, and certainty levels.
   - As a teacher, I can invite students to the class created, using students’ ID. I can also kick out students for those who quit the course.  
   - As a teacher, I can send messages to the whole class or individual students.
   - As a teacher, I can get report (pdf) which contains students’ academic achievement based on their verbal response to the question.  

3. **Student Role**
   - As a student, I can accept an invitation, so that I can get access to the class.
   - As a student, I can receive assigned homework and submit before the deadline.  
   - As a student, I can record my voice answers. The app converts them via STT into text + timestamps.  
   - As a student, I receive AI-generated follow-up questions based on my previous answers.
   - As a student, I can check my learning status, so that I can make sure that my review was done well.  
   - As a student, I can review my performance report: answers, model answers, correctness, certainty, and score.  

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

**Scenario: Teacher sets curriculum of a class**

- **Given** that I have already created a class,
- **when** I add or update the curriculum for the class,
- **then** the curriculum should be saved in the system, and enrolled students should be able to check the curriculum.

**Scenario: Teacher registers a new class**

- **Given** that I am logged in as a teacher,
- **when** I create a new class with required information (title, description, schedule etc.),
- **then** the class should appear in my teacher dashboard, and I should be able to manage class contents and student list.

**Scenario: Teacher invites students**

- **Given** that I have created a class,
- **when** I enter a student’s ID and send an invitation,
- **then** the student should receive an invitation to join the class.

**Scenario: Teacher removes student**

- **Given** that a student has enrolled in my class,
- **when** I choose to remove the student,
- **then** the student should no longer have access to the class materials or sessions.

**Scenario: Teacher want to check generated reports**

- **Given** that students have completed voice quiz sessions,
- **when** I request a report of their academic achievement,
- **then** the system should generate a PDF report. And the report should include each student’s performance based on verbal responses. So I can analyze and use it for teaching

**Scenario: Student accepts an invitation to join a class**

- **Given** that I am a student with a valid invitation,
- **when** I accept the invitation from the teacher of my class,
- **then** I should gain access to the class materials, sessions, and quizzes.


**Scenario: Student participates in a voice quiz session**

- **Given** that I am a student enrolled in a class,
- **when** I start a voice-based quiz session,
- **then** the system should listen to my verbal responses, and provide feedback to teacher’s app.


**Scenario: Student selects a class to take quizzes from**

- **Given** that I am a student enrolled in multiple classes,
- **when** I choose a specific class before starting a quiz,
- **then** the quiz questions should align with the curriculum of the chosen class.


**Scenario: Student checks their learning progress**

- **Given** that I am a student who has completed quiz sessions,
- **when** I open my learning dashboard,
- **then** I should see a progress indicator (e.g., traffic-light or percentage) so that  I can confirm whether I’ve reviewed sufficiently and know which areas need improvement.**er the class**

---

## 6. Non-Functional Requirements
- **Latency**: AI feedback (quiz or evaluation) in < 15 seconds.  
- **Reliability**: Ensure submission integrity (voice files, STT transcription, evaluation logs).  
- **Usability**: Simple onboarding for both students and teachers. 
- **Scalability**: Supports multiple concurrent quiz sessions 

---

## 7. User Interface Requirements
### Wireframes
**Teacher Wireframe**
![Teacher Wireframe](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-03/main/docs/images/Wireframe_teacher_iter3_fixed.png)

**Student Wireframe**
![Student Wireframe](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-03/main/docs/images/Wireframe_student_iter3_fixed.png)

### Failure Cases
- **Teacher Flow**
  - If the uploaded PDF fails to parse, show **“Upload failed, please retry.”**
  - If the uploaded file is not a PDF, show **“Unsupported file type.”**
  - If quiz generation takes too long or times out, show **“Generating quiz… please wait or try again later.”**
  - If the teacher tries to create a class without a class name, show **“Class name is required.”**
  - If adding a student fails due to invalid student ID/email, show **“Student not found.”**
  - If server communication fails while saving an assignment, show **“Network error, draft saved locally.”**
  - If the teacher attempts to open assignment results but data is missing, show **“Report unavailable, please refresh.”**
  - If a removed student’s detail page is accessed through a stale link, show **“This student is no longer enrolled.”**

- **Student Flow**
  - If microphone permission is denied, show alert and guide the user to system settings.
  - If STT transcription fails, show **“Could not recognize voice, please try again.”**
  - If the quiz session is interrupted by network loss, show **“Connection lost. Reconnecting…”** and pause recording.
  - If the student tries to access an expired or disabled quiz, show **“This assignment is no longer available.”**
  - If no audio is detected during recording, show **“No speech detected. Please try again.”**
  - If answer submission fails due to timeout, show **“Submission failed. Retrying…”** and auto-retry in background.
  - If adaptive feedback fails to load, show **“Unable to generate feedback right now.”**
  - If the quiz is exited mid-question, show confirm modal: **“Leave quiz? Your progress will be saved.”**

### Key Screens Overview
- **Onboarding**: Role selection (student/teacher), sign-up/login.  
- **Settings**: Notifications, language, help, app info.  
- **Teacher**:  
  - **Landing & Sign-Up**: Teachers register and access their dashboard.
  - **Dashboard**: Overview of classes, quizzes, and student progress.
  - **Quiz Management**: Create, edit, or delete quizzes.
  - **Student Monitoring**: View student details, performance, and send feedback.
  - **Reports**: Check class-wide insights and learning trends.
- **Student**:  
  - **Landing & Sign-Up**: Users enter the app and create an account as a student.
  - **Dashboard**: Main hub showing quizzes, progress, and quick navigation.
  - **Quiz Details & Start**: View quiz info and begin solving.
  - **Recording & Results**: Answers are recorded and results shown with basic analytics.
  - **Reports & Profile**: Students can track performance trends and edit personal settings.
