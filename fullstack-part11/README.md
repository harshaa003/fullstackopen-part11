
# Full Stack Open CI/CD

This repository is used for the CI/CD module of the Full Stack Open course.

The repository contains the Pokedex application and the CI/CD exercises completed in Part 11 of the Full Stack Open course.

## Live Pokedex Application

The application is deployed on Render and can be accessed here:

https://anet-pokedex.onrender.com

## Repository

GitHub repository:

https://github.com/AnetByju456/fullstack-part11

## Related Repository

The Phonebook application used for Exercises 21 and 22 is available in a separate repository:

https://github.com/AnetByju456/Phonebook-fullstack

## Commands

Start by running:

```bash
npm install

```

Available commands:

* `npm start` – Run the webpack development server.
* `npm test` – Run the Jest test suite.
* `npm run test:e2e` – Run the Playwright end-to-end tests.
* `npm run eslint` – Run ESLint.
* `npm run build` – Create a production build.
* `npm run start-prod` – Serve the production build.

## Testing

Exercise 13: Testing pull request workflow.

The project uses automated testing and code quality checks as part of the CI/CD pipeline.

The following checks are performed:

* ESLint
* Jest tests
* Production build
* Playwright end-to-end tests

## GitHub Actions

The GitHub Actions workflows are located in:

`.github/workflows/`

The workflows include:

* CI/CD pipeline
* Testing and linting
* Deployment
* Release tagging
* Success and failure notifications
* Periodic health checks

## Periodic Health Check

Exercise 20 implements a periodic health check for the deployed Pokedex application.

The workflow is located at:

`.github/workflows/period.yml`

It performs an HTTP health check against the deployed application and can also be triggered manually using `workflow_dispatch`.

The deployed Pokedex application being checked is:

https://anet-pokedex.onrender.com

## Exercises 1–20

Exercises 1–20 of Part 11 are completed in this repository.

The exercises cover topics including:

* GitHub Actions
* Continuous Integration
* Continuous Deployment
* Automated testing
* ESLint
* Jest
* Playwright
* Deployment
* GitHub Actions workflow dependencies
* Release tagging
* Success and failure notifications
* Periodic health checks
* Pull request workflows
* Repository protection

## Exercise 21

Exercise 21 uses a separate Phonebook application repository.

The Phonebook application was originally developed during Parts 2 and 3 of Full Stack Open and was reorganized into a separate repository for the CI/CD exercise.

Phonebook repository:

https://github.com/AnetByju456/Phonebook-fullstack

## Exercise 22

Exercise 22 continues using the Phonebook repository.

The main branch of the Phonebook repository was protected and pull request review was required before merging changes.

Phonebook repository:

https://github.com/AnetByju456/Phonebook-fullstack

## Full Stack Open

This work is part of the Full Stack Open course by the University of Helsinki.

Course:

https://fullstackopen.com/

Original Full Stack Open repository:

https://github.com/AnetByju456/fullstackopen

## Related Applications

### Pokedex

Deployed application:

https://anet-pokedex.onrender.com

Repository:

https://github.com/AnetByju456/fullstack-part11

### Phonebook

Repository:

https://github.com/AnetByju456/Phonebook-fullstack

