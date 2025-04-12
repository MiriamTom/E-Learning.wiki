MistiisP: chci do githubu přidat wiki page "express node.js". řekni mi co bych do ní mohla napsat v angličtině a zda název odpovída.

GitHub: Jasně, zde je několik návrhů na obsah pro vaši wiki stránku a zpětná vazba k názvu.

**Feedback on the Title:**

The title "express node.js" is descriptive, but a more standard and slightly cleaner title might be simply **"Express.js"** or perhaps **"Using Express.js in [Project Name]"** if the wiki is specific to a particular project. Using just "Express.js" is common as Express is the framework's name, and it's implicitly understood to run on Node.js.

**Content Suggestions (in English):**

Here are some sections you could include in your "Express.js" wiki page:

---

**1. Introduction / Overview**

*   **What is Express.js?** A brief explanation of Express.js as a minimal and flexible Node.js web application framework.
*   **Why are we using it?** Explain the reasons for choosing Express.js for this project (e.g., simplicity, performance, large community, middleware support).
*   **Scope:** Mention what this wiki page covers (e.g., project-specific usage, setup, core concepts used).

**2. Setup and Installation**

*   **Prerequisites:** List any prerequisites (e.g., Node.js version).
*   **Installation:** How to install Express.js as a project dependency (`npm install express` or `yarn add express`).
*   **Basic Server Setup:** A minimal code example showing how to set up a basic Express server within the project structure.

```javascript
const express = require('express');
const app = express();
const port = 3000; // Or process.env.PORT

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(port, () => {
  console.log(`Example app listening at http://localhost:${port}`);
});
```

**3. Core Concepts Used in This Project**

*   **Routing:** Explain how routing is handled. Include examples of defining routes (GET, POST, etc.) relevant to the project.
    *   Basic routes (`app.get('/users', ...)`)
    *   Route parameters (`app.get('/users/:userId', ...)`)
    *   Router module usage (`express.Router()`) if applicable.
*   **Middleware:** Describe the concept of middleware and list important middleware used in the project.
    *   Built-in middleware (e.g., `express.json()`, `express.urlencoded()`, `express.static()`).
    *   Third-party middleware (e.g., `cors`, `morgan`, authentication middleware like Passport.js).
    *   Custom middleware specific to the project (provide examples).
*   **Request Handling:** How request objects (`req`) are used (e.g., accessing parameters, query strings, body, headers).
*   **Response Handling:** How response objects (`res`) are used (e.g., sending JSON with `res.json()`, setting status codes with `res.sendStatus()` or `res.status().send()`, rendering templates if applicable).
*   **Error Handling:** Explain the project's strategy for handling errors in Express (e.g., using a dedicated error-handling middleware).

**4. Project-Specific Conventions and Examples**

*   **Directory Structure:** Where Express-related code (routes, controllers, middleware) resides in the project.
*   **API Endpoints:** List key API endpoints provided by the Express application.
*   **Authentication/Authorization:** How Express integrates with the project's authentication/authorization mechanisms.
*   **Database Interaction:** Examples of how Express routes/controllers interact with the database layer.

**5. Best Practices**

*   List any project-specific best practices for writing Express code (e.g., naming conventions, use of async/await, structuring controllers).

**6. Troubleshooting**

*   Common issues encountered with Express in this project and their solutions.

**7. Further Resources**

*   Link to the official Express.js documentation: [https://expressjs.com/](https://expressjs.com/)
*   Links to relevant tutorials or articles used by the team.

---

You can pick and choose the sections most relevant to your project's use of Express.js. Good luck with your wiki page!

MistiisP: tak teď v kontextu projektu a kódu mi napiš text v angličtině, který přidam na wiki github page s název "Express.js"

GitHub Copilot: Enable Gemini 2.5 Pro (Preview) for all clients
Enable access to the latest Gemini 2.5 Pro model from Google. [Learn more about how GitHub Copilot serves Gemini 2.5 Pro](https://docs.github.com/en/copilot/using-github-copilot/ai-models/choosing-the-right-ai-model-for-your-task#gemini-25-pro).

MistiisP: @GitHubCopilot Enable: "Enable Gemini 2.5 Pro (Preview) for all clients"

GitHub Copilot: Okay, here is a template for your "Express.js" GitHub wiki page, written in English. You'll need to fill in the project-specific details where indicated (like paths or specific middleware names).

---

# Express.js

## Introduction

This page documents the usage of the Express.js framework within the **[Project Name]** project. Express.js is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications.

We use Express.js primarily for:

*   Building the RESTful API endpoints.
*   Handling HTTP requests and responses.
*   Implementing middleware for tasks like request logging, authentication, and data validation.

## Setup and Installation

Express.js is included as a project dependency.

1.  **Prerequisites:** Ensure you have Node.js (check `package.json` for the required version) and npm/yarn installed.
2.  **Installation:** Run `npm install` or `yarn install` in the project root directory to install Express and other dependencies.
3.  **Running the Server:** The main server file (likely `server.js`, `app.js`, or `index.js` in the root) sets up the Express application. You can typically start the server using a script defined in `package.json`, such as `npm start` or `npm run dev`.

```javascript
// Example: Basic server setup snippet (adapt if needed)
// filepath: [path/to/your/main/server/file.js]
const express = require('express');
// ... other requires ...

