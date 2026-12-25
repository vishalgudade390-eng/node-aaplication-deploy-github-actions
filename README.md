# Node.js GitHub Actions CI/CD Practice

This is a practice project inspired by the screenshot, not the original tutorial's source code.

## Requirements
- Node.js 20 or 22 and npm
- Git and a GitHub account

## Run locally
```bash
npm ci
npm start
```
Open http://localhost:3000 and http://localhost:3000/health.

## Test
```bash
npm test
```

## GitHub Actions
1. Create an empty repository on GitHub.
2. In this folder run:
```bash
git init
git add .
git commit -m "Initial Node.js CI practice"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```
3. Open the **Actions** tab. The workflow installs dependencies and runs the test on pushes and pull requests.

**Note:** This workflow demonstrates CI, not production deployment. Actual CD requires a target such as an EC2 instance, Azure App Service, or Render and suitable credentials.

`node_modules` is intentionally excluded. `package-lock.json` is included so `npm ci` works.
