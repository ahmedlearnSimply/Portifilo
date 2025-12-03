# How to Publish to GitHub

Since the GitHub CLI (`gh`) is not installed on your system, you need to manually create the repository on GitHub and push your code.

## Step 1: Create a Repository on GitHub
1.  Log in to your [GitHub account](https://github.com/).
2.  Click the **+** icon in the top-right corner and select **New repository**.
3.  Name the repository (e.g., `portfolio-website`).
4.  **Do not** initialize with a README, .gitignore, or license (we already have these).
5.  Click **Create repository**.

## Step 2: Push Your Code
Copy the commands shown on the GitHub page under "…or push an existing repository from the command line", or use the following commands in your terminal:

```bash
# Link your local repository to GitHub
git remote add origin https://github.com/YOUR_USERNAME/portfolio-website.git

# Rename the branch to main (if not already)
git branch -M main

# Push your code
git push -u origin main
```

*Replace `YOUR_USERNAME` with your actual GitHub username and `portfolio-website` with your repository name.*

## Step 3: Deploy (Optional)
Once pushed, you can easily deploy this site for free using **GitHub Pages**:
1.  Go to your repository **Settings**.
2.  Click on **Pages** in the left sidebar.
3.  Under **Build and deployment**, select **Source** as `Deploy from a branch`.
4.  Select the `main` branch and the `/ (root)` folder (or `/dist` if you set up a workflow, but for this static site, you might need to configure the build).

**Better Option for Vite Apps:**
Use **Netlify** or **Vercel**:
1.  Sign up/Login to Netlify or Vercel.
2.  Import your GitHub repository.
3.  It will automatically detect the Vite settings (`npm run build` and `dist` folder).
4.  Click **Deploy**.
