# Troubleshooting

This page contains solutions for common Mouse Saver problems.

## Mouse Position Is Not Correct

If the cursor does not return to the expected position, check:

- Screen resolution
- Display scaling
- Monitor arrangement
- Primary monitor
- Whether the display configuration changed between recordings

Try using the same display configuration that was active when the position was saved.

## Mouse Saver Does Not Start

Check that:

1. The application was installed correctly.
2. Your Linux distribution is supported.
3. Required dependencies are installed.
4. You are using a compatible version.

If the problem continues, create a GitHub Issue with:

- Operating system
- Distribution and version
- Mouse Saver version
- Desktop environment
- Steps to reproduce the problem
- Relevant error messages

## `.deb` Installation Fails

If installation fails with missing dependencies, try:

```bash
sudo apt install -f