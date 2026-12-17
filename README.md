# Angular Project

This project is an Angular application built with the [Angular CLI](https://github.com/angular/angular-cli).

## Prerequisites

Before you begin, make sure you have the following installed:

- [Node.js](https://nodejs.org/) (use an LTS version supported by your Angular version)
- [npm](https://www.npmjs.com/) (bundled with Node.js)
- [Angular CLI](https://angular.dev/tools/cli), installed globally:

```bash
npm install -g @angular/cli
```

## Installation

Clone the repository and install the dependencies:

```bash
npm install
```

## Development server

Start a local development server:

```bash
ng serve
```

Once the server is running, open your browser at `http://localhost:4200/`. The application automatically reloads whenever you modify any of the source files.

## Build

Compile the application for production:

```bash
ng build
```

Build artifacts are stored in the `dist/` directory. The production build optimizes the application for performance and speed.

To build with a specific configuration (for example, `staging`), use:

```bash
ng build --configuration staging
```

## Running tests

Run unit tests with [Karma](https://karma-runner.github.io):

```bash
ng test
```

Run end-to-end tests with your configured e2e tool:

```bash
ng e2e
```

## Further help

To get more help on the Angular CLI, use:

```bash
ng help
```

Or visit the [Angular CLI overview](https://angular.dev/tools/cli) and the [Angular documentation](https://angular.dev).

**hello-angular**
