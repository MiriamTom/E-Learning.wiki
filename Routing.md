# Routing in E-Learning Platform
The E-Learning platform uses Next.js's built-in routing system with the newer App Router pattern. This provides a file-system based routing mechanism where routes are defined by the folder structure in the [app](vscode-file://vscode-app/d:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) directory.

## Key Routing Components
### Base Routing Structure
The routing structure follows Next.js App Router conventions:

- Page Routes: Defined by folders with a [page.tsx](vscode-file://vscode-app/d:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) file
- API Routes: Defined by folders with a [route.ts](vscode-file://vscode-app/d:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) file
- Dynamic Routes: Denoted by square brackets in folder names (e.g., [id])

## Main Page Routes
- Home Page: / - Landing page for the application
- Course Listing: /courses - Displays available courses
- Course Detail: /courses/[id] - Shows detailed information for a specific course
- Course Management: /courseManagement - Teacher interface for managing courses
- Create Course: /courseManagement/create-course
- Edit Course: /courseManagement/edit-course/[id]
Profile Pages:
- Student Profile: /profile - Student dashboard
- Teacher Profile: /teacher - Teacher dashboard


## Dynamic Routing
The application makes extensive use of dynamic routes for resource-specific pages:
- Dynamic Parameters: Routes like /courses/[id] extract the [id](vscode-file://vscode-app/d:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) parameter for data fetching
- Optional Catch-all Routes: The authentication route /api/auth/[...nextauth] handles various auth-related paths


## API Routes
The platform has a comprehensive API with these main route categories:

### Authentication:
``` 
/api/auth/[...nextauth] - NextAuth.js routes for authentication
/api/register - User registration
/api/login - User login
``` 

### Course Management:
``` 
/api/courses - List, create courses
/api/courses/[id] - Get, update, delete specific course
``` 
### Lecture Management:
``` 
/api/lectures - List (by courseId), create lectures
/api/lectures/[id] - Get, update, delete specific lecture
``` 
### User Management:
``` 
/api/users/[email] - Get, update, delete (unenroll) user details
/api/teachers - List teachers
``` 
### Quiz & Assessment:
``` 
/api/quiz-results - Save and retrieve quiz results
``` 
### Analytics:
``` 
/api/statistics/student - Student performance data
/api/statistics/teacher - Teacher/course analytics
```  
### Media Management:
``` 
/api/upload - Static file uploads
/api/upload-video - Video file uploads
``` 

## API Route Error Handling
API routes implement consistent error handling with appropriate HTTP status codes:
- 400 Bad Request: Invalid or missing parameters
- 401 Unauthorized: Authentication issues
- 403 Forbidden: Permission issues
- 404 Not Found: Resource not found
- 500 Server Error: Internal errors


Route Organization
The project organizes routes in a logical structure:

User-facing pages are in the root of /app
Admin/management pages are in /app/courseManagement
API endpoints are in /app/api with domain-specific subfolders



