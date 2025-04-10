# Database Architecture for E-Learning Platform
## Technology Stack
- Database Engine | PostgreSQL 15+       
- ORM             | Prisma               
- Schema Language | Prisma Schema        
- Migrations      | Prisma Migrate       
- Client          | Prisma Client        


## Setup Requirements
### Environment Variables
```env
DATABASE_URL="postgresql://user:password@localhost:5432/elearning"
NEXTAUTH_SECRET="your-strong-secret-key-here"
NEXTAUTH_URL="http://localhost:3000"
```
# Prisma schema
## Core entities
### User
Represents a system user with different roles
```
model User {
  id            Int      @id @default(autoincrement())
  firstName     String
  lastName      String
  email         String   @unique
  passwordHash  String
  role          String   // "student", "teacher", "admin"
  photoUrl      String?
  enrollments   Enrollment[]
  teacherCourses Course[]
  quizResults   QuizResult[]
  testResults   TestResult[]
}
```
### Course
Represents an educational course.
```
model Course {
  id          Int      @id @default(autoincrement())
  title       String
  description String?
  capacity    Int?
  isPremium   Boolean  @default(false)
  hasAds      Boolean  @default(true)
  photoUrl    String?
  teacherId   Int
  teacher     User     @relation(fields: [teacherId], references: [id])
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  enrollments Enrollment[]
  lectures    Lecture[]
  materials   Material[]
  assignments Assignment[]
  chatMessages ChatMessage[]
  finalTests   FinalTest[]
  testResults  TestResult[]
  voiceChannels VoiceChannel[]
}
```
### Enrollment
Links students with the courses they are enrolled in.
```
model Enrollment {
  userId    Int
  courseId  Int
  user      User     @relation(fields: [userId], references: [id])
  course    Course   @relation(fields: [courseId], references: [id])
  enrolledAt DateTime @default(now())

  @@id([userId, courseId])
}
```
### Lecture
Represents a course lecture, which can be text, video, or quiz.
```
model Lecture {
  id        Int      @id @default(autoincrement())
  title     String
  courseId  Int
  course    Course   @relation(fields: [courseId], references: [id])
  type      String   // "text", "video", "quiz"
  content   String?  // for text lectures
  videoUrl  String?  // for video lectures
  questions String?  // for quizzes (JSON)
  order     Int      // order in the course
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  quizResults QuizResult[]
}
```
### QuizResult
Stores student quiz results.
```
model QuizResult {
  id        Int      @id @default(autoincrement())
  studentId Int
  student   User     @relation(fields: [studentId], references: [id])
  lectureId Int
  lecture   Lecture  @relation(fields: [lectureId], references: [id])
  score     Int
  maxScore  Int      @default(100)
  answers   String?  // JSON
  dateTaken DateTime @default(now())
}
```
### Material
Educational materials assigned to a course.
```model Material {
  id        Int      @id @default(autoincrement())
  title     String
  type      String   // "pdf", "video", "image", etc.
  url       String
  courseId  Int
  course    Course   @relation(fields: [courseId], references: [id])
  createdAt DateTime @default(now())
}
```

### Assignment
Tasks and assignments for students.
```model Assignment {
  id          Int      @id @default(autoincrement())
  title       String
  description String
  dueDate     DateTime?
  courseId    Int
  course      Course   @relation(fields: [courseId], references: [id])
  createdAt   DateTime @default(now())
}
```
### TestResult
Final course test results.
```model TestResult {
  id        Int      @id @default(autoincrement())
  studentId Int
  student   User     @relation(fields: [studentId], references: [id])
  courseId  Int
  course    Course   @relation(fields: [courseId], references: [id])
  score     Int
  answers   String?  // JSON
  dateTaken DateTime @default(now())
}
```

### FinalTest
Configuration for course final tests.
```model FinalTest {
  id        Int      @id @default(autoincrement())
  courseId  Int
  course    Course   @relation(fields: [courseId], references: [id])
  title     String
  content   String   // Questions and test information
}
```


## Relationships between Entities
- User - Course: One-to-many. A teacher (User) can create and manage multiple courses (Course).
- User - Enrollment - Course: Many-to-many. A student (User) can enroll in multiple courses (Course), and a course can have multiple students.
- Course - Lecture: One-to-many. A course contains multiple lectures.
- User - QuizResult - Lecture: Linking a student, quiz results, and the corresponding lectures.
- Course - Material: One-to-many. A course contains multiple study materials.


## Database Access
Database access is abstracted using an instance of the Prisma client, which is initialized in the [prisma.ts] file and used in API routes and server actions.
```
// lib/prisma.ts
import { PrismaClient } from '@prisma/client'

declare global {
    var prisma: PrismaClient | undefined
}
export const prisma = globalThis.prisma || new PrismaClient()
if (process.env.NODE_ENV !== 'production') globalThis.prisma = prisma
```

## Performance Considerations
Eager Loading: API routes use Prisma's to perform efficient eager loading of related data:
```const courses = await prisma.course.findMany({
  include: {
    teacher: {
      select: { id: true, firstName: true, lastName: true }
    }
  }
});```
- Selective Field Loading: Using Prisma's option to retrieve only necessary fields.
