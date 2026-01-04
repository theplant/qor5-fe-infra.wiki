
This happens because **GitHub Packages requires authentication using a Personal Access Token (PAT)**, even if you already use SSH to pull code.  
Package downloads occur over HTTPS and require explicit credentials.

---

## ✅ Solution 1: Authenticate via `npm login` 

1. **Generate a GitHub Personal Access Token (PAT)**

   Go to [https://github.com/settings/tokens](https://github.com/settings/tokens) and create a new token:
   - Either **Classic** or **Fine-grained** tokens are acceptable.
   - Minimum required permissions:
     - `read:packages` 
     - `repo` (if the target repository is private)
   - If your organization enforces **SSO (Single Sign-On)**, you must click **"Authorize SSO"** after token creation.

2. **Login to GitHub Packages**

   ```bash
   npm login --registry=[https://npm.pkg.github.com](https://npm.pkg.github.com) --scope=@theplant