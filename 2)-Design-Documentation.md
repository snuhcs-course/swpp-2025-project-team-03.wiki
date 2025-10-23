## 0. Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)
  - [2.1 System Architecture](#21-system-architecture)
  - [2.2 Class Diagrams & Data Models](#22-class-diagrams--data-models)
- [3. Implementation Details](#3-implementation-details)
  - [3.1 Application Design](#31-application-design)
  - [3.2 Backend API (ver.1)](#32-backend-api-ver1)
    - [Auth API](#auth-api)
    - [Student API](#student-api)
    - [Class API](#class-api)
    - [Message API](#message-api)
    - [Dashboard API](#dashboard-api)
    - [Quiz API](#quiz-api)
    - [Analysis API](#analysis-api)
    - [Attendance API](#attendance-api)
    - [Progress Report API](#progress-report-api)
    - [Error Codes](#error-codes)
    - [Data Type Definitions](#data-type-definitions)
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
![ERD_prototype](https://github.com/snuhcs-course/swpp-2025-project-team-03/blob/main/docs/images/ERD_iter2.png)
The following diagram illustrates an Entity Relationship Diagram (ERD) outlining the Django models for our tutoring and AI quiz service. Each entity corresponds to a key feature in the platform, and the relationships define how classes, assignments, and personalized learning are connected. Accounts are distinguished by role (student or teacher), and students register for classes through enrollments. Each class contains a foreign key to the subject, and the subject holds a foreign key to the topic. And assignments are created under these classes with structured deadlines and question sets. Materials such as PDFs can be attached to assignments for learning support. Students receive personalized assignments that track progress and completion, while individual questions include hints, explanations, and model answers. Answers are stored with correctness and grading information, enabling both automatic evaluation and tail questions. Overall, schema enhances personalized learning by supporting classroom management, customized tasks, AI-based scoring, and continuous feedback.

---

## 3. Implementation Details
### 3.1 Application Design

### 3.2 Backend API (ver.1)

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

---

### Auth API

**1. Login**
**POST** `/auth/login`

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
    "name": "홍길동",
    "email": "hong@example.com",
    "role": "TEACHER",
    "avatar": "string",
    "className": "1학년 A반",
    "classId": 1,
    "lastLoginAt": "2024-01-15T10:30:00Z"
  },
  "token": "jwt_token_string",
  "message": "로그인 성공",
  "error": null
}
```

**2. Signup**
**POST** `/auth/signup`

**Request Body:**
```json
{
  "name": "string",
  "email": "string",
  "password": "string",
  "role": "TEACHER" | "STUDENT",
  "className": "string"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "홍길동",
    "email": "hong@example.com",
    "role": "TEACHER",
    "avatar": null,
    "className": "1학년 A반",
    "classId": 1,
    "lastLoginAt": null
  },
  "token": "jwt_token_string",
  "message": "회원가입 성공",
  "error": null
}
```

**3. Logout**
**POST** `/auth/logout`

**Response:**
```json
{
  "success": true,
  "data": null,
  "message": "로그아웃 성공",
  "error": null
}
```

---

### Assignment API

**1. Get All Assignments**
**GET** `/assignments`

**Query Parameters:**
- `teacherId` (optional): Teacher ID
- `classId` (optional): Class ID
- `status` (optional): Assignment status (IN_PROGRESS, COMPLETED, DRAFT)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "title": "영어 발음 연습",
      "subject": "영어",
      "className": "1학년 A반",
      "classId": 1,
      "dueDate": "2024-01-20T23:59:00Z",
      "submittedCount": 15,
      "totalCount": 20,
      "status": "IN_PROGRESS",
      "type": "Continuous",
      "description": "영어 단어 발음 연습 과제",
      "createdAt": "2024-01-15T09:00:00Z",
      "updatedAt": "2024-01-15T09:00:00Z"
    }
  ],
  "message": null,
  "error": null
}
```

**2. Get Specific Assignment**
**GET** `/assignments/{id}`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "title": "영어 발음 연습",
    "subject": "영어",
    "className": "1학년 A반",
    "classId": 1,
    "dueDate": "2024-01-20T23:59:00Z",
    "submittedCount": 15,
    "totalCount": 20,
    "status": "IN_PROGRESS",
    "type": "Continuous",
    "description": "영어 단어 발음 연습 과제",
    "createdAt": "2024-01-15T09:00:00Z",
    "updatedAt": "2024-01-15T09:00:00Z"
  },
  "message": null,
  "error": null
}
```

**3. Create Assignment**
**POST** `/assignments`

**Request Body:**
```json
{
  "title": "string",
  "subject": "string",
  "classId": 1,
  "dueDate": "2024-01-20T23:59:00Z",
  "type": "Quiz" | "Continuous" | "Discussion",
  "description": "string",
  "questions": [
    {
      "id": 1,
      "question": "string",
      "type": "MULTIPLE_CHOICE" | "SHORT_ANSWER" | "VOICE_RESPONSE",
      "options": ["string"],
      "correctAnswer": "string",
      "points": 1,
      "explanation": "string"
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "title": "영어 발음 연습",
    "subject": "영어",
    "className": "1학년 A반",
    "classId": 1,
    "dueDate": "2024-01-20T23:59:00Z",
    "submittedCount": 0,
    "totalCount": 20,
    "status": "DRAFT",
    "type": "Continuous",
    "description": "영어 단어 발음 연습 과제",
    "createdAt": "2024-01-15T09:00:00Z",
    "updatedAt": "2024-01-15T09:00:00Z"
  },
  "message": "과제가 생성되었습니다",
  "error": null
}
```

**4. Update Assignment**
**PUT** `/assignments/{id}`

**Request Body:**
```json
{
  "title": "string",
  "subject": "string",
  "classId": 1,
  "dueDate": "2024-01-20T23:59:00Z",
  "type": "Quiz" | "Continuous" | "Discussion",
  "description": "string",
  "questions": [
    {
      "id": 1,
      "question": "string",
      "type": "MULTIPLE_CHOICE" | "SHORT_ANSWER" | "VOICE_RESPONSE",
      "options": ["string"],
      "correctAnswer": "string",
      "points": 1,
      "explanation": "string"
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "title": "수정된 과제 제목",
    "subject": "영어",
    "className": "1학년 A반",
    "classId": 1,
    "dueDate": "2024-01-20T23:59:00Z",
    "submittedCount": 15,
    "totalCount": 20,
    "status": "IN_PROGRESS",
    "type": "Continuous",
    "description": "수정된 과제 설명",
    "createdAt": "2024-01-15T09:00:00Z",
    "updatedAt": "2024-01-15T10:30:00Z"
  },
  "message": "과제가 수정되었습니다",
  "error": null
}
```

**5. Delete Assignment**
**DELETE** `/assignments/{id}`

**Response:**
```json
{
  "success": true,
  "data": null,
  "message": "과제가 삭제되었습니다",
  "error": null
}
```

**6. Save Assignment Draft**
**POST** `/assignments/{id}/draft`

**Request Body:**
```json
"초안 내용 텍스트"
```

**Response:**
```json
{
  "success": true,
  "data": null,
  "message": "초안이 저장되었습니다",
  "error": null
}
```

**7. Get Assignment Results**
**GET** `/assignments/{id}/results`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "studentId": "2024001",
      "name": "김학생",
      "completionTime": "00:05:30",
      "score": 85,
      "confidenceScore": 78,
      "status": "COMPLETED",
      "submittedAt": "2024-01-15T14:30:00Z",
      "answers": ["A", "B", "C"],
      "detailedAnswers": [
        {
          "questionNumber": 1,
          "question": "다음 중 올바른 발음은?",
          "studentAnswer": "A",
          "correctAnswer": "A",
          "isCorrect": true,
          "confidenceScore": 85,
          "pronunciationScore": 78,
          "responseTime": "00:00:15"
        }
      ]
    }
  ],
  "message": null,
  "error": null
}
```

**8. Submit Assignment**
**POST** `/assignments/{id}/submit`

**Request Body:**
```json
{
  "studentId": 1,
  "answers": [
    {
      "questionId": 1,
      "answer": "string",
      "audioFile": "base64_encoded_audio",
      "confidence": 0.85
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "submissionId": 1,
    "score": 85,
    "totalQuestions": 10,
    "correctAnswers": 8,
    "feedback": [
      {
        "questionId": 1,
        "isCorrect": true,
        "studentAnswer": "A",
        "correctAnswer": "A",
        "explanation": "정답입니다!",
        "confidence": 0.85,
        "pronunciationScore": 0.78
      }
    ]
  },
  "message": "과제가 제출되었습니다",
  "error": null
}
```

**9. Get Assignment Questions**
**GET** `/assignments/{id}/questions`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "question": "다음 중 올바른 발음은?",
      "type": "MULTIPLE_CHOICE",
      "options": ["apple", "aple", "appel", "apel"],
      "correctAnswer": "apple",
      "points": 1,
      "explanation": "사과는 'apple'로 발음합니다."
    }
  ],
  "message": null,
  "error": null
}
```

---

### Student API

**1. Get All Students**
**GET** `/students`

**Query Parameters:**
- `teacherId` (optional): Teacher ID
- `classId` (optional): Class ID

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "김학생",
      "email": "kim@example.com",
      "className": "1학년 A반",
      "classId": 1,
      "completedAssignments": 15,
      "totalAssignments": 20,
      "averageScore": 85,
      "lastActive": "2024-01-15T14:30:00Z"
    }
  ],
  "message": null,
  "error": null
}
```

**2. Get Specific Student**
**GET** `/students/{id}`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "김학생",
    "email": "kim@example.com",
    "className": "1학년 A반",
    "classId": 1,
    "completedAssignments": 15,
    "totalAssignments": 20,
    "averageScore": 85,
    "lastActive": "2024-01-15T14:30:00Z"
  },
  "message": null,
  "error": null
}
```

**3. Get Student's Assignments**
**GET** `/students/{id}/assignments`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "title": "영어 발음 연습",
      "subject": "영어",
      "className": "1학년 A반",
      "classId": 1,
      "dueDate": "2024-01-20T23:59:00Z",
      "submittedCount": 15,
      "totalCount": 20,
      "status": "COMPLETED",
      "type": "Continuous",
      "description": "영어 단어 발음 연습 과제",
      "createdAt": "2024-01-15T09:00:00Z",
      "updatedAt": "2024-01-15T09:00:00Z"
    }
  ],
  "message": null,
  "error": null
}
```

**4. Get Student's Progress**
**GET** `/students/{id}/progress`

**Response:**
```json
{
  "success": true,
  "data": {
    "studentId": 1,
    "totalAssignments": 20,
    "completedAssignments": 15,
    "averageScore": 85,
    "strengths": ["발음", "어휘"],
    "weaknesses": ["문법", "듣기"],
    "recentActivities": [
      {
        "assignmentTitle": "영어 발음 연습",
        "score": 90,
        "completedAt": "2024-01-15T14:30:00Z"
      }
    ]
  },
  "message": null,
  "error": null
}
```

**5. Update Student Information**
**PUT** `/students/{studentId}`

**Request Body:**
```json
{
  "name": "string",
  "email": "string",
  "phoneNumber": "string",
  "parentName": "string",
  "parentPhone": "string",
  "address": "string",
  "birthDate": "string",
  "notes": "string",
  "isActive": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "studentId": 1,
    "updatedFields": ["name", "email"],
    "message": "학생 정보가 수정되었습니다"
  },
  "message": "학생 정보가 수정되었습니다",
  "error": null
}
```

**6. Delete Student**
**DELETE** `/students/{studentId}`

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
    "studentId": 1,
    "deletedAt": "2024-01-15T14:30:00Z",
    "message": "학생이 삭제되었습니다"
  },
  "message": "학생이 삭제되었습니다",
  "error": null
}
```

**7. Change Student Status**
**PUT** `/students/{studentId}/status`

**Request Body:**
```json
{
  "isActive": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "studentId": 1,
    "isActive": true,
    "message": "학생 상태가 변경되었습니다"
  },
  "message": "학생 상태가 변경되었습니다",
  "error": null
}
```

**8. Reset Student Password**
**PUT** `/students/{studentId}/password`

**Request Body:**
```json
{
  "newPassword": "string"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "studentId": 1,
    "temporaryPassword": "temp123456",
    "message": "비밀번호가 재설정되었습니다"
  },
  "message": "비밀번호가 재설정되었습니다",
  "error": null
}
```

**9. Change Student's Class**
**PUT** `/students/{studentId}/class`

**Request Body:**
```json
{
  "newClassId": 2
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "studentId": 1,
    "oldClassId": 1,
    "newClassId": 2,
    "message": "학생의 반이 변경되었습니다"
  },
  "message": "학생의 반이 변경되었습니다",
  "error": null
}
```

---

### Class API

**1. Get Class List**
**GET** `/classes`

**Query Parameters:**
- `teacherId`: Teacher ID

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "1학년 A반",
      "subject": "영어",
      "description": "기초 영어 수업",
      "studentCount": 20,
      "teacherId": 1,
      "createdAt": "2024-01-01T09:00:00Z"
    }
  ],
  "message": null,
  "error": null
}
```

**2. Get Specific Class**
**GET** `/classes/{id}`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "1학년 A반",
    "subject": "영어",
    "description": "기초 영어 수업",
    "studentCount": 20,
    "teacherId": 1,
    "createdAt": "2024-01-01T09:00:00Z"
  },
  "message": null,
  "error": null
}
```

**3. Get Class Student List**
**GET** `/classes/{id}/students`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "김학생",
      "email": "kim@example.com",
      "className": "1학년 A반",
      "classId": 1,
      "completedAssignments": 15,
      "totalAssignments": 20,
      "averageScore": 85,
      "lastActive": "2024-01-15T14:30:00Z"
    }
  ],
  "message": null,
  "error": null
}
```

---

### Message API

**1. Send Message**
**POST** `/messages/send`

**Request Body:**
```json
{
  "teacherId": 1,
  "studentIds": [1, 2, 3],
  "message": "string",
  "messageType": "TEXT" | "ASSIGNMENT" | "ANNOUNCEMENT"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "messageId": 1,
    "sentCount": 3,
    "failedCount": 0,
    "sentAt": "2024-01-15T14:30:00Z"
  },
  "message": "메시지가 전송되었습니다",
  "error": null
}
```

**2. Get Class Messages**
**GET** `/messages/{classId}`

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "senderId": 1,
      "senderName": "홍선생님",
      "message": "내일 시험 준비하세요",
      "messageType": "ANNOUNCEMENT",
      "sentAt": "2024-01-15T14:30:00Z",
      "readBy": [1, 2, 3]
    }
  ],
  "message": null,
  "error": null
}
```

**3. Get User Messages**
**GET** `/messages`

**Query Parameters:**
- `userId`: User ID
- `messageType` (optional): Message type
- `limit` (optional): Number of items to retrieve (default: 50)
- `offset` (optional): Offset (default: 0)

**Response:**
```json
{
  "success": true,
  "data": {
    "messages": [
      {
        "id": 1,
        "senderId": 1,
        "senderName": "홍선생님",
        "message": "내일 시험 준비하세요",
        "messageType": "ANNOUNCEMENT",
        "sentAt": "2024-01-15T14:30:00Z",
        "isRead": true
      }
    ],
    "totalCount": 10,
    "hasMore": false
  },
  "message": null,
  "error": null
}
```

---

### Dashboard API

**1. Dashboard Stats**
**GET** `/dashboard/stats`

**Query Parameters:**
- `teacherId`: Teacher ID

**Response:**
```json
{
  "success": true,
  "data": {
    "totalAssignments": 25,
    "totalStudents": 60,
    "completedAssignments": 18,
    "inProgressAssignments": 7
  },
  "message": null,
  "error": null
}
```

**2. Get Recent Activities**
**GET** `/dashboard/recent-activities`

**Query Parameters:**
- `teacherId`: Teacher ID
- `limit` (optional): Number of items to retrieve (default: 5)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "1",
      "studentName": "김학생",
      "action": "과제 완료",
      "time": "5분 전",
      "iconType": "assignment",
      "assignmentTitle": "영어 발음 연습"
    }
  ],
  "message": null,
  "error": null
}
```

