# Git and File System Simulator

A C++ project that simulates a file system and the core operations of Git in an educational environment.

The goal of this project is to understand how file systems and version control systems work internally by implementing their main concepts and operations.

## Project Overview

The project is developed in C++ and is organized into four development phases:

### Phase 1 — File System and Basic Git Operations

Implement an in-memory file system and the basic Git workflow.

**File system features:**
- Create and manage files and directories.
- Navigate through directories.
- Support relative and absolute paths.
- Read, write, append, list, and remove files.
- Provide basic shell commands.

**Git features:**
- Initialize a repository.
- Configure user information.
- Track files using a staging area.
- Create commits.
- Display repository status.
- View commit history.

### Phase 2 — Branching and Merging

Implement the main operations required for working with multiple development branches.

- Create and manage branches.
- Switch between branches.
- Compare file changes using `diff`.
- Merge branches.
- Detect and handle merge conflicts.

### Phase 3 — Remote Repository and Collaboration

Extend the simulator with remote repository and collaboration features.

- Clone repositories.
- Push and pull changes.
- Manage remote repositories and permissions.
- Create and manage issues.
- Implement pull request workflows.

### Phase 4 — Persistence and Graphical User Interface

Extend the project with persistent data storage and a graphical interface.

- Implement data persistence.
- Develop a graphical user interface using Qt.

## Technologies and Development Environment

- **Programming Language:** C++
- **Language Standard:** C++11
- **Compiler:** GCC 14.2.0
- **Development Environment:** MSYS2 UCRT64
- **GUI Framework (Phase 4):** Qt

## Project Constraints

The implementation must follow the project specification.

- Phases 1 and 2 must operate entirely in memory.
- The simulator must not use a real Git repository or actual Git operations to implement its simulated behavior.
- Do not use `.git` directories, `fstream`, or persistent snapshot files in the implementation of Phases 1 and 2.
- Do not use the C++ `<filesystem>` library.
- Use only the libraries permitted by the project specification.
- Compiled files and build artifacts must not be committed to the repository.

## Planned Project Structure

```text
Git-and-Simulator/
│
├── include/
│   ├── File.h
│   ├── Directory.h
│   ├── FileSystem.h
│   ├── FileSnapshot.h
│   ├── Commit.h
│   ├── Branch.h
│   ├── Repository.h
│   └── CommandParser.h
│
├── src/
│   ├── File.cpp
│   ├── Directory.cpp
│   ├── FileSystem.cpp
│   ├── Commit.cpp
│   ├── Branch.cpp
│   ├── Repository.cpp
│   ├── CommandParser.cpp
│   ├── ShellCommands.cpp
│   └── GitCommands.cpp
│
├── tests/
│
├── .gitignore
├── LICENSE
└── README.md
```

*This is the planned structure and may be extended as development progresses.*

## Team Workflow

Development is organized around a shared `main` branch and separate task branches.

- `main`: shared project structure, interfaces, and integrated code.
- `matin/filesystem`: file system and shell command implementation.
- `<teammate>/git-core`: Git core and repository implementation.

Both development branches must be created directly from `main`. Neither task branch should be created from the other.

Completed and tested changes will be integrated into `main`.

Each contributor must use their own GitHub account when committing and pushing their work.

## Commit Message Convention

All commits should follow this format:

```text
type(scope): description
```

Supported types:

- `feat`: Add a new feature.
- `fix`: Fix a bug.
- `refactor`: Refactor existing code.
- `docs`: Add or update documentation.
- `test`: Add or update tests.
- `style`: Make formatting changes.
- `chore`: Perform maintenance tasks.
- `perf`: Improve performance.
- `build`: Modify build-related files.

Commit messages should be clear, concise, and written in English. Each commit should represent one logical change.

## Testing

Each component should be tested independently before integration.

Integration tests will be used to verify that the file system, repository, and command parser work together correctly.

Tests should be run using the required C++11 development environment.

## Development Status

**Status:** In Development

The project is being implemented phase by phase. Features will be marked as completed after implementation, testing, and integration.

## License

See the [LICENSE](LICENSE) file for license information.
