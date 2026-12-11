# Food-Commerce-Platform

A Next.js marketplace application with product, customer, shopping cart and order workflows.

Based on [SouravGRoy/synergy-foods](https://github.com/SouravGRoy/synergy-foods). The original documentation is preserved in [README.original.md](README.original.md).

## Technology

Next.js, React, TypeScript, PostgreSQL, Drizzle, Clerk, Redis, Stripe and UploadThing.

## Getting started

Prerequisites include Node.js and npm. Some integrations require separate service accounts and credentials.

Run npm install, configure .env.local using the required keys in env.ts, then run npm run dev and open http://localhost:3000. The application requires configured external services.

## Project guide

The src/app directory contains web and API routes. Database migration files are in drizzle and migrations. The npm run db:mig command generates and applies migrations, so review and back up your database first. The original README documents API endpoints and is retained as README.original.md.

## Development and deployment

Review the scripts in package.json for the available development, build and maintenance commands. Configure environment variables on the deployment platform and keep secrets out of version control. Client-exposed environment variables should contain only values intended for browsers or mobile apps.

The repository is a copy of an existing project. Features and external integrations have not been independently validated in this copy. Test authentication, permissions, integrations and database changes in a separate development environment before production use.

## Attribution and license

Source: [SouravGRoy/synergy-foods](https://github.com/SouravGRoy/synergy-foods). No license file was identified in the source repository. Check the original project's permissions before reuse or redistribution.
