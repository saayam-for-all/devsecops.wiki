This page provides a high-level overview of the Saayam DevSecOps pipeline, explaining the branching strategy, deployment flow, and build process across environments.

High Level flow diagram - 
![saayam-pipelines drawio](https://github.com/user-attachments/assets/688c5a19-86ae-4fcf-87d4-4b10592f5447)

## 1. Pipeline Structure

Our pipeline is designed to maintain a clear separation between environments while ensuring code quality, testing coverage, and stable deployments.

| **Environment** | **Branch / Platform** | **Deployment Target** | **Owner / Responsibility** |
|-----------------|----------------------|-----------------------|----------------------------|
| **Production** | `main` → AWS S3 | [saayamforall.org](https://saayamforall.org) | DevOps Team only |
| **Staging / QA** | `aws-s3-test` → AWS S3 | [test.help-for-everyone.org](https://test.help-for-everyone.org) | QA + DevOps |
| **Development** | `dev` → Netlify | [dev-saayam.netlify.app](https://dev-saayam.netlify.app) | Leads + DevOps |
| **Testing** | `test` → Netlify | [test-saayam.netlify.app](https://test-saayam.netlify.app) | Developers (no approvals required) |
| **Feature / Bug Branches** | `yourname_feature/bug-detail_GitHubIssueNum` | Local builds / PR validation | Individual Developers |

> 💡 **Note:** Only team leads and DevOps members can promote code from `dev` → `main` once it meets approval and coverage requirements.

Below is the visual flow of how code moves across branches and environments:
![DevSecOps flow](https://github.com/user-attachments/assets/d4196eb2-ce73-414b-80c0-cc79a3bae617)

**Explanation of Flow:**
1. Developers create feature or bug branches from dev or test.
2. After local build and verification, code is merged into the test branch (no code reviews required).
3. Once validated in the test environment, changes are merged into the dev branch.
4. The dev branch requires two code reviews and a minimum 90% test coverage.
5. Upon approval, code is promoted to main branch — this is managed by leads and DevOps only.
6. Once stable, DevOps promotes the build from main → AWS S3 → Production.

## 🌐 3. Webapp Repository CI/CD Pipelines

We use the following **CI/CD pipelines** in our **webapp repository** to manage automated builds and deployments across environments.

| **Branch** | **Deployment Target** | **Approvals Required** | **Notes** |
|-------------|-----------------------|------------------------|------------|
| `test` | [test-saayam.netlify.app](https://test-saayam.netlify.app) | None | After pushing, ensure the code compiles and verify changes appear correctly on the test site. |
| `dev` | [dev-saayam.netlify.app](https://dev-saayam.netlify.app) | Two code reviews + 90% coverage | Verify your changes from the dev site after merging. |
| `main` | [saayam.netlify.app](https://saayam.netlify.app) | Team Leads + DevOps only | Only leads can merge. Verify changes on the main site after deployment. |
| `aws-s3-test` | [test.help-for-everyone.org](https://test.help-for-everyone.org) | QA + DevOps | Used to test builds that are moved from Netlify to AWS S3 before production. |
| `aws-s3-prod` | [saayamforall.org](https://saayamforall.org) | DevOps | Final production deployment. |

---

### **Branch Naming Convention**

All local branches should follow this format: yourname_feature/bug-detail_GitHubIssueNum

**5. Automation and CI/CD Integration**

- Builds are automated via GitHub Actions.
- Testing workflows trigger on each push to test, dev, or main.
- SonarQube integration scans repositories for code quality metrics and vulnerabilities.
- Playwright tests run on QA before any code promotion to staging or production.