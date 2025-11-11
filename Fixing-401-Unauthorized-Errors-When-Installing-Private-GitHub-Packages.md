# Fixing 401 Unauthorized Errors When Installing Private GitHub Packages

When a repository (e.g., **Repo A**) depends on a private package published from another repository (e.g., **Repo B**) under the same organization, you may encounter an error like this during `npm install`:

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
   - If your organization enforces **SSO (Single Sign-On)**, you must click **“Authorize SSO”** after token creation.

2. **Login to GitHub Packages**

   ```bash
   npm login --registry=https://npm.pkg.github.com --scope=@theplant
   ```

   username is your github name, password is the pat you just created.


## ✅ Solution 2: Configure Authentication via `.npmrc`

If you prefer not to log in manually or want to authenticate in automated environments (e.g., CI/CD), you can configure GitHub Packages access directly through a `.npmrc` file.

---

### 🗂️ Step 1: Add a `.npmrc` File

Create or update the `.npmrc` file in your **project root** (or globally in your user home directory):

```bash
@theplant:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=ghp_your_generated_token