---

### AI API

**1. AI Conversation**
**POST** `/ai/conversation`

**Request Body:**
```json
{
  "message": "string",
  "context": "string",
  "studentId": 1
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "response": "string",
    "suggestions": ["string"],
    "confidence": 0.85
  },
  "message": null,
  "error": null
}
```

**2. Voice Recognition**
**POST** `/ai/voice-recognition`

**Request Body:**
```json
{
  "audioData": "base64_encoded_audio",
  "language": "ko-KR",
  "context": "string"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "transcript": "string",
    "confidence": 0.85,
    "pronunciationScore": 0.78,
    "suggestions": ["string"]
  },
  "message": null,
  "error": null
}
```

---

### Quiz API

**1. Submit Quiz**
**POST** `/quiz/submit`

**Request Body:**
```json
{
  "quizId": 1,
  "studentId": 1,
  "answers": [
    {
      "questionId": 1,
      "answer": "string",
      "audioFile": "base64_encoded_audio",
      "confidence": 0.85
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "submissionId": 1,
    "score": 85,
    "totalQuestions": 10,
    "correctAnswers": 8,
    "feedback": [
      {
        "questionId": 1,
        "isCorrect": true,
        "studentAnswer": "A",
        "correctAnswer": "A",
        "explanation": "정답입니다!",
        "confidence": 0.85,
        "pronunciationScore": 0.78
      }
    ]
  },
  "message": "퀴즈가 제출되었습니다",
  "error": null
}
```