const app = express();
const PORT = process.env.PORT || 3000; // Or your project's port configuration

// --- Middleware Setup ---
// Example: Body parsing middleware
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
// Example: Logging middleware (e.g., morgan)
// app.use(morgan('dev'));
// Example: CORS middleware (if applicable)
// const cors = require('cors');
// app.use(cors());
// ... add other project-specific middleware ...

// --- Routes ---
// Example: Mounting route handlers
// const apiRoutes = require('./routes/api'); // Adjust path as needed
// app.use('/api', apiRoutes);
// app.get('/', (req, res) => res.send('Server is running!'));
// ... add other routes ...

// --- Error Handling ---
// Example: Central error handler middleware (should be last)
// app.use((err, req, res, next) => {
//   console.error(err.stack);
//   res.status(500).send('Something broke!');
// });
// ... add project's error handler ...

app.listen(PORT, () => {
  console.log(`Server listening on port ${PORT}`);
});
```

## Core Concepts Used

### Routing

Routing defines how the application responds to client requests to specific endpoints (URIs) and HTTP methods.

*   **Route Definitions:** Routes are primarily defined in the `[path/to/your/routes/directory]` directory. We often use `express.Router()` to modularize routes.
*   **Example Route:**
    ```javascript
    // filepath: [path/to/a/route/file.js]
    const express = require('express');
    const router = express.Router();
    // const someController = require('../controllers/someController'); // Example controller import

    // GET request to /api/items
    router.get('/items', /* someController.getItems */ (req, res) => {
        // Logic to fetch items
        res.json({ message: 'List of items' });
    });

    // POST request to /api/items
    router.post('/items', /* someController.createItem */ (req, res) => {
        // Logic to create an item using req.body
        res.status(201).json({ message: 'Item created', data: req.body });
    });

    module.exports = router;
    ```
*   **Route Parameters:** Used for capturing values from the URL path (e.g., `/api/users/:userId`). Access via `req.params.userId`.
*   **Query Strings:** Accessed via the `req.query` object (e.g., `/api/search?term=express`).

### Middleware

Middleware functions have access to the request (`req`), response (`res`), and the `next` middleware function in the application’s request-response cycle.

*   **Built-in:** We use `express.json()` and `express.urlencoded()` for parsing request bodies. `express.static()` might be used for serving static files (e.g., from a `public` directory).
*   **Third-Party:** Common middleware includes:
    *   `cors`: For enabling Cross-Origin Resource Sharing.
    *   `morgan`: For HTTP request logging.
    *   `[Authentication Middleware, e.g., passport]`: For handling user authentication.
    *   *(List any other significant third-party middleware)*
*   **Custom:** Project-specific middleware (e.g., for validation, authorization checks) can be found in `[path/to/your/middleware/directory]`.

### Error Handling

We use a centralized error-handling middleware function defined at the end of the middleware stack in `[path/to/your/main/server/file.js]`. This function catches errors passed via `next(err)` from routes or other middleware.

*(Briefly describe the specific error handling strategy if it's more complex, e.g., custom error classes, specific status codes).*

## Project Structure for Express

*   **Server Entry Point:** `[path/to/your/main/server/file.js]`
*   **Routes:** `[path/to/your/routes/directory]`
*   **Controllers (if used):** `[path/to/your/controllers/directory]` (Logic separated from route definitions)
*   **Middleware:** `[path/to/your/middleware/directory]`
*   **Configuration:** `[path/to/your/config/directory]` (Database, environment variables, etc.)

## Further Resources

*   **Express.js Official Documentation:** [https://expressjs.com/](https://expressjs.com/)
*   **[Link to any relevant internal documentation or style guides]**

---

Remember to replace the bracketed placeholders (`[Project Name]`, `[path/to/...]`, etc.) with the actual details from your VSPI project.

MistiisP: # Our Project Structure for Express
- Server Entry Point: [path/to/your/main/server/file.js]
- Routes: [path/to/your/routes/directory]
- Controllers (if used): [path/to/your/controllers/directory] (Logic separated from route definitions)
- Middleware: [path/to/your/middleware/directory]
- Configuration: [path/to/your/config/directory] (Database, environment variables, etc.) podívej se projekt dopln cesty

GitHub Copilot: Okay, based on the project structure which appears to be a **Next.js** application (using the App Router), the way Express.js concepts like routing and middleware are handled is different from a traditional standalone Express server.

Here's an updated section reflecting the Next.js structure:

---

## Project Structure (Next.js API Routes)

This project uses **Next.js**, which handles server-side logic, including API endpoints, differently than a traditional Express application. Express itself isn't directly used as the primary server, but Next.js API Routes provide similar functionality.

*   **API Route Handlers:** Instead of a single server entry point file, API endpoints are defined as route.ts (or `route.js`) files within the `src/app/api/` directory. Each file typically exports functions corresponding to HTTP methods (e.g., `GET`, `POST`).
    *   Example: [`src/app/api/upload/route.ts`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\upload\route.ts)
    *   Example: [`src/app/api/upload-video/route.ts`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\upload-video\route.ts)
*   **Route Logic:** The logic for handling requests (similar to controllers in Express) is often contained directly within the exported functions (e.g., `POST`) inside the route.ts files. Complex logic might be abstracted into separate utility or service functions imported into these route handlers.
*   **Middleware:** Next.js has its own middleware system. Middleware logic is typically defined in a `middleware.ts` (or `.js`) file located at the root of the `src` or `app` directory, or within specific route segments if needed. There isn't a dedicated separate `middleware` directory like in some Express structures.
*   **Configuration:** Configuration is primarily managed through:
    *   Environment variables (e.g., `.env`, `.env.local` - see [`.gitignore`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\.gitignore)).
    *   The `next.config.js` or `next.config.mjs` file (if present in the project root).

---

MistiisP: Error Handling
We use a centralized error-handling middleware function defined at the end of the middleware stack in [path/to/your/main/server/file.js]. This function catches errors passed via next(err) from routes or other middleware. v kontextu projektu a kódu popis lepe error handling

GitHub Copilot: Okay, here's an updated "Error Handling" section reflecting how errors are managed in the Next.js API routes within your project:

---

### Error Handling

In this Next.js project, error handling within API routes (located under [`src/app/api/`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api)) is typically managed **within each route handler function** (e.g., `GET`, `POST`, `PUT`, `DELETE`) using `try...catch` blocks, rather than a single centralized middleware function like in traditional Express setups.

**Common Pattern:**

1.  The main logic for the route (database interactions, processing data) is placed inside a `try` block.
2.  If an operation is successful, a `NextResponse.json()` is returned with the data and a success status code (e.g., 200 OK, 201 Created).
3.  If any error occurs during the execution of the `try` block, it is caught by the `catch` block.
4.  Inside the `catch` block:
    *   The error is usually logged to the server console using `console.error()`.
    *   A `NextResponse.json()` is returned containing an error message (often in an `{ error: '...' }` object) and an appropriate HTTP error status code (e.g., `500` for internal server errors, `400` for bad requests, `404` for not found).
5.  Specific validation checks (e.g., for invalid IDs or missing data) might return error responses directly within the `try` block or before it, often with `400` or `404` status codes.

**Example (from [`src/app/api/courses/route.ts`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\courses\route.ts)):**

```typescript
import { NextRequest, NextResponse } from 'next/server';
import prisma from '@/lib/prisma';

