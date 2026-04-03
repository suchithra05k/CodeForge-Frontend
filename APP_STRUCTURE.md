# CodeForge AI - Complete Application Structure

## Overview
CodeForge AI is a modern, professional SaaS platform for AI-powered project generation and comprehensive learning. Built with React, TypeScript, Tailwind CSS, and Motion (Framer Motion).

## Application Flow

### 1. Landing Page (`/`)
- Hero section with animated gradients and CTAs
- Features showcase
- How it works timeline
- Learning platform preview
- Tech stack display
- Benefits section
- Pricing tiers
- Footer with links

**CTAs Lead To:**
- "Get Started" → `/login`
- "Explore Platform" → `/login`

### 2. Login Page (`/login`)
- Modern authentication UI with 3D animations
- Floating geometric shapes
- Email/password form
- Social login options (Google, GitHub)
- Toggle between Sign In / Sign Up
- Back to home link

**After Login:** → `/dashboard`

### 3. Dashboard Home (`/dashboard`)
- Two main option cards:
  - **Build Your Project** → `/build-project`
  - **Start Learning** → `/learning`
- Quick access cards for:
  - My Projects
  - Learning Hub
  - Generate New
- User profile in navigation

### 4. Build Project Page (`/build-project`)
- Project configuration form:
  - Project title input
  - Frontend technology selection (React, Vue, Angular, etc.)
  - Backend technology selection (Node.js, Python, Java, etc.)
  - Database selection (MongoDB, PostgreSQL, MySQL, etc.)
  - Complexity level (Beginner, Intermediate, Advanced)
- Generate button with loading animation
- Success message with redirect to projects

**After Generation:** → `/my-projects`

### 5. User Dashboard - My Projects (`/my-projects`)
- Project statistics cards
- List of all generated projects with:
  - Project title and creation date
  - Tech stack badges
  - Status indicators (generating, ready, downloaded)
  - View and Download buttons
- Empty state with CTA

**Project Card Actions:**
- "View" → `/project/:id`
- "Download" → Downloads ZIP file

### 6. Project Details Page (`/project/:id`)
- Project header with tech stack
- **Folder Structure** - Interactive tree view showing:
  - Frontend directory structure
  - Backend directory structure
  - Database files
  - Configuration files
- **Technologies Used** - Detailed breakdown
- **How to Run** - Step-by-step setup guide:
  1. Extract ZIP
  2. Install frontend dependencies
  3. Install backend dependencies
  4. Configure environment variables
  5. Start database
  6. Run backend server
  7. Run frontend application
- Download ZIP button

### 7. Learning Hub (`/learning`)
- Three main learning paths:
  - **Designing** (`/learning/designing`)
  - **Development** (`/learning/development`)
  - **Deployment** (`/learning/deployment`)
- Learning features showcase:
  - Video tutorials
  - Detailed notes
  - Hands-on tasks
  - Mini projects
  - Quizzes
  - Certificates
- Learning journey visualization

### 8. Learning Sections

#### 8.1 Designing Section (`/learning/designing`)
Tools covered:
- **Figma** - Professional UI/UX design
- **Canva** - Graphic design and templates
- **Adobe XD** - Advanced prototyping

**Each tool leads to:** `/learning/course/designing/{tool-name}`

#### 8.2 Development Section (`/learning/development`)
Three categories:

**Frontend Development:**
- HTML & CSS
- JavaScript
- React
- Vue.js
- TypeScript
- Tailwind CSS

**Backend Development:**
- Node.js
- Python
- Java
- C# / .NET
- Spring Boot
- Django

**Database Management:**
- MySQL
- PostgreSQL
- MongoDB
- Redis
- Firebase
- Supabase

**Each technology leads to:** `/learning/course/{category}/{tech-name}`

#### 8.3 Deployment Section (`/learning/deployment`)
Platforms covered:
- **Vercel** - Frontend deployment
- **Netlify** - Static sites and JAMstack
- **AWS** - Enterprise cloud infrastructure
- **Docker** - Containerization
- **GitHub Actions** - CI/CD automation
- **Heroku** - Platform as a Service

**Each platform leads to:** `/learning/course/deployment/{platform-name}`

