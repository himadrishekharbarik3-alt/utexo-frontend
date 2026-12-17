# Utexo Content Board: public leaderboard

Files: index.html (the page), data.json (the data), vercel.json (cache setting).

## Deploy on Vercel
1. Create a new GitHub repository and upload these files to its root.
2. On vercel.com choose Add New, Project, import the repository.
3. Framework Preset: Other. Leave build command and output directory empty. Deploy.

Preview the design with sample data by adding ?demo to the address, e.g. https://your-site.vercel.app/?demo

Do not open index.html by double-clicking it. Browsers block data.json that way. Use the deployed site.

## How the data updates
The admin site edits data.json in THIS repository through the GitHub API. Each publish creates a commit, and Vercel redeploys automatically (about a minute).
