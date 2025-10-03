## 1. Document Revision History
| Version | Date       | Message              |
|---------|------------|----------------------|
| 0.1     | 2025-10-02 | Initial draft created |

---

## 2. System Design
### 2.1 System Architecture
- **Frontend**: Jetpack Compose + Retrofit
- **Backend**: Django + MySQL  
- **AI Server**: Gemini Flash API  
- **Pattern**: Client–Server with API integration  

<img src="https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-03/refs/heads/main/docs/images/architecture_diagram.png" width="800">

---

### 2.2 Class Diagrams & Data Models
- **Frontend**: Show class diagram (BookListPage, BookViewerPage, SummaryPage, QuizPage, SettingsPage).
![Class Diagram Front](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-03/main/docs/images/class%20diagram_front.png)
- **Backend**: Show service/entity structure.
![Class Diagram Back](https://github.com/snuhcs-course/swpp-2025-project-team-03/blob/main/docs/images/class%20diagram_backend.png)
- **Database**
![ERD_prototype](https://github.com/snuhcs-course/swpp-2025-project-team-03/blob/main/docs/images/ERD_prototype.png)
The following diagram illustrates an Entity Relationship Diagram (ERD) outlining the Django models for our tutoring and AI quiz service. Each entity corresponds to a key feature in the platform, and the relationships define how classes, assignments, and personalized learning are connected. 
<br>
Accounts are distinguished by role (student or teacher), and students register for classes through enrollments. Each class contains a foreign key to the subject, and the subject holds a foreign key to the topic. And assignments are created under these classes with structured deadlines and question sets. Materials such as PDFs can be attached to assignments for learning support. Students receive personalized assignments that track progress and completion, while individual questions include hints, explanations, and model answers. Answers are stored with correctness and grading information, enabling both automatic evaluation and tail questions. Overall, schema enhances personalized learning by supporting classroom management, customized tasks, AI-based scoring, and continuous feedback.

---

## 3. Testing Plan (Iteration 3+)
### 3.1 Unit Testing & Integration Testing
- **Frameworks**: Pytest (backend), JUnit (frontend).  
- **Coverage goal**: >80% coverage per component.  

### 3.2 Acceptance Testing
- Select 5 user stories from Requirements document (cannot be changed after Iteration 3).  

---

## 4. External Libraries
- **Frontend**: Jetpack Compose, Retrofit, Room, Hilt  
- **Backend**: Django
