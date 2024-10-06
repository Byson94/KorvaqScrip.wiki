# Contributing to KorvaqScrip

Thank you for considering contributing to KorvaqScrip! Your contributions are what make this project great. This guide outlines the steps to help you get started with contributing effectively.

## Table of Contents
- [Getting Started](#getting-started)
- [Reporting Issues](#reporting-issues)
- [Making Changes](#making-changes)
- [Submitting a Pull Request](#submitting-a-pull-request)
- [Coding Standards](#coding-standards)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Getting Started

1. **Fork the Repository**  
   Click the "Fork" button in the upper right corner of the repository page to create your own copy of the project. This allows you to freely make changes without affecting the original project.

2. **Clone Your Fork (optional)**  
   You can work directly in GitHub's web interface, or if you prefer to work locally, clone your forked repository to your local machine using:
   ```bash
   git clone https://github.com/Byson94/korvaqscrip.git
   ```
   If you choose to clone, ensure you have Git installed on your device.

3. **Set Upstream Remote**  
   If you cloned the repository, set an upstream remote to keep your fork updated with the original repository. This is important to ensure you are working with the latest code (can skip if you want but this is recommended):
   ```bash
   git remote add upstream https://github.com/Byson94/korvaqscrip.git
   ```

4. **Using GitHub Directly**  
   If you prefer not to use Git, you can make changes directly on GitHub:
   - Navigate to the file you want to edit in your forked repository.
   - Click on the pencil icon to edit the file.
   - Make your changes in the text editor.
   - Scroll down to the "Commit changes" section, add a commit message, and choose whether to commit directly to the `main` branch or create a new branch for your changes.
   - Click "Commit changes" to save your modifications.

## Reporting Issues

If you find a bug or have a feature request, please open an issue. When submitting an issue, include the following:
- A clear and descriptive title.
- Detailed description of the problem or feature, including the reasoning behind it.
- Steps to reproduce the bug, if applicable.
- Any error messages you encountered.
- Screenshots or logs to help illustrate the issue.

## Making Changes

1. **Create a New Branch**  
   Before making changes, create a new branch from the `main` branch (or the appropriate base branch):
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Your Changes**  
   Implement your changes locally. Ensure your code follows the project’s coding standards. It’s a good practice to write tests for any new features or bug fixes.

3. **Run Tests**  
   If the project includes tests, run them to ensure your changes don’t break anything. This ensures the integrity of the project remains intact.

## Submitting a Pull Request

1. **Push Your Changes**  
   Once you are satisfied with your changes, push your changes to your forked repository:
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Open a Pull Request**  
   Go to the original repository and click the "Pull Requests" tab. Then click "New Pull Request." Select your branch from the dropdown and provide a clear description of your changes, including any relevant context or reasoning for your modifications.

3. **Review Process**  
   Once submitted, your pull request will be reviewed by the project maintainers. They may ask for changes or clarifications before merging your contribution into the main project. Be prepared to respond to feedback and iterate on your changes.

## Coding Standards

- Follow the coding conventions used in the project. This may include naming conventions, file structure, and formatting guidelines.
- Write clear, descriptive commit messages that explain the purpose of your changes.
- Include comments in your code where necessary to explain complex logic or important details.

## License

By contributing, you agree that your contributions will be licensed under the [LICENSE NAME] License. Please see the LICENSE file for details on how your contributions will be used.

## Acknowledgements

Thank you for your interest in contributing to KorvaqScrip! We appreciate your help in making this project better. If you have any questions, feel free to ask in the project's issue tracker or reach out to the maintainers directly.