export async function GET() {
    try {
        // --- Try block: Main logic ---
        const courses = await prisma.course.findMany({
            // ... include options ...
            orderBy: {
                createdAt: 'desc',
            },
        });

        // --- Success Response ---
        return NextResponse.json(courses);
    } catch (error) {
        // --- Catch block: Error Handling ---
        console.error('Nepovedlo se získat kurzy, chyba:', error); // Logging
        // --- Error Response ---
        return NextResponse.json(
            { error: 'Nepovedlo se získat kurzy' },
            { status: 500 } // HTTP Status Code
        );
    }
}

export async function POST(req: NextRequest) {
    try {
        const body = await req.json();

        // --- Specific Validation Check ---
        if (!body.title || !body.teacherId) {
            return NextResponse.json(
                { error: 'Title and teacherId are required' },
                { status: 400 } // Specific Error Status
            );
        }

        // --- Try block: Main logic ---
        const course = await prisma.course.create({
            data: { /* ... course data ... */ },
        });

        // --- Success Response ---
        return NextResponse.json(course, { status: 201 });
    } catch (error) {
        // --- Catch block: Error Handling ---
        console.error('Failed to create course:', error); // Logging
        // --- Error Response ---
        return NextResponse.json(
            { error: 'Failed to create course' },
            { status: 500 } // HTTP Status Code
        );
    }
}
```

This localized approach allows for specific error handling tailored to each API endpoint.

---

MistiisP: teď mám react.js wiki page. napiš v angličtině text, který následně zkopíruju. v kontextu codebase, projektu to piš

GitHub Copilot: Okay, here is a draft for your "React.js" GitHub wiki page, tailored to your Next.js project context:

---

# React.js

## Introduction

React.js is the core JavaScript library used for building the user interface (UI) of this **[Project Name]** application. As we are using the **Next.js** framework, React provides the foundation for creating interactive and reusable UI components within the Next.js structure.

## Key React Concepts Used

This project leverages modern React features, primarily within the Next.js App Router paradigm:

*   **Components:** The UI is built using functional components. Reusable components are typically located in the [`src/components/`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components) directory.
    *   Examples: [`<CourseCard>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\CourseCard\index.tsx), [`<Header>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Layout\Header\index.tsx), [`<AddLecture>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\AddLecture\index.tsx).
