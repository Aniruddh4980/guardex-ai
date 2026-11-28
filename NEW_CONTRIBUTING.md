# Contribution Guidelines

Thank you for considering contributing to Guardex! These guidelines will help you get started, ensure a smooth review process, and maintain the quality and consistency of the project.

## 1. Where to Start
- **Documentation**: If you notice missing or unclear documentation, feel free to open a PR to improve it.
- **Bug Fixes**: Look at the open issues or the `bug_report.md` template. Small, well‑tested changes are highly appreciated.
- **Feature Requests**: If you have a new feature idea, open a feature request first. This allows discussion before work begins.

## 2. Code of Conduct
We follow the [Code of Conduct](CODE_OF_CONDUCT.md). Please read it and adhere to the guidelines in all interactions.

## 3. Branching & Pull Requests
- Create a new branch for each feature or bug fix: `git checkout -b <feature-branch>`.
- Keep branches small and focused; one logical change per PR.
- Follow the naming convention: `feature/<short-description>` or `bugfix/<short-description>`.
- When you open a PR, use the provided PR template located at `.github/PULL_REQUEST_TEMPLATE.md`.

## 4. Commit Messages
- Use the imperative mood: "Add support for X", "Fix bug Y".
- Keep the first line < 72 characters.
- Provide a detailed body if necessary.

## 5. Testing
- Add or update tests in the `tests/` directory.
- Run the test suite locally: `pytest`.
- Ensure all tests pass before submitting.

## 6. Documentation
- If you add new functionality, update the relevant docs in `docs/`.
- Ensure Markdown files render correctly by running `mkdocs build`.

## 7. Style & Linting
- The project uses `black` for formatting and `flake8` for linting.
- Run `black .` and `flake8 .` locally.

## 8. Code Reviews
- Reviewers will provide feedback; iterate on the PR until it meets the standards.
- Feel free to ask questions in the PR comments.

## 9. Licensing
- All contributions are licensed under the same terms as the project (Apache‑2.0). By submitting a PR, you agree that your contribution can be used under these terms.

## 10. Getting Help
- For questions, open an issue or join the community chat (link in README).
- We are happy to guide you through the process.

Happy coding!
