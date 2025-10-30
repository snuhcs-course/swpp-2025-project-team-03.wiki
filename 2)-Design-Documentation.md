## 0. Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. System Design](#2-system-design)
  - [2.1 System Architecture](#21-system-architecture)
  - [2.2 Class Diagrams & Data Models](#22-class-diagrams--data-models)
- [3. Implementation Details](#3-implementation-details)
  - [3.1 Application Design](#31-application-design)
  - [3.2 Backend API (ver.2)](#32-backend-api-ver2)
    - [Auth API](#auth-api)
    - [Student API](#student-api)
    - [Quiz API](#quiz-api)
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
| 2.2     | 2025-10-30 | Update API specification | 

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

### 3.2 Backend API (ver.2)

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
  "success": True,
  "data": {
      "total_assignments": 3,
      "total_students": 3,
      "total_classes": 2,
	},
   "message": "대시보드 통계 조회 성공",
   "error": None,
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
