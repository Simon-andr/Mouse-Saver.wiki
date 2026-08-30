# Building Mouse Saver

This page explains how to build Mouse Saver for distribution.

## Linux `.deb`

Mouse Saver is distributed for Linux as a Debian package.

The build process may involve:

1. Preparing the Python environment.
2. Installing dependencies.
3. Preparing the application files.
4. Building the application.
5. Creating the `.deb` package.
6. Testing the package on a clean system.

## Testing a Package

Before publishing a release, the package should be tested on a supported Linux installation.

Test at least:

- Installation
- Application launch
- Cursor position saving
- Cursor position restoration
- Uninstallation

## Release Builds

Release builds should be associated with a specific version.