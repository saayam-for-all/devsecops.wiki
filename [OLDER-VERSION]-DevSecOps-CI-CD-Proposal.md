### Following is the proposed flow for our CI/CD using Github Actions.
![saayam-pipelines drawio](https://github.com/user-attachments/assets/688c5a19-86ae-4fcf-87d4-4b10592f5447)


### Webapp Repo CI/CD Pipelines with 

We are using following CI/CD pipelines in our webapp repo to build our web application - which is where our main code for Saayam For All lives.

* When code is pushed to "test" branch of "webapp" repo, code gets built and pushed to netlify.app and changes are seen from [test-saayam.netlify.app](https://test-saayam.netlify.app/) site. To merge your changes into test branch, you DO NOT need any approvals. After pushing your code, you need to make sure the code in the test branch compiles well and you can see your changes properly from the test site.
* When code is pushed to "dev" branch of "webapp" repo, code gets built and pushed to netlify.app and changes are seen from [dev-saayam.netlify.app](https://dev-saayam.netlify.app/) site. To merge any changes to dev site, we need two code reviews and 90% code coverage. Once after merging your changes, you need to verify your changes from the dev site.
* When code is pushed to "main" branch of "webapp" repo, code gets built and pushed to netlify.app and changes are seen from [saayam.netlify.app](https://saayam.netlify.app/) site. Only team leads move the code from dev branch to main branch with a minimum of two approvals and 90% code coverage. After pushing the changes, you need to verify your changes from our main site.
* We do have one more domain for the code pushed to AWS S3. https://test.help-for-everyone.org/. You need to use this site to test the code that is moved to AWS S3 before moving to our production site. 
* Finally, the code will be moving to production in AWS S3. You need to test this using our production site - https://saayamforall.org/
* If you are creating a local branch, it should follow a specific naming convention: yourname_feature/bug detail_GitHubIssueNum


### Branching Strategy Diagram

<img width="803" height="583" alt="Branching_strategy_diagram drawio" src="https://github.com/user-attachments/assets/2f2eed67-1bfa-4f27-aea3-5f8d43c798e6" />

Now, on a repository level on GitHub for Java or Python based projects, this is the format in which deployment needs to take place. Our pipeline is designed to maintain a clear separation between environments while ensuring code quality, testing coverage, and stable deployments.

| **Environment** | **Branch / Platform** | **Deployment Target** | **Owner / Responsibility** |
|-----------------|----------------------|-----------------------|----------------------------|
| **Production** | `main` → AWS S3 | [saayamforall.org](https://saayamforall.org) | DevOps Team only |
| **Staging / QA** | `aws-s3-test` → AWS S3 | [test.help-for-everyone.org](https://test.help-for-everyone.org) | QA + DevOps |
| **Development** | `dev` → Netlify | [dev-saayam.netlify.app](https://dev-saayam.netlify.app) | Leads + DevOps |
| **Testing** | `test` → Netlify | [test-saayam.netlify.app](https://test-saayam.netlify.app) | Developers (no approvals required) |
| **Feature / Bug Branches** | `yourname_feature/bug-detail_GitHubIssueNum` | Local builds / PR validation | Individual Developers |

>  **Note:** Only team leads and DevOps members can promote code from `dev` → `main` once it meets approval and coverage requirements.

**Explanation of Flow:**
1. Developers create feature or bug branches from the Dev branch and use that base to develop feature/bug on a local-level saving progress on a Git branch titled 'yourname_feature/bug-detail_GitHubIssueNum' format.
2. After build is complete, the code is moved into dev or test after unit testing done by the developer on GitHub.
3. After local build and verification, code is merged into the test branch (no code reviews required).
4. Once validated in the test environment, changes are merged into the dev branch.
5. The dev branch requires two code reviews and a minimum 90% test coverage.
6. Upon approval, code is promoted to main branch — this is managed by leads and DevOps only.
7. Once stable, DevOps/QA/Exec team members promote the build from main → AWS S3 → Production. [The Main deployment environments]

** Automation and CI/CD Integration Proposal **

- Builds are automated via GitHub Actions.
- Testing workflows trigger on each push to test, dev, or main.
- SonarQube integration scans repositories for code quality metrics and vulnerabilities.
- Playwright tests run on QA before any code promotion to staging or production.

For current status of automation progress, please check: https://github.com/saayam-for-all/devsecops/wiki/DevSecOps-Dashboard