*   **JSX:** We use JSX (JavaScript XML) syntax to declaratively describe the structure of UI components.
*   **Hooks:** Functional components utilize hooks for state, side effects, and context. Common hooks include:
    *   `useState`: For managing local component state (e.g., form inputs, loading status, modal visibility). Seen in many components like [`<AddLecture>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\AddLecture\index.tsx), [`<CourseForm>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\CourseForm\index.tsx).
    *   `useEffect`: For handling side effects like data fetching, subscriptions, or manual DOM manipulations after rendering. Seen in components fetching data like [`<CourseList>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\List\index.tsx), [`<Mentor>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Home\Mentor\index.tsx).
    *   `useRef`: For accessing DOM elements directly (e.g., file inputs in [`<VideoUpload>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\Lecture-components\VideoUpload.tsx)) or persisting values without causing re-renders.
    *   `useRouter` (from `next/navigation`): For programmatic navigation (e.g., in [`<ProfilePage>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\profile\page.tsx), [`<Header>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Layout\Header\index.tsx)).
    *   `useSession` (from `next-auth/react`): For accessing authentication session data. Used extensively for conditional rendering and data fetching (e.g., [`<Header>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Layout\Header\index.tsx), [`<ProfilePage>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\profile\page.tsx)).
    *   `useTheme` (from `next-themes`): For managing light/dark mode ([`<ThemeToggler>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Layout\Header\ThemeToggler.tsx)).
