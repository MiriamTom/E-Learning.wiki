# Authentication System

## Overview
Our platform uses **NextAuth.js** to handle user authentication, providing secure sign-in, registration, and session management. The system supports:
- **Credentials Provider**: Email/password authentication with database storage
- Email/password credentials
- Role-based access control
- JWT session tokens
- Secure password hashing


## User Registration
### Process Flow
1. User submits registration form (/src/components/auth/index.tsx)
2. POST request to /api/register (/src/app/api/register/route.ts)
3. Server checks for existing email
4. Password hashed with bcrypt (12 rounds)
5. User record created in PostgreSQL
6. Auto-login via NextAuth.js `signIn()`

Registration API: /src/app/api/register/route.ts
Form Component: /src/components/auth/index.tsx
Auth Action: /src/lib/actions/auth.ts (registerUser)

## User Login
### Process Flow
1. User submits credentials via login form
2. NextAuth credentials provider validates via authorize function
3. Successful login generates JWT session token


## Session Management
JWT tokens stored in HTTP-only cookies

## Role-Based Authorization
Role | Permissions
Student | Course enrollment, assignment submission
Teacher | Course creation, grading
Admin | User management, system configuration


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


### Frontend (Components)
SignIn Form | `src/components/Auth/SignIn/index.tsx` |
SignUp Form | `src/components/Auth/SignUp/index.tsx` |
Login Page | `src/app/(site)/(auth)/signin/page.tsx` |
Register Page | `src/app/(site)/(auth)/signup/page.tsx` |


## Additional Features
Course Enrollment: Authenticated students can join courses
User Profile: Role-specific profile management
Protected API Endpoints: Role-based API access control
Password Recovery: Secure reset flow

