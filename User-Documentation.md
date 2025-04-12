# User Documentation
This document provides a guide on how to use the E-Learning Platform based on different user roles.

## 1. Common Features (All Users)
### 1.1. Registration and Login
- **Registration**: New users can create an account using the Sign Up form. This involves providing a first name, last name, email, and password. The registration logic is handled by the `/api/register` endpoint.
- **Login**: Existing users can log in using their email and password via the Sign In form. Authentication is managed by NextAuth.js.
- **Logout**: Logged-in users can log out using the dropdown menu.

### 1.2. Profile Viewing
- All logged-in users can view their basic profile information (name, email, role) by navigating to the profile page (likely `/profile`). See `src/app/profile/page.tsx`.

### 1.3. Browsing Courses
- All users (even logged-out ones) can typically browse the list of available courses, often displayed on the homepage `src/components/Home/Courses/index.tsx` or a dedicated courses page `src/components/Course/List/index.tsx`.

## 2. Student Role (student)
### 2.1. Enrolling in Courses
- Students can enroll in available courses. On the course detail page `src/app/courses/[id]/page.tsx`, there is an "Enroll" button.
- For premium courses, this button might redirect to a payment process (Stripe integration seems intended but might not be fully implemented).
- Enrollment logic involves updating the user's enrollments via the `/api/users/[email]` endpoint (PUT method).

### 2.2. Viewing Enrolled Courses
- Students can see a list of courses they are enrolled in on their profile page (`<UserEnrollments>` component).

### 2.3. Accessing Course Content
Once enrolled, students can view the content of the course on the course detail page `src/app/courses/[id]/page.tsx`:
- Course description and details
- Lectures (Text, Video, Quiz content)
- Materials and Assignments (if implemented)

### 2.4. Unenrolling from Courses
- Students can unenroll from a course via a button on the course detail page (`src/app/courses/[id]/page.tsx`).
- This action calls the `/api/users/[email]` endpoint (DELETE method).

### 2.5. Viewing Statistics
- Students can view their statistics for a specific course on the course detail page (`src/app/courses/[id]/page.tsx`) using the `<StudentStatistics>` component.

## 3. Teacher Role (teacher)
### 3.1. Teacher Profile
- Teachers have a specific profile view, accessible via `/teacher` (`src/app/teacher/page.tsx`), which displays their details and lists the courses they have created.

### 3.2. Course Management
- Teachers can access a course management dashboard (`src/components/Course/Management/index.tsx`), typically linked from the main course list or their profile.

**Creating Courses**:
- Navigate to "Create Course" page (`src/app/courseManagement/create-course/page.tsx`)
- Fill out course details using the `<CourseForm>`
- After creating the basic course structure (via POST to `/api/courses`), they can add lectures

**Editing Courses**:
- Navigate to "Edit Course" page (`src/app/courseManagement/edit-course/[id]/page.tsx`)
- Modify details using the `<CourseForm>` (PUT request to `/api/courses/[id]`)
- Manage lectures using the `<AddLecture>` component within the edit page

**Deleting Courses**:
- Teachers can delete courses they own, likely via a button on the course detail page (`src/app/courses/[id]/page.tsx`) which triggers a DELETE request to `/api/courses/[id]`

### 3.3. Lecture Management
Within the "Create Course" or "Edit Course" pages, teachers use the `<AddLecture>` component to manage lectures for a specific course.

**Adding Lectures**:
- Create new lectures with a title and select content types (Text, Video, Quiz)
- Uses POST to `/api/lectures` (`src/app/api/lectures/route.ts`)
  - Text content: `<TextEditor>`
  - Video content: `<VideoUpload>` (uploads to `/api/upload-video`)
  - Quiz content: `<QuizEditor>`

**Editing Lectures**:
- Modify existing lectures (title, content)
- Uses PUT to `/api/lectures/[id]` (`src/app/api/lectures/[id]/route.ts`)

**Deleting Lectures**:
- Remove lectures from a course
- Uses DELETE to `/api/lectures/[id]` (`src/app/api/lectures/[id]/route.ts`)

### 3.4. Viewing Statistics
- Teachers can view statistics for courses they own on the course detail page (`src/app/courses/[id]/page.tsx`) using the `<TeacherStatistics>` component.

## 4. Administrator Role (admin)
(Functionality for the admin role is less defined in the provided code snippets but inferred from standard practices and the README)

- **User Management**: Admins likely have the ability to view all users and