---

### Analysis API

**1. Student Analysis**
**POST** `/analysis/student`

**Request Body:**
```json
{
  "studentId": 1,
  "period": "week" | "month" | "semester",
  "subject": "string"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "studentId": 1,
    "period": "week",
    "totalAssignments": 5,
    "completedAssignments": 4,
    "averageScore": 85,
    "accuracyRate": 78.5,
    "pronunciationScore": 82.3,
    "improvementAreas": ["문법", "듣기"],
    "strengths": ["발음", "어휘"],
    "recommendations": ["문법 연습 과제 추천"]
  },
  "message": null,
  "error": null
}
```

**2. Class Analysis**
**POST** `/analysis/class`

**Request Body:**
```json
{
  "classId": 1,
  "period": "week" | "month" | "semester",
  "subject": "string"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "classId": 1,
    "period": "week",
    "totalStudents": 20,
    "averageScore": 82.5,
    "completionRate": 85.0,
    "topPerformers": [
      {
        "studentId": 1,
        "name": "김학생",
        "score": 95
      }
    ],
    "needsAttention": [
      {
        "studentId": 2,
        "name": "이학생",
        "score": 65
      }
    ]
  },
  "message": null,
  "error": null
}
```

**3. Subject Analysis**
**POST** `/analysis/subject`

