## 1. Document Revision History
| Version | Date       | Message              |
|---------|------------|----------------------|
| 0.1     | YYYY-MM-DD | Initial draft created |

---

## 2. Project Abstract
Our system is an AI-powered e-book reader that allows users to upload text files, track reading progress, and leverage LLM features such as automated story summarization and comprehension quizzes. The platform integrates a Jetpack Compose frontend, FastAPI backend with MySQL, and GPT-based AI server.

---

## 3. Customer
- **General audience**: Readers who want a smarter e-book experience.  
- **Specific focus**: Students and casual readers who benefit from summaries, quizzes, and personalized reading tools.

---

## 4. Competitive Landscape
| Feature                  | Baseline Reader | Competitor X | Our System |
|---------------------------|-----------------|--------------|------------|
| Upload own .txt files     | O               | X            | O          |
| Reading progress sync     | X               | O            | O          |
| AI-powered summaries      | X               | X            | O          |
| Quiz for comprehension    | X               | X            | O          |

---

## 5. Functional Requirements
### User Stories
1. As a reader, I can upload my own `.txt` file, so that I can read personal content.  
   - **Acceptance Criteria**: Given a valid `.txt` file, when I upload it, then it should appear in my book list.  

2. As a reader, I can continue reading where I left off, so that I don’t lose progress.  
   - **Acceptance Criteria**: Given previous progress, when I reopen the book, then the page should resume from the saved position.  

3. As a reader, I can request a summary, so that I can quickly recall previous chapters.  
   - **Acceptance Criteria**: Given a past chapter, when I press “Summary,” then an AI-generated summary is displayed.  

4. As a reader, I can take a quiz, so that I can test my comprehension.  

5. As a user, I can sign in and manage my account, so that my data is personalized.  

---

## 6. Non-Functional Requirements
- **Latency**: Summaries and quizzes should be generated in < 5 seconds.  
- **Scalability**: Support at least 10,000 concurrent users.  
- **Security**: Passwords encrypted, data stored securely.  

---

## 7. User Interface Requirements
📌 Insert wireframes (Book List, Book Viewer, Summary, Quiz, Settings, Onboarding).
