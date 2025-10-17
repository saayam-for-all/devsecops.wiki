### Following is the proposed flow for our CI/CD using Github Actions.
![saayam-pipelines drawio](https://github.com/user-attachments/assets/688c5a19-86ae-4fcf-87d4-4b10592f5447)


### Webapp Repo CI/CD Pipelines

We are using following CI/CD pipelines in our webapp repo to build our web application

* When code is pushed to "test" branch of "webapp" repo, code gets built and pushed to netlify.app and changes are seen from [test-saayam.netlify.app](https://test-saayam.netlify.app/) site. To merge your changes into test branch, you DO NOT need any approvals. After pushing your code, you need to make sure the code in the test branch compiles well and you can see your changes properly from the test site.
* When code is pushed to "dev" branch of "webapp" repo, code gets built and pushed to netlify.app and changes are seen from [dev-saayam.netlify.app](https://dev-saayam.netlify.app/) site. To merge any changes to dev site, we need two code reviews and 90% code coverage. Once after merging your changes, you need to verify your changes from the dev site.
* When code is pushed to "main" branch of "webapp" repo, code gets built and pushed to netlify.app and changes are seen from [saayam.netlify.app](https://saayam.netlify.app/) site. Only team leads move the code from dev branch to main branch with a minimum of two approvals and 90% code coverage. After pushing the changes, you need to verify your changes from our main site.
* We do have one more domain for the code pushed to AWS S3. https://test.help-for-everyone.org/. You need to use this site to test the code that is moved to AWS S3 before moving to our production site. 
* Finally, the code will be moving to production in AWS S3. You need to test this using our production site - https://saayamforall.org/
* If you are creating a local branch, it should follow a specific naming convention: yourname_feature/bug detail_GitHubIssueNum


### Branching Strategy Diagram

<img width="803" height="583" alt="Branching_strategy_diagram drawio" src="https://github.com/user-attachments/assets/2f2eed67-1bfa-4f27-aea3-5f8d43c798e6" />




