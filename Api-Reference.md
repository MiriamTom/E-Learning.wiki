# API Reference

This page provides a reference for the API endpoints available in the E-Learning Platform application. All endpoints are relative to the base URL and are located under `/api/`.

## Authentication

### `POST /api/register`

*   **Description:** Registers a new user with the role 'student'.
*   **Request Body:**
    ```json
    {
      "firstName": "string",
      "lastName": "string",
      "email": "string (unique)",
      "password": "string"
    }
    ```
*   **Success Response (201 Created):**
    ```json
    {
      "message": "User registered successfully",
      "user": {
        "id": "number",
        "firstName": "string",
        "lastName": "string",
        "email": "string",
        "role": "student"
        // ... other user fields without passwordHash
      }
    }
    ```
*   **Error Responses:**
    *   `400 Bad Request`: If required fields are missing or the email already exists. `{ "message": "User with this email already exists" }`
    *   `500 Internal Server Error`: If there's a server error during registration. `{ "message": "Error creating user" }`

### `POST /api/login` (Deprecated - Handled by NextAuth)

*   **Description:** *This route appears to exist ([`src/app/api/login/route.ts`] but authentication is primarily handled by NextAuth via `POST /api/auth/callback/credentials`.* It attempts to log in a user.
*   **Request Body:**
    ```json
    {
      "email": "string",
      "password": "string"
    }
    ```
*   **Success Response (200 OK):**
    ```json
    {
      "message": "Login successful",
      "user": { /* User object without passwordHash */ }
    }
    ```
*   **Error Responses:**
    *   `401 Unauthorized`: If email/password are invalid. `{ "message": "Invalid email or password" }`
    *   `500 Internal Server Error`: Server error during login. `{ "message": "An error occurred during login" }`

### `GET /api/auth/[...nextauth]` & `POST /api/auth/[...nextauth]`

*   **Description:** Handled by the `next-auth` library for various authentication flows (session management, credential validation, etc.). See [NextAuth.js documentation](https://next-auth.js.org/) for details. The authorize logic is in [`src/app/api/auth/[...nextauth]/route.ts`]

## Courses

### `GET /api/courses`

*   **Description:** Retrieves a list of all courses, including teacher details.
*   **Success Response (200 OK):**
    ```json
    [
      {
        "id": "number",
        "title": "string",
        "description": "string | null",
        "capacity": "number | null",
        "isPremium": "boolean",
        "photoUrl": "string | null",
        "hasAds": "boolean",
        "teacherId": "number",
        "createdAt": "string (Date)",
        "teacher": {
          "id": "number",
          "firstName": "string",
          "lastName": "string",
          "email": "string",
          "photoUrl": "string | null"
        },
        "materials": "any[]",
        "assignments": "any[]"
        // ... other course fields
      }
      // ... more courses
    ]
    ```
*   **Error Response (500 Internal Server Error):** `{ "error": "Nepovedlo se získat kurzy" }`

### `POST /api/courses`

*   **Description:** Creates a new course. Requires authentication (typically teacher/admin).
*   **Request Body:**
    ```json
    {
      "title": "string",
      "teacherId": "number",
      "description": "string | null",
      "capacity": "number | null",
      "isPremium": "boolean (optional, default: false)",
      "hasAds": "boolean (optional, default: true)",
      "photoUrl": "string | null"
    }
    ```
*   **Success Response (201 Created):** The created course object (similar to `GET /api/courses` item).
*   **Error Responses:**
    *   `400 Bad Request`: If `title` or `teacherId` are missing. `{ "error": "Title and teacherId are required" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to create course" }`

### `GET /api/courses/{id}`

*   **Description:** Retrieves details for a specific course by its ID.
*   **Path Parameter:** `{id}` - The ID of the course.
*   **Success Response (200 OK):** A single course object (similar to `GET /api/courses` item).
*   **Error Responses:**
    *   `400 Bad Request`: If `{id}` is not a valid number. `{ "error": "Invalid course ID" }`
    *   `404 Not Found`: If the course with the given ID doesn't exist. `{ "error": "Course not found" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to fetch course" }`

### `PUT /api/courses/{id}`

*   **Description:** Updates details for a specific course. Requires authentication (typically the course teacher or admin).
*   **Path Parameter:** `{id}` - The ID of the course to update.
*   **Request Body:**
    ```json
    {
      "title": "string (optional)",
      "description": "string | null (optional)",
      "capacity": "number | null (optional)",
      "isPremium": "boolean (optional)",
      "hasAds": "boolean (optional)"
    }
    ```
*   **Success Response (200 OK):** The updated course object.
*   **Error Responses:**
    *   `400 Bad Request`: If `{id}` is not a valid number. `{ "error": "Invalid course ID" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to update course" }` (Could also be 404 if the course doesn't exist, depending on Prisma behavior).

### `DELETE /api/courses/{id}`

*   **Description:** Deletes a specific course and all related data (enrollments, lectures, materials, etc.). Requires authentication (typically the course teacher or admin).
*   **Path Parameter:** `{id}` - The ID of the course to delete.
*   **Success Response (200 OK):** `{ "message": "Course deleted successfully" }`
*   **Error Responses:**
    *   `400 Bad Request`: If `{id}` is not a valid number. `{ "error": "Invalid course ID" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to delete course" }` (Could also be 404 if the course doesn't exist).

## Lectures

### `GET /api/lectures?courseId={courseId}`

*   **Description:** Retrieves all lectures for a specific course, ordered by the `order` field.
*   **Query Parameter:** `courseId` (required) - The ID of the course.
*   **Success Response (200 OK):**
    ```json
    [
      {
        "id": "number",
        "title": "string",
        "type": "string ('text', 'video', 'quiz')",
        "content": "string | null",
        "videoUrl": "string | null",
        "questions": "string | null (JSON)",
        "order": "number",
        "courseId": "number"
        // ... other lecture fields
      }
      // ... more lectures
    ]
    ```
*   **Error Responses:**
    *   `400 Bad Request`: If `courseId` is missing. `{ "error": "Course ID is required" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to fetch lectures" }`

### `POST /api/lectures`

*   **Description:** Creates a new lecture for a course. Requires authentication.
*   **Request Body:**
    ```json
    {
      "title": "string",
      "type": "string ('text', 'video', 'quiz')",
      "courseId": "number",
      "content": "string | null (optional)",
      "videoUrl": "string | null (optional)",
      "questions": "string | null (JSON, optional)",
      "order": "number (optional, default: 1)"
    }
    ```
*   **Success Response (201 Created):** The created lecture object.
*   **Error Responses:**
    *   `400 Bad Request`: If required fields (`title`, `type`, `courseId`) are missing. `{ "error": "Missing required fields" }`
    *   `404 Not Found`: If the specified `courseId` does not exist. `{ "error": "Course not found" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to create lecture" }`

### `GET /api/lectures/{id}`

*   **Description:** Retrieves details for a specific lecture by its ID.
*   **Path Parameter:** `{id}` - The ID of the lecture.
*   **Success Response (200 OK):** A single lecture object.
*   **Error Responses:**
    *   `400 Bad Request`: If `{id}` is not a valid number. `{ "error": "Invalid lecture ID" }`
    *   `404 Not Found`: If the lecture doesn't exist. `{ "error": "Lecture not found" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to fetch lecture" }`

### `PUT /api/lectures/{id}`

*   **Description:** Updates details for a specific lecture. Requires authentication.
*   **Path Parameter:** `{id}` - The ID of the lecture to update.
*   **Request Body:** (Fields are optional, only provided fields will be updated)
    ```json
    {
      "title": "string",
      "type": "string ('text', 'video', 'quiz')",
      "content": "string | null",
      "videoUrl": "string | null",
      "questions": "string | null (JSON)",
      "order": "number"
    }
    ```
*   **Success Response (200 OK):** The updated lecture object.
*   **Error Responses:**
    *   `400 Bad Request`: If `{id}` is not a valid number. `{ "error": "Invalid lecture ID" }`
    *   `404 Not Found`: If the lecture doesn't exist. `{ "error": "Lecture not found" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to update lecture" }`

### `DELETE /api/lectures/{id}`

*   **Description:** Deletes a specific lecture. Requires authentication.
*   **Path Parameter:** `{id}` - The ID of the lecture to delete.
*   **Success Response (200 OK):** `{ "message": "Lecture deleted successfully" }`
*   **Error Responses:**
    *   `400 Bad Request`: If `{id}` is not a valid number. `{ "error": "Invalid lecture ID" }`
    *   `404 Not Found`: If the lecture doesn't exist. `{ "error": "Lecture not found" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to delete lecture" }`

## Users & Enrollments

### `GET /api/users/{email}`

*   **Description:** Retrieves user details, including their course enrollments, by email.
*   **Path Parameter:** `{email}` - The URL-encoded email address of the user.
*   **Success Response (200 OK):**
    ```json
    {
      "id": "number",
      "firstName": "string",
      "lastName": "string",
      "email": "string",
      "role": "string",
      // ... other user fields
      "enrollments": [
        {
          "userId": "number",
          "courseId": "number",
          "course": { /* Course object */ }
        }
        // ... more enrollments
      ]
    }
    ```
*   **Error Responses:**
    *   `400 Bad Request`: If `{email}` is missing. `{ "message": "Email je povinný parametr." }`
    *   `404 Not Found`: If the user doesn't exist. `{ "message": "Uživatel nenalezen." }`
    *   `500 Internal Server Error`: `{ "message": "Chyba serveru." }`

### `PUT /api/users/{email}` (Enroll/Update Enrollments)

*   **Description:** Enrolls a user in one or more courses (or updates enrollment status). Uses `upsert`.
*   **Path Parameter:** `{email}` - The URL-encoded email address of the user.
*   **Request Body:**
    ```json
    {
      "enrollments": [
        { "courseId": "number" }
        // ... more enrollments to add/update
      ]
    }
    ```
*   **Success Response (200 OK):** The updated user object with enrollments.
*   **Error Responses:**
    *   `400 Bad Request`: If `{email}` is missing or `enrollments` is not an array.
    *   `404 Not Found`: If the user doesn't exist. `{ "message": "Uživatel nenalezen." }`
    *   `500 Internal Server Error`: `{ "message": "Chyba serveru." }`

### `DELETE /api/users/{email}` (Unenroll)

*   **Description:** Unenrolls a user from a specific course.
*   **Path Parameter:** `{email}` - The URL-encoded email address of the user.
*   **Request Body:**
    ```json
    {
      "courseId": "number"
    }
    ```
*   **Success Response (200 OK):** `{ "message": "Kurz byl úspěšně odhlášen." }`
*   **Error Responses:**
    *   `400 Bad Request`: If `{email}` or `courseId` are missing.
    *   `404 Not Found`: If the user or the enrollment doesn't exist. `{ "message": "Uživatel nenalezen." }` or `{ "message": "Kurz nebyl nalezen nebo uživatel není zapsán." }`
    *   `500 Internal Server Error`: `{ "message": "Chyba serveru." }`

## Teachers

### `GET /api/teachers`

*   **Description:** Retrieves a list of all users with the role 'teacher'.
*   **Success Response (200 OK):**
    ```json
    [
      {
        "id": "number",
        "firstName": "string",
        "lastName": "string",
        "email": "string",
        "role": "teacher",
        "photoUrl": "string | null"
      }
      // ... more teachers
    ]
    ```
*   **Error Response (500 Internal Server Error):** `{ "error": "Failed to fetch teachers" }`

## Quiz Results

### `POST /api/quiz-results`

*   **Description:** Saves the result of a quiz taken by a student.
*   **Request Body:**
    ```json
    {
      "studentId": "number",
      "lectureId": "number", // ID of the quiz lecture
      "score": "number", // Percentage score (e.g., 75)
      "maxScore": "number (optional, default: 0)", // Max possible score (e.g., 100)
      "answers": "string | null (JSON, optional)" // Student's answers
    }
    ```
*   **Success Response (201 Created):** The created quiz result object.
*   **Error Responses:**
    *   `400 Bad Request`: If required fields are missing. `{ "error": "Missing required fields" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to save quiz result" }`

### `GET /api/quiz-results?studentId={studentId}&lectureId={lectureId}`

*   **Description:** Retrieves quiz results for a specific student. Can optionally filter by a specific quiz lecture.
*   **Query Parameters:**
    *   `studentId` (required): The ID of the student.
    *   `lectureId` (optional): The ID of the specific quiz lecture to filter by.
*   **Success Response (200 OK):** An array of quiz result objects, ordered by date taken descending.
*   **Error Responses:**
    *   `400 Bad Request`: If `studentId` is missing. `{ "error": "Student ID is required" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to fetch quiz results" }`

## Statistics

### `GET /api/statistics/teacher?courseId={courseId}`

*   **Description:** Retrieves statistics for a specific course from a teacher's perspective.
*   **Query Parameter:** `courseId` (required): The ID of the course.
*   **Success Response (200 OK):**
    ```json
    {
      "enrolledStudents": "number",
      "completedQuizzes": "number", // Total quiz attempts for the course
      "averageScore": "number", // Average score across all quiz attempts
      "scoreDistribution": "[number, number, number, number, number]", // Counts for score ranges [0-20, 21-40, 41-60, 61-80, 81-100]
      "quizNames": ["string", ...], // Names of quizzes in the course
      "quizScores": ["number", ...] // Average score for each corresponding quiz
    }
    ```
*   **Error Responses:**
    *   `400 Bad Request`: If `courseId` is missing. `{ "error": "Course ID is required" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to fetch statistics" }`

### `GET /api/statistics/student?courseId={courseId}&studentId={studentId}`

*   **Description:** Retrieves statistics for a specific student within a specific course.
*   **Query Parameters:**
    *   `courseId` (required): The ID of the course.
    *   `studentId` (required): The ID of the student.
*   **Success Response (200 OK):**
    ```json
    {
      "completedQuizzes": "number", // Quizzes completed by the student in this course
      "averageScore": "number", // Student's average score across completed quizzes
      "bestScore": "number", // Student's highest score on any quiz in this course
      "quizNames": ["string", ...], // Names of quizzes in the course
      "scores": ["number | null", ...], // Student's score for each corresponding quiz (null if not taken)
      "averageScores": ["number", ...], // Average score across all students for each corresponding quiz
      "quizResults": [ // Detailed results for quizzes taken by the student
        {
          "id": "number",
          "quizName": "string",
          "dateTaken": "string (Date)",
          "score": "number"
        }
        // ... more results
      ]
    }
    ```
*   **Error Responses:**
    *   `400 Bad Request`: If `courseId` or `studentId` are missing. `{ "error": "Course ID and Student ID are required" }`
    *   `500 Internal Server Error`: `{ "error": "Failed to fetch statistics" }`

## File Uploads

### `POST /api/upload`

*   **Description:** Uploads a generic file (likely intended for course materials or profile pictures) to the `public/uploads/` directory.
*   **Request Body:** `FormData` containing a `file` field.
*   **Success Response (200 OK):**
    ```json
    {
      "success": true,
      "path": "/uploads/timestamp_filename.ext"
    }
    ```
*   **Error Responses:**
    *   `400 Bad Request`: If no file is received. `{ "error": "No file received" }`
    *   `500 Internal Server Error`: `{ "error": "Error uploading file" }`

### `POST /api/upload-video`

*   **Description:** Uploads a video file specifically to the `public/uploads/videos/` directory.
*   **Request Body:** `FormData` containing a `file` field.
*   **Success Response (200 OK):**
    ```json
    {
      "success": true,
      "path": "/uploads/videos/timestamp_filename.ext"
    }
    ```
*   **Error Responses:**
    *   `400 Bad Request`: If no file is received. `{ "error": "No file received" }`
    *   `500 Internal Server Error`: `{ "error": "Error uploading video" }`

