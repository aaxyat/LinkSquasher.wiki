# Deployment

## Cloudflare Pages

1. Fork the LinkSquasher repository to your GitHub account.
2. Log in to your Cloudflare account and go to Pages.
3. Click on 'Create a project'.
4. Select the forked repository from your GitHub account.
5. Configure the project settings. For build settings, enter the build command as `gatsby build` and the build output directory as `public`.
6. Click on 'Save and Deploy'.

Cloudflare Pages will build and deploy your project. Your new URL shortening service will be accessible at the URL provided by Cloudflare.

## GitHub Pages

1. Fork the LinkSquasher repository to your GitHub account.
2. Clone the repository to your local machine using `git clone https://github.com/<YOUR_USERNAME>/LinkSquasher.git`.
3. Navigate into the project directory with `cd LinkSquasher`.
4. Run `gatsby build` to generate the static site.
5. Move the contents of the `public` directory to a new branch named `gh-pages` with the following commands:

   \\```bash
   git checkout --orphan gh-pages
   git rm -rf .
   mv ../public/* .
   \\```

6. Push the `gh-pages` branch to GitHub with `git push origin gh-pages`.
7. Go to your repository's settings on GitHub, scroll down to the GitHub Pages section, and select `gh-pages` branch as your source.
8. Click on 'Save'.

Your site will be accessible at `https://<YOUR_USERNAME>.github.io/LinkSquasher`.

## Netlify

1. Fork the LinkSquasher repository to your GitHub account.
2. Log in to your Netlify account and click on 'New site from Git'.
3. Select GitHub and authorize Netlify to access your GitHub account.
4. From the list of repositories, select the forked LinkSquasher repository.
5. Set the build command as `gatsby build` and the publish directory as `public`.
6. Click on 'Deploy site'.

Netlify will build and deploy your project. Your new URL shortening service will be accessible at the URL provided by Netlify.

## Vercel

1. Fork the LinkSquasher repository to your GitHub account.
2. Log in to your Vercel account and click on 'Import Project'.
3. Select 'Import Git Repository'.
4. Enter the URL of the forked repository and click on 'Continue'.
5. Accept the default settings (since your project is a Gatsby project, Vercel will auto-fill the build settings) and click on 'Deploy'.

Vercel will build and deploy your project. Your new URL shortening service will be accessible at the URL provided by Vercel.

## DigitalOcean App Platform

1. Fork the LinkSquasher repository to your GitHub account.
2. Log in to your DigitalOcean account and go to App Platform.
3. Click on 'Create App'.
4. Choose GitHub and authorize DigitalOcean to access your GitHub account.
5. From the list of repositories, select the forked LinkSquasher repository.
6. In the App Configuration, for the Build command enter `gatsby build` and the Run command as `gatsby serve -H 0.0.0.0 -p $PORT`.
7. Choose a region and click on 'Next'.
8. On the next screen, select the plan and click on 'Launch Basic App'.

DigitalOcean App Platform will build and deploy your app. Your new URL shortening service will be accessible at the URL provided by DigitalOcean.
