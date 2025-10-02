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
- **Database**: Include ER diagram (Accounts, Classes, Assignments, Questions).
![ERD_prototype](https://github.com/snuhcs-course/swpp-2025-project-team-03/blob/main/docs/images/ERD_prototype.png)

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
