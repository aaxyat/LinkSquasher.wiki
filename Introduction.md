## How It Works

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
