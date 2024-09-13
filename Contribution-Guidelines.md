We appreciate your interest in contributing to the Wallet System Project! Follow the guidelines below to ensure a smooth contribution process.

## Reporting Bugs and Issues

If you encounter any bugs or issues, please refer to our [Issue and Bug Reporting Guidelines](issue-and-bug-reporting-guidelines).

## Code Contribution Process

1. **Fork the Repository**: Fork the project repository to your GitHub account.
2. **Create a Feature Branch**: Create a new branch for your feature or bug fix.
   ```bash
   git checkout -b feature/new-feature
   ```
3. **Write Clean Code**: Ensure your code follows the project’s coding standards, has appropriate unit testing, and is well-documented.
4. **Commit your changes**: There can only be one commit per pull request. Use 'git ammend' to make changes to your previous commits if need be:
   ```bash
   git commit -m "Add feature: your feature name"
   ```
5. **Run Tests**: Run the test suite to ensure your changes don’t break the code.
   ```bash
   npm test
   ```
6. **Submit a Pull Request**: Once your code is ready, Open a pull request from your fork to the `main` branch of the original repository. Use this format/example below:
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
Refer to our [How to Document Changes](how-to-document-changes) section for information on updating documentation when making changes or adding new features.