**Request Body:**
```json
{
  "subject": "영어",
  "period": "week" | "month" | "semester",
  "classId": 1
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "subject": "영어",
    "period": "week",
    "totalAssignments": 10,
    "averageScore": 82.5,
    "difficultyLevel": "medium",
    "commonMistakes": [
      {
        "question": "발음 문제",
        "frequency": 15,
        "percentage": 75.0
      }
    ],
    "improvementSuggestions": ["발음 연습 강화"]
  },
  "message": null,
  "error": null
}
```

---

### Attendance API

**1. Record Attendance**
**POST** `/attendance/record`

**Request Body:**
```json
{
  "classId": 1,
  "date": "2024-01-15",
  "attendanceRecords": [
    {
      "studentId": 1,
      "status": "PRESENT" | "ABSENT" | "LATE" | "EXCUSED",
      "notes": "string"
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "classId": 1,
    "date": "2024-01-15",
    "totalStudents": 20,
    "presentCount": 18,
    "absentCount": 2,
    "recordedAt": "2024-01-15T09:00:00Z"
  },
  "message": "출석이 기록되었습니다",
  "error": null
}
```

**2. Query Attendance**
**POST** `/attendance/query`

**Request Body:**
```json
{
  "classId": 1,
  "startDate": "2024-01-01",
  "endDate": "2024-01-31",
  "studentId": 1
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "classId": 1,
    "period": {
      "startDate": "2024-01-01",
      "endDate": "2024-01-31"
    },
    "attendanceRecords": [
      {
        "date": "2024-01-15",
        "status": "PRESENT",
        "notes": "정상 출석"
      }
    ],
    "summary": {
      "totalDays": 20,
      "presentDays": 18,
      "absentDays": 2,
      "attendanceRate": 90.0
    }
  },
  "message": null,
  "error": null
}
```

