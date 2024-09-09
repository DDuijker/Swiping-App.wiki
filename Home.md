# Project Wiki Home

Welcome to the **CineSwipe** wiki! This page provides essential information about how to manage the project, including guidelines for branching, code reviews, and collaboration.

## Table of Contents
1. [Project Overview](#project-overview)
2. [Branching Strategy](#branching-strategy)
3. [Code Review Process](#code-review-process)
4. [Collaboration and Workflow](#collaboration-and-workflow)
5. [Additional Resources](#additional-resources)

## Project Overview
A fun, interactive application that makes choosing a movie or series with friends, you partner or your family a breeze, by utilizing a swipe-mechanism. The goal is to come to a fast and efficient conclusion on what to watch based on each others preferences.

## Branching Strategy
To keep our project organized and ensure smooth collaboration, we use the following branching strategy:

1. **Main Branch:** 
   - The `main` branch contains the stable, production-ready code. 
   - All features and fixes are merged into `main` only after thorough testing and code review.

2. **Development Branch:**
   - The `develop` branch is used for integrating new features and bug fixes before they are merged into `main`.
   - Developers should branch off from `develop` for feature or bug branches.

3. **Feature Branches:**
   - **Naming:** Use descriptive names like `feature/short-description` (e.g., `feature/user-authentication`).
   - **Creation:** To create a new branch for a feature or bug fix, use the following commands:
     ```bash
     git checkout -b feature/short-description develop
     ```
   - **Merging:** Once the feature is complete and tested, merge it back into `develop` via a pull request.

4. **Hotfix Branches:**
   - **Naming:** Use names like `hotfix/issue-description` (e.g., `hotfix/fix-login-bug`).
   - **Creation:** Create a hotfix branch from `main` for urgent fixes.
     ```bash
     git checkout -b hotfix/issue-description main
     ```
   - **Merging:** Merge hotfixes into both `main` and `develop` to ensure the fix is included in future releases.

## Code Review Process
1. **Creating a Pull Request (PR):**
   - Create a pull request when you want to merge changes from your branch into `develop` or `main`.
   - Provide a clear description of the changes and link any relevant issues.

2. **Reviewing Code:**
   - Reviewers should check for code quality, adherence to project standards, and functionality.
   - Leave constructive feedback and request changes if necessary.

3. **Approval and Merging:**
   - Ensure that all reviewers approve the pull request before merging.
   - Use GitHub’s interface to merge the pull request into the target branch.

## Collaboration and Workflow
1. **Communication:**
   - Use GitHub issues and pull requests to communicate about changes and track progress.
   - Engage in discussions about code and project updates in the comments section of pull requests and issues.

2. **Testing:**
   - Run automated tests on your branches to ensure code quality before merging.
   - Add and update test cases as needed to cover new features and bug fixes.

3. **Documentation:**
   - Keep documentation up-to-date with any changes in functionality or structure.
   - Document major features and architectural decisions in the project’s wiki.

## Additional Resources
- [GitHub Documentation](https://docs.github.com/en)
- [Git Workflow Best Practices](https://www.atlassian.com/git/tutorials/comparing-workflows)
- [Code Review Checklist](https://github.com/google/code-review-checklist)
