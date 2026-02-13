# Vercel Static Site Deployment

1. Install Vercel CLI:
   npm install -g vercel

2. Login to Vercel:
   vercel login

3. Deploy:
   vercel --prod

Your static site files:
- index.html (homepage)
- post.html (sample post page)
- static/style.css (styles)
- static/news.js (fetches news from NewsAPI)
- sitemap.xml (SEO sitemap)

No Python or backend code is needed. All news fetching is done client-side via JavaScript.

After deployment, set up your custom domain (eaglenewz.com) in the Vercel dashboard.
