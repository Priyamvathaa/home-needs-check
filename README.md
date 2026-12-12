# Home needs check: free deploy steps

1. Get a free Gemini API key: go to aistudio.google.com, sign in with a Google account, click Get API key, then Create API key. Do not turn on billing.
2. Create a free GitHub account, make a new repository, and upload everything in this folder (index.html, package.json, README.md and the api folder with check.js).
3. Create a free Vercel account (sign in with GitHub). Click Add New > Project, pick your repository, and click Deploy.
4. In Vercel: Project > Settings > Environment Variables. Add GEMINI_API_KEY with your key. Then go to Deployments > Redeploy.
5. Open the link Vercel gives you. Test the three cases (plain, quiet, problem). Try a private window and your phone.

If you see "AI service not available": the free tier may not be offered to your account or country, or the model name changed. In Vercel add GEMINI_MODEL with another current model name from aistudio.google.com (for example a flash-lite model) and redeploy.

Never put your key in index.html or on GitHub.
