# Contributing Guidelines

Thank you for considering contributing to this project! We welcome contributions of all kinds, whether it's bug reports, feature enhancements, documentation improvements, or code contributions.

## Getting Started

1. **Fork the repository**
   Click the "Fork" button at the top right of the repository page to create your own copy.

2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/repo-name.git
   cd repo-name
   ```

3. **Create a new branch**
   ```bash
   git checkout -b <branch-name>
   ```
   Use a descriptive name, e.g., `fix/typo-readme` or `feature/add-new-generator`.

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Run the test suite**
   ```bash
   pytest
   ```
   Ensure all tests pass before making changes.

## Code Style

- Follow the existing code style (PEP 8 for Python).
- Use descriptive variable and function names.
- Add type hints where appropriate.
- Keep lines under 100 characters when possible.
- Run `black` and `flake8` to format and lint your code before committing.

## Making Changes

- **Bug fixes**: Include a clear description of the bug and a minimal test case that reproduces it (if applicable).
- **New features**: Provide a detailed description, update documentation, and add tests covering the new functionality.
- **Documentation**: Update `README.md` or other docs as needed. No code changes are required for documentation‑only PRs.

## Commits

- Write clear, concise commit messages.
- Use the present tense (e.g., "Add feature X" instead of "Added feature X").
- Reference related issues using `#<issue-number>`.

## Pull Request Process

1. Push your branch to your fork:
   ```bash
   git push origin <branch-name>
   ```
2. Open a Pull Request (PR) against the `main` branch of the upstream repository.
3. Fill out the PR template, describing the changes and why they are needed.
4. Ensure that the CI checks pass.
5. Respond to any review comments and make any required changes.

## Reporting Issues

- Use the GitHub Issues tab to report bugs or suggest enhancements.
- Provide a clear title, description, steps to reproduce (for bugs), and any relevant logs or screenshots.

## Code of Conduct

Please note that this project adheres to a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## Thank You!

Your contributions make this project better for everyone. Thank you for your time and effort!
