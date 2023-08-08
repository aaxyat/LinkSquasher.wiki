# LinkSquasher: A Simplified URL Shortening Service

## Overview

LinkSquasher is a URL shortening service designed to bring efficiency and simplicity to the process of shortening URLs. Powered by Gatsby, a popular open-source framework, it reduces long, complex URLs to compact, easily shareable short links, making it an ideal tool for social media, emails, SMS, and other platforms where space is at a premium.

Its main objective is to democratize link shortening and make it accessible to users without the need for a heavy, database-driven system, thus reducing complexity and cost.

## Features

The main features of LinkSquasher include:

1. **Ease of Customization:** It allows users to customize their short links according to their preferences. With a simple JSON file, you can manage your short links.

2. **No Database Requirement:** With LinkSquasher, there's no need for a database to store your short links. All short links are managed using a straightforward JSON file, making it a cost-effective and easy-to-maintain solution.

3. **Versatility in Hosting:** You can host LinkSquasher on any static site host, such as GitHub Pages, Netlify, Vercel, or Cloudflare Pages. This flexibility makes it a perfect fit for various use cases and requirements.

4. **Automatic Redeployment:** Whenever there are changes to your short links, the site automatically redeploys, ensuring your links are always up-to-date.

## How it Works

LinkSquasher uses a simple JSON file (`redirects.json`) to manage short links. This file contains an array of objects, each representing a short link. Every object consists of two properties: `shortUrl` and `longUrl`. 

For example, if you want to create a short link for "https://google.com", you would add an object to `redirects.json` like this:

```json
{ "shortUrl": "google", "longUrl": "https://google.com" }
```

Once added, LinkSquasher will create a short link that redirects to the corresponding long URL. With this configuration, if someone navigates to `yoursite.com/google`, they will be redirected to `https://www.google.com`.

A little more technical explanation:

LinkSquasher leverages Gatsby's ability to source data from different locations to create static web pages. Here's a breakdown of its technical workings:

1. **Data Source:** All short URLs and corresponding long URLs are stored in a JSON file (`redirects.json`) located in the `data` directory at the root level of the project. Each entry in the JSON file is an object that includes `shortUrl` and `longUrl` properties.

   For example:

   \\```json
   { "shortUrl": "google", "longUrl": "https://google.com" }
   \\```

2. **Gatsby Configuration:** The Gatsby configuration file (`gatsby-config.js`) uses `gatsby-source-filesystem` plugin to source data from the JSON file. The plugin is configured to pull data from the `data` directory.

3. **Page Creation:** In the `gatsby-node.js` file, the `createPages` API is used to dynamically generate pages based on the entries in the `redirects.json` file. For each entry, a page is created with a path that matches the `shortUrl`. Each of these pages uses a template file (`redirect.js`), which takes in the `longUrl` and `shortUrl` as context data.

   When a user accesses a short URL, Gatsby serves the corresponding static page which immediately redirects the user to the long URL using a `window.location.replace` call in the template file.

4. **Hosting and Redeployment:** The generated static site can be hosted on any static site host, like GitHub Pages, Netlify, Vercel, or Cloudflare Pages. If you make changes to the `redirects.json` file and push those changes to your repository, most static site hosts will automatically trigger a new build and deployment process, ensuring your short URLs are always up-to-date.

In essence, LinkSquasher transforms a traditional database-driven URL shortening system into a simple, file-driven system that can be hosted statically, providing a cost-effective and performant solution.


