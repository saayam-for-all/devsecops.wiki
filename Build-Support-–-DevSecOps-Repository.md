This page documents the current build support setup and the status of relevant branches for the devsecops repository.

CI/CD Build Support
The repository is configured with GitHub Actions for continuous integration and deployment. Workflow files are located in the .github/workflows/ directory. One of the workflows includes integration with SonarQube for static code analysis.

Recent workflow runs were triggered using the sonarqube-test branch. However, both runs failed due to startup errors. Although the workflows are present, the CI/CD pipeline may require additional debugging to function correctly.

Branch Overview:

main – Exists
This is the default and primary branch of the repository.

dev – Not present
Recommended to create this branch for active development work.

test – Not present
A dedicated testing branch is currently missing. Creating one would help with better CI/CD isolation.

qa – Not present
This branch is also not available. It may be created if needed for quality assurance or staging workflows.

sonarqube-test – Exists
This branch was used to run the GitHub Actions workflows, but it does not follow standard naming conventions. It is recommended to align this with the established branch structure if applicable.

Notes:

While CI/CD support is technically in place, the branch structure does not currently follow the standard convention across repositories. It is recommended to create and maintain consistent branches such as dev, test, and qa to align with project standards and enable smoother automation and collaboration.
