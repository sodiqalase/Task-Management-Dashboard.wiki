# Introduction

This repository is a monorepo containing Next.js applications and shared packages. It is structured to facilitate scalability, maintainability, and code reuse across the applications.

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

This multi-platform dashboard is specifically designed to support the admin operations of Katsu Agency Banking, Katsu Microfinance Bank, Trace, and Sabi, providing the following functionalities:

- Login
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