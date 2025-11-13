# Deploying to Vercel (Free Tier)

This PDF Tools app is fully client-side (all PDF processing happens in your browser), so it can be deployed as a static site on Vercel's free tier!

## Quick Deploy

1. **Push your code to GitHub** (if not already there)

2. **Import to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "Add New" → "Project"
   - Import your GitHub repository

3. **Configure Build Settings:**
   - Framework Preset: **Other**
   - Build Command: `npm run build`
   - Output Directory: `dist/public`
   - Install Command: `npm install`

4. **Click "Deploy"**

That's it! Your app will be live in ~2 minutes.

## Environment Variables

Since all PDF processing is client-side, you don't need any environment variables for Vercel deployment.

The `DATABASE_URL` in your `.env` is only needed for local development (the app uses in-memory storage).

## What Changed?

We created a `vercel.json` configuration file that tells Vercel:
- Build command: `npm run build` (builds the frontend only)
- Output directory: `dist/public` (where the static files are)

## Differences from Full-Stack Deployment

- **Replit**: Runs the full Express server + frontend (full-stack)
- **Vercel Free**: Serves only the static frontend (no server needed since PDF processing is client-side)

## Troubleshooting

If deployment fails:

1. **Check build logs** - Vercel shows detailed logs
2. **Verify build works locally**: Run `npm run build` and check `dist/public` folder
3. **Node version**: Make sure you're using Node 18+ (add `"engines": { "node": ">=18" }` to package.json if needed)

## Alternative: Vercel Pro (Paid)

If you want to deploy the full Express server, you'll need Vercel Pro which supports:
- Serverless functions with longer execution times
- Edge functions
- More build minutes

But for this PDF tools app, the free static deployment works perfectly!