### 9. Course Detail Page (`/learning/course/:category/:tool`)
- Course overview with stats
- Progress tracking
- Three tabs:
  - **Overview** - What you'll learn, course features
  - **Curriculum** - 4 modules with lessons:
    1. Introduction & Fundamentals
    2. Intermediate Techniques
    3. Real-World Projects
    4. Advanced Topics & Mastery
  - **Resources** - Downloadable materials (PDFs, code repositories, cheat sheets)
- Lesson types:
  - Video tutorials
  - Reading materials
  - Quizzes
  - Coding tasks
  - Mini projects
- Progress indicator
- Certificate of completion

## Navigation Structure

```
/ (Landing)
├── /login (Authentication)
└── /dashboard (Main Hub)
    ├── /build-project (Project Generator)
    ├── /my-projects (Project List)
    │   └── /project/:id (Project Details)
    └── /learning (Learning Hub)
        ├── /learning/designing (Design Tools)
        │   └── /learning/course/designing/:tool
        ├── /learning/development (Full-Stack Development)
        │   └── /learning/course/{category}/:tech
        └── /learning/deployment (DevOps & Deployment)
            └── /learning/course/deployment/:platform
```

## Key Features

### Project Generation
1. User selects tech stack and complexity
2. AI generates complete full-stack project
3. Includes:
   - Folder structure
   - Frontend code
   - Backend API
   - Database schemas
   - Configuration files
   - README documentation
   - Deployment instructions
4. Downloadable as ZIP file

### Learning Platform
Each course includes:
- **Video Tutorials** - HD quality instructional videos
- **Detailed Notes** - Comprehensive written documentation
- **Quizzes** - Interactive assessments
- **Tasks** - Hands-on coding exercises
- **Mini Projects** - Real-world project implementations
- **Certificates** - Verified completion certificates
- **Progress Tracking** - Track learning progress
- **Downloadable Resources** - Course materials and code samples

## Design System

### Color Palette
- **Primary:** Cyan (#06B6D4) to Blue (#3B82F6)
- **Secondary:** Purple (#9333EA) to Pink (#EC4899)
- **Accent:** Orange (#F97316) to Red (#EF4444)
- **Background:** Dark (#0a0a0f)
- **Surface:** White with 5% opacity

### Components
- Glassmorphism effects (backdrop-blur)
- Gradient backgrounds
- Smooth animations with Motion
- Responsive grid layouts
- Card-based UI patterns
- Interactive hover states
- Progress indicators
- Badge components
- Icon integration (Lucide React)

### Typography
- Font sizes: Tailwind CSS v4 defaults
- Font weights: Regular (400), Semibold (600), Bold (700)
- Gradient text for headings

## Technical Stack

### Frontend
- React 18
- TypeScript
- Tailwind CSS v4
- React Router v7
- Motion (Framer Motion)
- Lucide React (icons)

### State Management
- React Context API
  - AuthContext (user authentication)
  - ProjectContext (project management)

### Routing
- React Router with Data Router pattern
- Client-side routing
- Dynamic route parameters

## Context Providers

### AuthContext
```typescript
{
  user: User | null,
  login: (email, password) => void,
  logout: () => void,
  isAuthenticated: boolean
}
```

### ProjectContext
```typescript
{
  projects: Project[],
  addProject: (project) => void,
  updateProjectStatus: (id, status) => void,
  getProject: (id) => Project | undefined
}
```

## Mock Data

The application includes sample data for demonstration:
- 2 pre-generated projects in ProjectContext
- Course curriculum with 4 modules per course
- Downloadable resources for each course
- Progress tracking with sample completion data

## Responsive Design

All pages are fully responsive with breakpoints:
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## Animations

- Page transitions with fade and slide effects
- Floating elements with continuous motion
- Hover effects on interactive elements
- Loading states with spinners
- Progress bars with smooth transitions
- 3D-style animations on login page

## Future Enhancements

Potential additions:
- Real backend API integration
- Actual project generation with AI
- Video player integration
- Quiz functionality with scoring
- Certificate generation and download
- User profile management
- Project sharing and collaboration
- Code editor integration
- Real-time progress sync
- Payment integration for premium features
