
This happens because **GitHub Packages requires authentication using a Personal Access Token (PAT)**, even if you already use SSH to pull code.  
Package downloads occur over HTTPS and require explicit credentials.

---

## For personal install

1. **Generate a GitHub Personal Access Token (PAT)**

   Go to [https://github.com/settings/tokens](https://github.com/settings/tokens) and create a new token:
   - Either **Classic** or **Fine-grained** tokens are acceptable.
   - Minimum required permissions:
     - `read:packages` 
     - `repo` (if the target repository is private)
<img width="720" height="371" alt="image" src="https://github.com/user-attachments/assets/7514a3c7-500a-4ba3-be00-7f172d9ff81d" />
<img width="720" height="410" alt="image" src="https://github.com/user-attachments/assets/f9893d9e-8978-4bd7-8640-7638132378c6" />
<img width="719" height="233" alt="image" src="https://github.com/user-attachments/assets/3ba1ece4-5fb9-49ce-9900-dfe592259d55" />


2. **Login to GitHub Packages**

Use **Github Account** + the **personal access token** （you just created） to login

```bash
  npm login --registry=[https://npm.pkg.github.com](https://npm.pkg.github.com) --scope=@theplant
```

## For CI/CD install

For automated CI/CD pipelines, use secrets.GITHUB_TOKEN which is automatically provided by GitHub Actions.

🗂️ Step 1: Add Permissions
Add packages: read permission to your job:
```
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: read
```

🗂️ Step 2: Configure npm Authentication Before Installing
Append the auth token to .npmrc before running pnpm install or npm install:

```
steps:
  - uses: actions/checkout@v4

  - name: Configure npm authentication
    run: echo "//npm.pkg.github.com/:_authToken=${{ secrets.GITHUB_TOKEN }}" >> .npmrc

  - name: Install dependencies
    run: pnpm install

```

⚠️ Common Pitfall: Missing Trailing Newline in .npmrc
If your .npmrc file does not end with a newline character, the appended token will be concatenated to the last line instead of being on a new line.

❌ Before (incorrect):

```
always-auth=true//npm.pkg.github.com/:_authToken=xxx
```

✅ After (correct):

```
always-auth=true
//npm.pkg.github.com/:_authToken=xxx
```

