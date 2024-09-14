### Overview

This repository uses **Semantic Versioning** and **Semantic Release** to automate the versioning, changelog generation, and release processes. To contribute effectively, it is important to follow certain commit message conventions and understand how new versions are determined.

### Table of Contents

1. [Setting Up Your Environment](#setting-up-your-environment)
2. [Commit Message Guidelines](#commit-message-guidelines)
3. [Creating Pull Requests](#creating-pull-requests)
4. [Versioning and Releases](#versioning-and-releases)
   - [Patch Version (x.x.1)](#patch-version-xx1)
   - [Minor Version (x.1.x)](#minor-version-x1x)
   - [Major Version (1.x.x)](#major-version-1xx)
5. [How to Contribute](#how-to-contribute)
6. [FAQs](#faqs)

### Setting Up Your Environment

Before you start contributing, make sure your development environment is properly set up:

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Juanipis/dance_club_comuna_8
   cd your-repo
   ```

2. **Install Dependencies:**
   Ensure you have all the necessary dependencies installed:
   ```bash
   npm install
   flutter pub get
   ```

3. **Check Node.js Version:**
   Make sure you are using Node.js version 18 or higher to avoid compatibility issues.
   ```bash
   node -v
   ```

### Commit Message Guidelines

To maintain a clean and readable commit history, we follow **Conventional Commits**. This format allows us to automate versioning and changelog generation using `semantic-release`.

**Format:**
```
<type>(<scope>): <subject>
```

- **`type`**: The type of change being made (e.g., `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`).
- **`scope`**: A noun describing what part of the code is affected (optional).
- **`subject`**: A brief description of the change (in the imperative mood).

#### Common Commit Types

- **feat**: A new feature.
  - Example: `feat(auth): add OAuth support`
- **fix**: A bug fix.
  - Example: `fix(api): correct user profile update logic`
- **docs**: Documentation only changes.
  - Example: `docs(readme): update installation instructions`
- **style**: Code style changes (e.g., formatting, missing semi-colons).
  - Example: `style(lint): apply new ESLint rules`
- **refactor**: A code change that neither fixes a bug nor adds a feature.
  - Example: `refactor(auth): simplify login function`
- **test**: Adding or updating tests.
  - Example: `test(profile): add tests for user profile updates`
- **chore**: Changes to the build process or auxiliary tools and libraries.
  - Example: `chore(deps): update dependency axios to v0.21.1`

#### Notes for Commit Messages

- **Use the imperative mood** ("add", not "added" or "adds").
- **Be concise but descriptive**.
- **Avoid messages like** "Fixed stuff" or "Changed code".

### Creating Pull Requests

1. **Branch Naming Convention:**
   - Use descriptive names, such as `feat/add-login-functionality` or `fix/issue-42`.
   
2. **Creating a Pull Request (PR):**
   - Ensure your branch is up to date with the `main` branch:
     ```bash
     git checkout main
     git pull origin main
     git checkout your-branch
     git rebase main
     ```
   - Push your branch:
     ```bash
     git push origin your-branch
     ```
   - Open a pull request against the `main` branch on GitHub.
   
3. **PR Title and Description:**
   - Follow the commit message format for the PR title.
   - Include a detailed description of what the PR does, steps to test, and any relevant issues it closes (e.g., `Closes #42`).

### Versioning and Releases

We use **Semantic Versioning** (`MAJOR.MINOR.PATCH`) to manage releases. Here is how new versions are determined:

#### Patch Version (x.x.1)

For bug fixes that do not change any APIs or functionality. Use the `fix` commit type to trigger a patch release.

- **Example Commit:** `fix(ui): resolve button alignment issue on mobile`

#### Minor Version (x.1.x)

For backward-compatible new features or improvements. Use the `feat` commit type to trigger a minor release.

- **Example Commit:** `feat(profile): add user profile picture upload feature`

#### Major Version (1.x.x)

For changes that break backward compatibility or introduce significant new features. Include `BREAKING CHANGE` in the commit body to trigger a major release.

- **Example Commit:**
  ```plaintext
  feat(api): migrate authentication to OAuth 2.0
  
  BREAKING CHANGE: The authentication process now requires OAuth tokens, breaking compatibility with previous login methods.
  ```

### How to Contribute

1. **Fork the Repository:**
   - Fork the repo and clone your forked version.

2. **Create a Feature Branch:**
   - Create a new branch for your changes.

3. **Make Changes and Commit:**
   - Follow the [Commit Message Guidelines](#commit-message-guidelines).

4. **Push Changes and Create a Pull Request:**
   - Push your changes to your fork and submit a PR against the `main` branch.

5. **Address Feedback:**
   - Work with reviewers to make any necessary changes.

### FAQs

- **Q: What happens when a PR is merged?**
  - Upon merging a PR, GitHub Actions runs automated jobs to analyze, build, deploy, and create a release if necessary.

- **Q: How do I know if my commit will trigger a release?**
  - Review the [Commit Message Guidelines](#commit-message-guidelines) to understand how `semantic-release` interprets different commit types.

- **Q: What if I need to make a hotfix after a release?**
  - Use a `fix` commit type on a branch from the latest `main` and follow the normal PR process.

### Conclusion

By following this guide, you ensure a clean and maintainable codebase and streamline the release process. We appreciate your contributions and are excited to collaborate with you!

---

This guide should be added to the **Wiki** section of your GitHub repository to provide clear and concise instructions for all contributors.