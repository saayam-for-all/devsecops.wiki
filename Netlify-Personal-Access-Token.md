## Netlify Personal Access Token
To use Netlify Personal Access Token (PAT) securely in GitHub Actions, you need to save it as an encrypted repository secret. If existing token is expiring, it cannot be renewed. So generate a new token.

### Step 1: Generate new Token in Netlify
Log in to Netlify.<br>
Click profile picture in the upper right corner and select User settings.<br>
On the left sidebar, click Applications and navigate to Personal access tokens.<br>
Click New access token. Give the token a descriptive name (e.g., GitHub Actions Deploy) and set an expiration date.<br>
Click Generate token.⚠️ Copy the token immediately. Once you leave this page, you cannot view it again. <br>

### Step 2: Add the Token to GitHub Secrets
Go to webapp repository on GitHub.<br>
Click on the Settings tab in the top navigation bar.<br>
In the left sidebar, scroll down to the Security section, expand Secrets and variables, and click Actions.<br>
Click the repository secret button.<br>
Lookup the credential name: NETLIFY_ACCESS_TOKEN and replace its value with Personal Access Token you copied from Netlify and save.