**3. Student Attendance Summary**
**GET** `/attendance/summary/{studentId}`

**Response:**
```json
{
  "success": true,
  "data": {
    "studentId": 1,
    "totalDays": 20,
    "presentDays": 18,
    "absentDays": 2,
    "lateDays": 0,
    "attendanceRate": 90.0,
    "recentAttendance": [
      {
        "date": "2024-01-15",
        "status": "PRESENT"
      }
    ]
  },
  "message": null,
  "error": null
}
```

**4. Get Class Attendance**
**GET** `/attendance/class/{classId}`

**Query Parameters:**
- `date`: Date to query (YYYY-MM-DD)

**Response:**
```json
{
  "success": true,
  "data": {
    "classId": 1,
    "date": "2024-01-15",
    "totalStudents": 20,
    "presentCount": 18,
    "absentCount": 2,
    "lateCount": 0,
    "attendanceList": [
      {
        "studentId": 1,
        "studentName": "김학생",
        "status": "PRESENT",
        "notes": "정상 출석"
      }
    ]
  },
  "message": null,
  "error": null
}
```

---

### Progress Report API

**1. Get Progress Report**
**GET** `/reports/progress`

**Query Parameters:**
- `teacherId`: Teacher ID
- `classId` (optional): Class ID
- `period` (optional): Time period (default: "week")

