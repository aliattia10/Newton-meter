# Newton Meter Website Deployment Instructions

## Deploy to Netlify (Manual Method)

1. Go to [Netlify](https://app.netlify.com/)
2. Sign up or log in to your Netlify account
3. From your Netlify dashboard, click "Add new site" > "Deploy manually"
4. Drag and drop the entire website folder to the designated area
5. Wait for the upload to complete
6. Your site will be deployed with a temporary domain (e.g., random-name.netlify.app)
7. You can configure a custom domain in the site settings

## Configuration

The `netlify.toml` file has been created with the following settings:
- Publish directory set to the root folder
- HTTPS redirects configured
- 404 handling set up to redirect to index.html