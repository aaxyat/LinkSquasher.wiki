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