**Response:**
```json
{
  "success": true,
  "data": {
    "teacherId": 1,
    "classId": 1,
    "period": "week",
    "totalStudents": 20,
    "averageScore": 82.5,
    "completionRate": 85.0,
    "subjectBreakdown": [
      {
        "subject": "영어",
        "averageScore": 85.0,
        "completionRate": 90.0
      }
    ],
    "studentProgress": [
      {
        "studentId": 1,
        "studentName": "김학생",
        "score": 95,
        "completionRate": 100.0,
        "improvement": 5.0
      }
    ]
  },
  "message": null,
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

### Data Type Definitions

**UserRole**
```json
"TEACHER" | "STUDENT"
```

**AssignmentStatus**
```json
"IN_PROGRESS" | "COMPLETED" | "DRAFT"
```

**AssignmentType**
```json
"Quiz" | "Continuous" | "Discussion"
```

**QuestionType**
```json
"MULTIPLE_CHOICE" | "SHORT_ANSWER" | "VOICE_RESPONSE"
```

**MessageType**
```json
"TEXT" | "ASSIGNMENT" | "ANNOUNCEMENT"
```

**AttendanceStatus**
```json
"PRESENT" | "ABSENT" | "LATE" | "EXCUSED"
```

---

## 4. Testing Plan (Iteration 3+)
### 4.1 Unit Testing & Integration Testing
- **Frameworks**: Pytest (backend), JUnit (frontend).  
- **Coverage goal**: >80% coverage per component.  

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
    - Ensure tests pass before committing or opening PRs.
- **PM**:
    - Reviews PRs and enforces testing compliance.
    - Execute weekly integration tests.

### 4.2 Acceptance Testing
- Select 5 user stories from Requirements document (cannot be changed after Iteration 3).  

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
- **AI**: OpenAI
