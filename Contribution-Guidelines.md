We appreciate your interest in contributing to the Wallet System Project! Follow the guidelines below to ensure a smooth contribution process.

## Reporting Bugs and Issues

If you encounter any bugs or issues, please refer to our [Issue and Bug Reporting Guidelines](issue-and-bug-reporting-guidelines).

## Code Contribution Process

1. **Fork the Repository**: Fork the project repository to your GitHub account.
2. **Create a Feature Branch**: Create a new branch for your feature or bug fix.
   ```bash
   git checkout -b feature/new-feature
   ```
3. **Write Clean Code**: Ensure your code follows the project’s coding standards and is well-documented.
4. **Run Tests**: Run the test suite to ensure your changes don’t break the code.
   ```bash
   npm test
   ```
5. **Submit a Pull Request**: Once your code is ready, Open a pull request from your fork to the `main` branch of the original repository. Use this format/example below:
 ```markdown
  ### What has Changed?
  A new checkbox in login page...
  
  ### Why the Change?
  To accomodate "forget password"...
  
  ### How Was the Change Tested?
  All unit tests for the project passed...

  ### Where was the change documented?
  changes in this code is documented here: docs/api.md
```

### Coding Standards
- Use meaningful commit messages. Ensure functions, classes, or modules are documented inline (using comments or documentation blocks). Also mention the feature the changes is for
- Follow the project's code style, such as spacing, indentation, and variable naming conventions. We use **ESLint** for linting and **Prettier** for formatting
- Ensure that unit test is written for new features or changes. All new features and bug fixes must include tests. We use **Jest** for unit tests. 
- Ensure that new features or changes are well-documented in both the code and project documentation.

### How to Document Changes
Any changes or new features should be accompanied by appropriate documentation updates. The documentation guideline is as follows;

- docs/features.md - Explains newly added features.
- docs/api.md - Detailed API documentation.
- docs/configuration.md - Advanced configuration options
- CHANGELOG.md - This is where you list changes, bug fixes, new features, and updates. This file would include entries for new features with links to more detailed documentation in the docs/folder. Find example entry below:
    ```markdown
        ### [v1.2.0] - 2024-09-12: Added
        - New Feature: Added Ability to manage multiple currencies in wallets. [See docs/features.md](./docs/features.md) [Your Name]
        OR
        - Changes: Added new field to support dollar currency in 'multiple currencies' feature. [See docs/features.md](./docs/features.md) [Your Name]
        OR
        - Bug Fixes: Fix the dollar sign bug for the 'multiple currencies' feature. [See docs/features.md](./docs/api.md) [Your Name]
