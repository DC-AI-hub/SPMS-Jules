# SPMS (Smart Process Management System)

## Project Overview
The SPMS application is a full-stack web application designed to manage student projects and organizations. The system currently focuses on implementing OAuth2 authentication to replace password-based login, providing a more secure and seamless authentication experience.

## Key Features
- **Secure Authentication**: OAuth2 login via external identity providers
- **Role-Based Access Control**: Granular permissions based on user roles
- **Project Management**: Comprehensive student project tracking
- **Organization Management**: Department and division structure management

## Technology Stack

### Backend
- **Framework**: Spring Boot 3.x
- **Security**: Spring Security with OAuth2 Client
- **Persistence**: Spring Data JPA
- **Build System**: Maven
- **Java Version**: 17+

### Frontend
- **Framework**: React 18
- **Styling**: Tailwind CSS
- **Build System**: Vite
- **Package Manager**: npm
- **Node.js Version**: 18+

## Project Structure

### Backend (`/backend`)
Please refer to [Project Berif](backend/ProjectBerif.md) for more details.


### Frontend (`/frontend`)
```
src/
├── api/            # Backend service communication
├── assets/         # Static files and images
├── components/     # Reusable UI components
├── i18n/           # Internationalization support
├── layouts/        # Page layout components
├── pages/          # Application views
└── theme/          # Theme configuration
```

# SPMS-Jules
