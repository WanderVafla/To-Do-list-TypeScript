# Web todo template

## Prerequisites

- [Node.js](https://nodejs.org) version 24. **Use [fnm](https://github.com/Schniz/fnm?tab=readme-ov-file#installation) to get the latest version**
- [Pnpm](https://pnpm.io/installation#on-posix-systems) version 10. **Use pnpm official script for posix systems**

## Setup

1. Fork and clone this repository.
2. From your CLI, move to the project repository with `cd`.
3. Install the dependencies with `pnpm i`.

That's all ! You are ready to go.

## How to develop with this template ?

This template is based on [vite](https://vite.dev/), with some additional
tooling. Here are the most important things :

- Use `pnpm dev` command to launch the development server on [localhost:5173](http://localhost:5173/).
- Use `pnpm check-types` to launch the [TypeScript](https://www.typescriptlang.org/) type checker. This will verify the project type correctness.
- Use `pnpm format` to format all project files correctly.
- Use `pnpm lint` to run the [biome](https://biomejs.dev/) linter, and catch some errors statically.

These commands allow you to create good quality commits. Don't forget to lint and format before your commits.

## Continuous integration

This repo includes three [GitHub actions](https://docs.github.com/en/actions) :

- One to automatically deploy the project to GitHub pages. This workflow executes on each commit in the main branch. **You must update the `base` field in the [vite.config.ts](./vite.config.ts) file to your repository name for this to work !!! And activate GitHub pages source to `GitHub Actions` in your repository settings**.
- One to check the code formatting, linting and types, this one executes on pull requests.

## Features

### Task Management

- **Create & Delete:** Add new tasks, remove individual items, or clear the entire list with a single action.

- **Due Dates:** Assign specific deadlines to tasks to track completion timelines.

- **Dynamic Priority Coloring:** Task status is visually indicated based on the proximity of the due date:

    | Time Remaining | StatusVisual | Indicator |
    | --- | --- | --- |
    | Less than 1 day | Critical | Red |
    | 1 - 2 days | High | Orange |
    | 2 - 4 days | Medium | Yellow |
    | More than 4 days | Low | Green |

### Categorization System

- **Custom Categories:** Create unique categories with customizable names and colors.

- **Dynamic UI Feedback:**
  - Tasks display a border color matching their assigned category.

  - **Multi-Category Support:** If a task is associated with multiple categories, the border renders as a color gradient of all associated category colors.

- **Category Management:** Modify existing category names and colors at any time; changes propagate across all associated tasks.

### Data Persistence & Integration

- **[REST API](https://www.freecodecamp.org/news/learn-rest-apis-javascript-project/#heading-how-to-make-requests-with-rest-apis) Integration:** Full synchronization with a backend database.

- **[Persistent Storage](https://swagger.todos.in.jt-lab.ch/):** All tasks, categories, and their associations are saved and retrieved via API calls to ensure data consistency across sessions.
