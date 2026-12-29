# GitHub User Activity

A command-line application for retrieving and displaying
public GitHub user activity, developed using TypeScript
as part of the Roadmap.sh backend learning path.

**Original assignment:**
[GitHub User Activity](https://roadmap.sh/projects/github-user-activity)

## Features

- Retrieve public GitHub user activity by username.
- Fetch event data using the GitHub REST API.
- Process and format different event types.
- Group events by type and repository.
- Display activity summaries in the terminal.
- Provide command-line argument parsing and help output.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| TypeScript | Application development |
| Node.js | JavaScript runtime |
| Commander.js | Command-line interface |
| Fetch API | HTTP requests |
| GitHub REST API | Public activity data |
| npm | Dependency management |

## Prerequisites

- Node.js 18 or later
- npm
- Internet connection

## Installation

Install the original locked dependencies:

```bash
npm ci
```

## Build

Compile the TypeScript source code:

```bash
npm run build
```

Compiled JavaScript files are generated in the `bin/`
directory and excluded from version control.

## Usage

Run the compiled application directly:

```bash
node bin/index.js <username>
```

Display command-line help:

```bash
node bin/index.js --help
```

Alternatively, run the TypeScript implementation without
creating a production build:

```bash
npm run dev -- <username>
```

## Global Installation

The original project includes an npm script for building
and installing the CLI globally:

```bash
npm run release
```

Once installed, the application can be executed using:

```bash
github-activity <username>
github-activity --help
```

## Project Structure

```text
src/
  index.ts                 CLI and activity processing
  utils/
    dataTypePrint.ts       Event classification

package.json               Scripts and dependencies
package-lock.json          Locked dependencies
tsconfig.json              TypeScript configuration
```

## Known Limitations

- Only a subset of GitHub events is processed.
- Event selection does not reliably return the newest
  ten events.
- Some event types are not classified correctly.
- Push event counts are displayed as commit counts.
- API authentication and pagination are not implemented.
- Unauthenticated API rate limits apply.
- No automated test suite is included.

## Project Status

This project was developed as a learning exercise and
recovered from the historical backend monorepo.

The original implementation and Git history are retained.
Generated build files are excluded from version control.

The project is archived and is no longer actively maintained.

## License

This project is licensed under the [ISC License](LICENSE).

## Author

Patrik Bajzík

- [GitHub](https://github.com/patrik-bajzik)
- [Website](https://www.patrikbajzik.sk/)