*   **Props:** Data is passed down from parent to child components via props (e.g., passing `course` data to [`<CourseCard>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\CourseCard\index.tsx)).
*   **Client and Server Components:** Following the Next.js App Router model:
    *   **Server Components:** Components are Server Components by default. They run on the server and are good for fetching data directly and reducing client-side JavaScript. Page files (`page.tsx`) are often Server Components initially.
    *   **Client Components:** Components requiring interactivity, state, lifecycle effects (hooks like `useState`, `useEffect`), or browser-only APIs must be marked with the `"use client";` directive at the top of the file. Many components in [`src/components/`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components) are Client Components (e.g., [`<Header>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Layout\Header\index.tsx), [`<AddLecture>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\AddLecture\index.tsx)).

## Project Structure for React/Next.js

*   **Pages/Routes:** UI for specific routes is defined in page.tsx files within the [`src/app/`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app) directory (e.g., [`src/app/profile/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\profile\page.tsx), [`src/app/courses/[id]/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\courses\[id]\page.tsx)).
*   **Layouts:** Shared UI structure is defined in layout.tsx files (e.g., the root layout [`src/app/layout.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\layout.tsx)).
*   **Reusable Components:** Found in [`src/components/`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components), often organized by feature or type (e.g., `Auth`, `Course`, `Layout`, `Common`).
*   **API Routes:** While part of Next.js, API logic in [`src/app/api/`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api) is separate from the React UI rendering.

## Styling

Components are primarily styled using **Tailwind CSS**. Utility classes are applied directly within the JSX. Configuration can be found in [`tailwind.config.ts`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\tailwind.config.ts). Global styles are in [`src/app/globals.css`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\globals.css).

## Key React-Related Libraries

