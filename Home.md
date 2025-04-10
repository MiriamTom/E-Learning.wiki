# Welcome to the E-Learning Platform Wiki

## Table of Contents
1. [What is E-learning?](#what-is-e-learning)
2. [Key Features](#key-features)
3. [Problems We Solve](#problems-we-solve)
4. [Getting Started](#getting-started)
5. [Technology Stack](#technology-stack)

***

## What is E-learning?
E-Learning is a modern web platform connecting teachers and students in an interactive online educational environment. Our system provides:

- Comprehensive course management tools
- Multi-format educational materials support
- Integrated knowledge assessment system
- Real-time communication channels
- Multi-language interface (English & Czech)

***

## Key Features

### For Educators
- Create and manage courses with rich content
- Develop interactive assignments and tests
- Monitor student progress with analytics
- Communicate via text and voice channels
- Issue completion certificates

### For Students
- Browse and enroll in available courses
- Access learning materials anytime
- Submit assignments and take tests
- Track personal progress
- Earn verifiable certificates

### For Administrators
- Manage user accounts and permissions
- Approve courses and instructors
- Handle platform configuration
- Resolve technical issues

***

## Problems We Solve

1. **Unified Learning Environment**  
   Replaces multiple disconnected tools with one integrated platform

2. **Structured Course Management**  
   Provides clear workflows for course creation and completion

3. **Real-time Feedback System**  
   Enables continuous progress tracking and assessment

4. **Universal Access**  
   Makes education available 24/7 from any device

5. **Seamless Communication**  
   Combines course materials with discussion tools

***

## Getting Started

### For Developers

#### Prerequisites
- Node.js v18+
- PostgreSQL 15+
- Git
- npm/yarn

#### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/USER/e-learning.git
   cd e-learning

2. **Backend Setup (Node.js/Express/Prisma)**
```bash
cd backend
npm install

# Configure environment variables
```bash
cp .env.example .env
# Edit .env with your database credentials

# Run database migrations
```bash
npx prisma migrate dev

# Start development server
```bash
npm run dev

3. **Frontend Setup (React)**
```bash
cd ../frontend
npm install
npm start

## Technology Stack

