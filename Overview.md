# Overview
This repository is a monorepo that contains Next.js applications and shared packages. It is structured to facilitate scalability, maintainability, and code reuse across the applications.

## Built With

- [Next.js](https://nextjs.org/)
- [Material UI](https://mui.com/material-ui/getting-started/)
- [Tailwind CSS](https://tailwindcss.com/)


## Applications

### Katsu Agency Banking 

This Next.js dashboard is designed for Katsu agents, offering the following functionalities:

- Agent Registration
- Agent Login
- Account Overview
- Transaction Management
- Account Settings

### Katsu Admin Backoffice 

This is a multi plaform Next.js dashboard designed for administrative operations of Katsu agency banking, Katsu Micro-finance bank, Trace and Sabi offering the following functionalities:

- Admin Login
- Analytics
- Transaction Management
- Customer/Agent Management
- Kyc Management
- Terminal Management (Specifically for Katsu Agency Banking)
- Notification Management
- Audit Log Management

## Shared Packages

- **ESLint Configuration**: Centralized and reusable ESLint configurations for consistent code quality across the application.
- **Tailwind Configuration**: Shared Tailwind CSS configurations for maintaining a uniform design system throughout the application.
- **TypeScript Configuration**: Reusable TypeScript configurations to standardize type definitions and project structure.
- **UI Components**: A library of reusable user interface components to streamline development and ensure design consistency.