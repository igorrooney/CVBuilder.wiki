# AI-Powered British CV Builder Specification

## Background

The CVBuilder platform is a cloud-based web application designed for British CV creation. Traditional CV builders lack compliance with British CV standards, ATS (Applicant Tracking System) compatibility, and AI-powered content suggestions. This platform ensures users can create industry-specific, ATS-optimized, and visually appealing CVs that align with UK employment norms.

## Requirements

### Core Features (Current Status)
- **Must Have**: Implement basic CV and cover letter generation functionality.
- **Must Have**: Set up CI/CD workflows for frontend and backend.
- **Must Have**: Configure branch-specific deployments.
- **Must Have**: Provide British CV templates following UK employment guidelines.

### Phase 1: Premium Features
- **Must Have**: AI-powered CV scoring and improvement suggestions using ML.NET.
- **Must Have**: Real-time ATS compatibility analysis.
- **Should Have**: Industry-specific CV templates (aligned with British CV standards).

### Phase 2: Collaboration Tools
- **Should Have**: Add collaborative editing capabilities.
- **Should Have**: Introduce job application tracking and reminders.
- **Could Have**: Provide an interview preparation guide with mock interview simulations.

### Phase 3: Advanced Integrations
- **Could Have**: LinkedIn profile import for auto-filling CV fields.
- **Could Have**: AI-powered job matching suggestions based on user CVs.

## System Architecture

- **Frontend**: Next.js (TypeScript), hosted on Vercel with branch-specific deployments.
- **Backend**: ASP.NET Core, deployed on Azure App Service, integrated with ML.NET AI models.
- **Database**: AWS RDS MySQL, managed via Entity Framework Core (EF Core).
- **Storage**: AWS S3 for CV and template storage.
- **Authentication**: ASP.NET Identity with OAuth2 & JWT authentication.
- **CI/CD**:
  - Frontend: Vercel GitHub Integration.
  - Backend: GitHub Actions deploys to Azure App Service.

## Database Schema

### `ApplicationUsers`
| Column        | Type          | Description |
|--------------|--------------|-------------|
| Id           | VARCHAR(450)  | Primary Key |
| FirstName    | VARCHAR(50)   | User's first name |
| LastName     | VARCHAR(50)   | User's last name |
| Email        | VARCHAR(255)  | User's email (protected) |
| ProfilePictureUrl | VARCHAR(255) | Profile picture URL |
| DateOfBirth  | DATE          | Nullable |
| Address      | VARCHAR(200)  | Nullable |
| PhoneNumber  | VARCHAR(15)   | Nullable |

### `CVs`
| Column       | Type         | Description |
|-------------|-------------|-------------|
| Id          | INT (PK)     | Unique CV ID |
| UserId      | VARCHAR(450) | FK to `ApplicationUsers` |
| FirstName   | VARCHAR(100) | First name |
| LastName    | VARCHAR(100) | Last name |
| Email       | VARCHAR(255) | Email |
| PhoneNumber | VARCHAR(20)  | Contact number |
| Address     | VARCHAR(255) | Nullable |
| Summary     | TEXT         | Professional summary |
| Skills      | TEXT         | Skills section |
| Hobbies     | TEXT         | Nullable |

### `WorkExperiences`
| Column         | Type         | Description |
|---------------|-------------|-------------|
| Id            | INT (PK)     | Unique ID |
| CVId         | INT (FK)     | FK to `CVs` |
| JobTitle      | VARCHAR(255) | Job title |
| Company       | VARCHAR(255) | Company name |
| StartDate     | DATE         | Start date |
| EndDate       | DATE (NULL)  | Nullable |
| Responsibilities | TEXT     | Nullable |
| Achievements  | TEXT         | Nullable |

### `Educations`
| Column       | Type         | Description |
|-------------|-------------|-------------|
| Id          | INT (PK)     | Unique ID |
| CVId       | INT (FK)     | FK to `CVs` |
| Degree      | VARCHAR(255) | Degree title |
| Institution | VARCHAR(255) | Institution name |
| GraduationYear | INT       | Graduation year |

### `Certifications`
| Column            | Type         | Description |
|------------------|-------------|-------------|
| Id              | INT (PK)     | Unique ID |
| CVId           | INT (FK)     | FK to `CVs` |
| CertificationName | VARCHAR(255) | Certification name |
| IssuedBy        | VARCHAR(255) | Issuing organization |
| IssueDate       | DATE         | Nullable |

## AI Implementation (ML.NET in ASP.NET Core)

- **AI-powered CV Scoring & Improvement Suggestions**:
  - ML.NET models will analyze CV content for clarity, structure, and ATS optimization.
  - Keyword optimization based on job descriptions.
- **Real-time ATS Compatibility Analysis**:
  - AI will analyze CV structure for ATS compliance.
  - Keyword density and readability checks.

## Implementation Plan

### **Phase 1: Setup Infrastructure**
1. Configure **Vercel** for frontend deployments.
2. Deploy **ASP.NET backend** to **Azure App Service**.
3. Set up **MySQL database** on **AWS RDS**.

### **Phase 2: Develop Core Features**
1. Implement **CV generation**, templates, and ATS analysis.
2. Integrate **ML.NET** for AI-powered recommendations.

### **Phase 3: CI/CD Automation**
1. Automate **backend deployments** via **GitHub Actions**.
2. Implement **database migrations** with **EF Core**.

### **Phase 4: Testing & Debugging**
1. Conduct **unit and integration testing**.
2. Optimize **ML.NET models** for accuracy.

## Milestones

| Milestone | Description |
|-----------|-------------|
| **M1**    | Infrastructure & database setup |
| **M2**    | Core CV generation features completed |
| **M3**    | AI-powered analysis integration |
| **M4**    | Final testing and optimization |

## Gathering Results

- Monitor **ATS compatibility improvements**.
- Track **AI-powered content suggestions and accuracy**.
- Evaluate **user engagement and CV completion rates**.
