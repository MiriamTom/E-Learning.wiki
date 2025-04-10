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

