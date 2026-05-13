# Deployment — GitHub Pages

## Steps

1. **Create a GitHub repository**
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/project-json-diff.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repo → **Settings** → **Pages**
   - Under **Source**, select **Deploy from a branch**
   - Choose **main** branch and **/ (root)** folder
   - Click **Save**

3. **Access your site**
   Your site will be live at:
   ```
   https://YOUR_USERNAME.github.io/project-json-diff/
   ```
   It typically takes 1–2 minutes for the first deployment.

## Custom Domain (Optional)

1. In **Settings → Pages**, enter your custom domain
2. Add a CNAME record pointing to `YOUR_USERNAME.github.io`
3. Check **Enforce HTTPS**

## Notes

- No build step required — the app is a single static HTML file
- Any push to `main` will automatically redeploy