*   **`next`**: The core framework built on React.
*   **`next-auth`**: For authentication handling.
*   **`react-hot-toast`**: For displaying notifications ([`<ToasterContext>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\contex\ToasetContex.tsx)).
*   **`react-slick`**: For creating carousels/sliders (e.g., [`<Courses>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Home\Courses\index.tsx), [`<Mentor>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Home\Mentor\index.tsx)).
*   **`react-chartjs-2`**: For rendering charts (e.g., [`<TeacherStatistics>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Statistics\TeacherStatistics.tsx)).
*   **`@iconify/react`**: Used for easily embedding icons within components.
*   **`react-quill`**: A rich text editor component ([`<TextEditor>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\Lecture-components\TextEditor.tsx)).
*   **`next-themes`**: For managing theme switching (light/dark mode).

## Resources

*   **React Official Documentation:** [https://react.dev/](https://react.dev/)
*   **Next.js Official Documentation:** [https://nextjs.org/docs](https://nextjs.org/docs) (Especially the App Router section)

---

MistiisP: dokážeš vygenerovat flow chart?

GitHub Copilot: I cannot directly generate graphical flowchart images.

However, I can describe a process flow in text or generate a text-based representation using formats like Mermaid syntax, which can then be rendered into a flowchart by tools that support it.

What specific process or flow would you like me to represent? For example, are you interested in:

*   The user authentication flow?
*   The process of creating a course?
*   The data flow for fetching course details?
*   Something else?

MistiisP: udělej User Documentation wiki github page na zakladně kodu a projektu.

GitHub Copilot: Okay, here is a draft for a "User Documentation" GitHub wiki page based on your project's codebase.

---

# User Documentation

This document provides a guide on how to use the E-Learning Platform based on different user roles.

## 1. Common Features (All Users)

### 1.1. Registration and Login

*   **Registration:** New users can create an account using the Sign Up form, typically accessible from the [Header](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Layout\Header\index.tsx). This involves providing a first name, last name, email, and password. The registration logic is handled by the [`/api/register`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\register\route.ts) endpoint.
*   **Login:** Existing users can log in using their email and password via the Sign In form, also accessible from the [Header](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Layout\Header\index.tsx). Authentication is managed by NextAuth.js.
*   **Logout:** Logged-in users can log out using the dropdown menu in the [Header](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Layout\Header\index.tsx).

### 1.2. Profile Viewing

*   All logged-in users can view their basic profile information (name, email, role) by navigating to the profile page (likely `/profile`). See [`src/app/profile/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\profile\page.tsx).

### 1.3. Browsing Courses

*   All users (even logged-out ones) can typically browse the list of available courses, often displayed on the homepage ([`src/components/Home/Courses/index.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Home\Courses\index.tsx)) or a dedicated courses page ([`src/components/Course/List/index.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\List\index.tsx)).

## 2. Student Role (`student`)

### 2.1. Enrolling in Courses

*   Students can enroll in available courses. On the course detail page ([`src/app/courses/[id]/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\courses\[id]\page.tsx)), there is an "Enroll" button.
*   For premium courses, this button might redirect to a payment process (Stripe integration seems intended but might not be fully implemented).
*   Enrollment logic involves updating the user's enrollments via the [`/api/users/[email]`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\users\[email]\route.ts) endpoint (PUT method).

### 2.2. Viewing Enrolled Courses

*   Students can see a list of courses they are enrolled in on their profile page ([`src/app/profile/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\profile\page.tsx) using the [`<UserEnrollments>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\profile\UserEntrollments.tsx) component).

### 2.3. Accessing Course Content

*   Once enrolled, students can view the content of the course on the course detail page ([`src/app/courses/[id]/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\courses\[id]\page.tsx)). This includes:
    *   Course description and details.
    *   Lectures (Text, Video, Quiz content).
    *   Materials and Assignments (if implemented).

### 2.4. Unenrolling from Courses

*   Students can unenroll from a course via a button on the course detail page ([`src/app/courses/[id]/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\courses\[id]\page.tsx)).
*   This action calls the [`/api/users/[email]`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\users\[email]\route.ts) endpoint (DELETE method).

### 2.5. Viewing Statistics

*   Students can view their statistics for a specific course on the course detail page ([`src/app/courses/[id]/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\courses\[id]\page.tsx)) using the `<StudentStatistics>` component (implementation details not fully shown).

## 3. Teacher Role (`teacher`)

### 3.1. Teacher Profile

*   Teachers have a specific profile view, accessible via `/teacher` ([`src/app/teacher/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\teacher\page.tsx)), which displays their details and lists the courses they have created.

### 3.2. Course Management

*   Teachers can access a course management dashboard ([`src/components/Course/Management/index.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\Management\index.tsx)), typically linked from the main course list or their profile.
*   **Creating Courses:** Teachers can navigate to a "Create Course" page ([`src/app/courseManagement/create-course/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\courseManagement\create-course\page.tsx)).
    *   They first fill out course details using the [`<CourseForm>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\CourseForm\index.tsx).
    *   After creating the basic course structure (via POST to `/api/courses`), they can add lectures.
*   **Editing Courses:** Teachers can edit courses they own.
    *   Navigate to the "Edit Course" page ([`src/app/courseManagement/edit-course/[id]/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\courseManagement\edit-course\[id]\page.tsx)).
    *   Modify details using the [`<CourseForm>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\CourseForm\index.tsx) (PUT request to `/api/courses/[id]`).
    *   Manage lectures using the [`<AddLecture>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\AddLecture\index.tsx) component within the edit page.
*   **Deleting Courses:** Teachers can delete courses they own, likely via a button on the course detail page ([`src/app/courses/[id]/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\courses\[id]\page.tsx)) which triggers a DELETE request to `/api/courses/[id]`.

### 3.3. Lecture Management

*   Within the "Create Course" or "Edit Course" pages, teachers use the [`<AddLecture>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\AddLecture\index.tsx) component to manage lectures for a specific course (`courseId`).
*   **Adding Lectures:** Create new lectures with a title and select content types (Text, Video, Quiz).
    *   Uses POST to `/api/lectures` ([`src/app/api/lectures/route.ts`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\lectures\route.ts)).
    *   Text content is added via [`<TextEditor>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\Lecture-components\TextEditor.tsx).
    *   Video content involves uploading a video via [`<VideoUpload>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\Lecture-components\VideoUpload.tsx) (uploads to `/api/upload-video`).
    *   Quiz content is added via [`<QuizEditor>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\Lecture-components\QuizEditor.tsx).
*   **Editing Lectures:** Modify existing lectures (title, content).
    *   Uses PUT to `/api/lectures/[id]` ([`src/app/api/lectures/[id]/route.ts`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\lectures\[id]\route.ts)).
*   **Deleting Lectures:** Remove lectures from a course.
    *   Uses DELETE to `/api/lectures/[id]` ([`src/app/api/lectures/[id]/route.ts`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\lectures\[id]\route.ts)).

### 3.4. Viewing Statistics

*   Teachers can view statistics for courses they own on the course detail page ([`src/app/courses/[id]/page.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\courses\[id]\page.tsx)) using the [`<TeacherStatistics>`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Statistics\TeacherStatistics.tsx) component.

## 4. Administrator Role (`admin`)

*(Functionality for the admin role is less defined in the provided code snippets but inferred from standard practices and the README)*

*   **User Management:** Admins likely have the ability to view all users and potentially manage their roles (e.g., approve teacher requests, although the approval mechanism isn't explicitly shown).
*   **Course Oversight:** Admins might be able to view, edit, or delete any course on the platform, overriding teacher ownership if necessary. The course management UI ([`src/components/Course/Management/index.tsx`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\components\Course\Management\index.tsx)) includes a toggle to "Show All Courses", which might be intended for admin use.
*   **Platform Configuration:** May have access to settings not available to other roles.

---

MistiisP: udělej mi text pro "api reference" wiki page.

GitHub Copilot: Okay, here is a draft for your "API Reference" GitHub wiki page, based on the API routes found in your project.

---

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

*   **Description:** *This route appears to exist ([`src/app/api/login/route.ts`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\login\route.ts)) but authentication is primarily handled by NextAuth via `POST /api/auth/callback/credentials`.* It attempts to log in a user.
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

*   **Description:** Handled by the `next-auth` library for various authentication flows (session management, credential validation, etc.). See [NextAuth.js documentation](https://next-auth.js.org/) for details. The authorize logic is in [`src/app/api/auth/[...nextauth]/route.ts`](d:\Users\simon\Plocha\VSPI\E-Learning-main (2)\E-Learning-main\src\app\api\auth\[...nextauth]\route.ts).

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

---

*Note: This reference is based on the available code. Authentication/Authorization requirements for each endpoint (beyond basic login/register) are inferred and might need verification.*