## 1. Document Revision History
| Version | Date       | Message              |
|---------|------------|----------------------|
| 0.1     | YYYY-MM-DD | Initial draft created |

---

## 2. System Design
### 2.1 System Architecture
- **Frontend**: Jetpack Compose + Retrofit, Room, Hilt  
- **Backend**: FastAPI + MySQL  
- **AI Server**: OpenAI GPT API  
- **Pattern**: Client–Server with API integration  

📌 Insert high-level architecture diagram

---

### 2.2 Class Diagrams & Data Models
- **Frontend**: Show class diagram (BookListPage, BookViewerPage, SummaryPage, QuizPage, SettingsPage).  
- **Backend**: Show service/controller/entity structure.  
- **Database**: Include ER diagram (Users, Books, Progress, Quizzes).  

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
- **Backend**: FastAPI, SQLAlchemy  
- **AI**: OpenAI API client  
