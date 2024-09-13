All changes or new features should be accompanied by appropriate documentation updates. This helps maintainers and contributors understand the evolution of the project and keeps the documentation aligned with the code.

## When to Update Documentation

1. **New Features**: If you add a new feature, update the relevant sections (e.g., architecture, installation steps, API docs).
2. **Bug Fixes**: Document the nature of the bug, how it was fixed, and any impact on users.
3. **Code Refactoring**: If you refactor code, ensure that the architectural or usage guides reflect these changes.

Update the `README.md` and relevant Wiki pages whenever making significant contributions.

---

#### The documentation guideline is as follows;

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

To help you write a proper Markdown(.md) format/syntax, use [readme.so](https://readme.so/)