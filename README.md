# PartsFlow MVP Deployment Guide

This project is a static HTML MVP, so it can be deployed directly to Vercel or Netlify without a build step in its current form.[cite:61][cite:69] Both platforms support Git-based deployment for static sites, and Netlify also supports manual drag-and-drop deployment for simple folders.[cite:66][cite:69][cite:72]

## Project files

- `parts-checkout-mvp.html` — main app file
- `vercel.json` — optional Vercel config for clean static deployment
- `netlify.toml` — Netlify publish and SPA-style redirect config

## Quick local prep

1. Put the project in its own GitHub repository.[cite:71][cite:75]
2. Keep `parts-checkout-mvp.html` at the root or rename it to `index.html` if you want the host to serve it as the default homepage without redirects.[cite:61][cite:66]
3. If you later add Supabase Auth, plan to add public environment variables for the project URL and anon key in your host dashboard.[cite:47][cite:67]

## Deploy to Vercel

### Option 1: GitHub import

1. Push the project folder to GitHub.[cite:71]
2. In Vercel, create a new project and import the repository.[cite:71]
3. Because this is a static app, no special build command is required for the current version.[cite:61][cite:71]
4. Deploy the project and Vercel will generate a live deployment URL.[cite:61][cite:63]

### Option 2: CLI

1. Install the Vercel CLI: `npm i -g vercel`.[cite:63]
2. From the project folder, run `vercel` and follow the prompts.[cite:63]
3. For production deployment, run `vercel --prod`.[cite:63]

## Deploy to Netlify

### Option 1: Git provider

1. Push the project folder to GitHub, GitLab, or Bitbucket.[cite:66][cite:75]
2. In Netlify, create a new site from Git and connect the repository.[cite:66][cite:75]
3. Leave the build command blank for this static version, and set the publish directory to the project root if needed.[cite:66][cite:75]
4. Deploy the site and Netlify will assign a live URL.[cite:66]

### Option 2: Manual deploy

1. Open Netlify and choose manual deploy / drag-and-drop deployment.[cite:69][cite:72]
2. Drop the project folder into the upload area.[cite:72]
3. Netlify will publish the site immediately.[cite:69][cite:72]

## If you add real auth later

If this app is upgraded to Supabase Auth, you will usually need client-side public environment variables such as the Supabase project URL and anonymous key in the hosting platform settings.[cite:47][cite:67] For a static client app, these are public keys intended for browser use, but database access still needs proper row-level security and auth rules on the backend.[cite:47][cite:73]

## Recommended next cleanup

For the cleanest deployment, rename `parts-checkout-mvp.html` to `index.html` and keep all assets in a simple root-level structure. Static platforms handle this layout especially well and it avoids extra routing setup for a single-page MVP.[cite:61][cite:66][cite:75]
