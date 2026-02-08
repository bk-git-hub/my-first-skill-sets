---
name: readme-generator
description: Generate a README.md for the project. Use when the project is near completion or when asked to create documentation. Triggers include "write readme", "create readme", "generate readme", or when finalizing a project for submission.
---

# README Generator

## Overview

Generate a clear, concise README.md that allows anyone to clone and run the project.

## Rules

- Read the project's actual file structure before writing
- Only document what exists, never speculate
- Keep setup instructions copy-pasteable
- Include every command needed from clone to running app

## Output: `README.md`

Place in project root.

```markdown
# [Project Title]

[1-2 sentence description of what this project does]

## Tech Stack

- **Framework:** [framework + version]
- **Language:** [language]
- **Styling:** [styling solution]
- **Key Libraries:** [only list non-obvious ones with purpose]

## Getting Started

### Prerequisites

- Node.js [version]+
- [any other requirements]

### Installation

\`\`\`bash
git clone [repo-url]
cd [project-name]
npm install
\`\`\`

### Development

\`\`\`bash
npm run dev
\`\`\`

Open [http://localhost:3000](http://localhost:3000)

### Production Build

\`\`\`bash
npm run build
npm start
\`\`\`

## Project Structure

\`\`\`
[actual tree output of project, only meaningful files]
\`\`\`

## Features

### [Feature 1 Name]
[what it does, endpoint if API, route if page]

### [Feature 2 Name]
[what it does, endpoint if API, route if page]

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| [method] | [path] | [what it does] |

## Documentation

- [docs/plan.md](docs/plan.md) — Development plan and requirements analysis
- [docs/decisions.md](docs/decisions.md) — Technical decision log
- [docs/agent-log.md](docs/agent-log.md) — AI agent interaction history
- [/changelog](/changelog) — Visual development timeline

## AI Tools Used

- **Claude:** Problem analysis, architecture planning
- **Cursor Composer:** Code generation and implementation
- All AI outputs were reviewed and approved by the developer. See `docs/agent-log.md` for full log.
```

## Rules

- Generate it in Korean
- Scan /app for all page.tsx and route.ts files to populate Features and API Endpoints
- Scan package.json for actual scripts and dependencies
- Do not include sections that have no content
- Do not add badges, license, or contributing sections unless asked
