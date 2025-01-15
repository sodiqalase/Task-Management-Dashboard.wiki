## Getting Started

To get a local copy up and running, please follow these simple steps.

## Prerequisites

Here is what you need to be able to run Katsu-web-mono

- [Node.js (Version: >=18.x)](http://nodejs.org)
- [pnpm](https://pnpm.io/) version 9.x.x or higher


## Development

### Setup

1. Clone the repository

   ```sh
   git clone https://github.com/spacesio-org/Katsu-web-mono.git
   ```
2. Go to the project folder

   ```sh
   cd Katsu-web-mono
   ```

3. Install the dependencies in the root of the repo.

   ```sh
   pnpm install # install dependencies
   ```

## Running Applications individually

You can run any of the application individually by following these simple steps:

1. Go to the application folder

   ```sh
   cd apps/agency-banking
   ```
   or

    ```sh
  cd apps/agency-banking
   ```
as the case may be.


2. Set up your `.env` file

   - Duplicate `.env.example` to `.env`
   - Use `openssl rand -base64 32` to generate a key and add it under `NEXTAUTH_SECRET` in the `.env` file.
   - Use `openssl rand -base64 32` to generate a key and add it under `CALENDSO_ENCRYPTION_KEY` in the `.env` file.








4. Set up your `.env` file

   - Duplicate `.env.example` to `.env`
   - Use `openssl rand -base64 32` to generate a key and add it under `NEXTAUTH_SECRET` in the `.env` file.
   - Use `openssl rand -base64 32` to generate a key and add it under `CALENDSO_ENCRYPTION_KEY` in the `.env` file.

