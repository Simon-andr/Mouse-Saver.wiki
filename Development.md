# Development

This page explains how to set up a development environment for Mouse Saver.

## Requirements

The exact development requirements depend on the current version of the project.

For Linux development, you will generally need:

- Python
- Git
- The project's Python dependencies
- A graphical desktop environment

## Clone the Repository

Clone the repository:

```bash
git clone <repository-url>
cd mouse_app
```

## Virtual Environment

It is recommended to use a Python virtual environment.

Create one with:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Install the project's dependencies according to the repository configuration.

## Running the Application

Run the application using the project's normal development command.

Example:

```bash
python3 mouse_saver.py
```

The exact command may change as the project evolves.

## Development Workflow

A typical workflow is:

1. Create or select an issue.
2. Make the changes.
3. Test the application.
4. Commit the changes.
5. Push the branch.
6. Open a Pull Request.

## Code Quality

Before submitting changes:

- Test the affected functionality.
- Check for errors.
- Avoid unnecessary changes.
- Keep commits understandable.
- Update documentation when behavior changes.