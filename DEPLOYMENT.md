# Make Stockwise public

Stockwise is a **single Node.js application**: its backend API and frontend are served together. Deploying one service is enough; do not deploy the frontend separately to Vercel for this version.

## Before deployment

1. Create a GitHub repository and push this project to it.
2. Create a long, random value for `TOKEN_SECRET`. Keep it secret and never commit it.
3. Create a Railway account at <https://railway.com>.

## Deploy on Railway

1. In Railway, select **New Project** → **Deploy from GitHub repo**.
2. Select this repository. Railway detects the root `Dockerfile` automatically.
3. In the service **Variables** section, add:

   ```text
   TOKEN_SECRET=your-long-random-secret
   ```

   Do not set `PORT`; Railway supplies it automatically.

4. In the service **Settings** → **Volumes**, add a volume with this mount path:

   ```text
   /app/backend/data
   ```

   This is essential: it keeps user accounts and inventory data after redeploys.

5. In **Settings** → **Networking**, click **Generate Domain**. Railway gives you a public address such as `https://your-project.up.railway.app`.
6. Open that URL, create an account, and test adding an inventory item.

## Add your own domain

1. Buy a domain from a registrar such as Cloudflare Registrar, Namecheap, or GoDaddy.
2. In Railway **Settings** → **Networking**, choose **Custom Domain** and enter the domain.
3. Railway shows the required DNS `CNAME` and `TXT` records. Copy them exactly into your domain registrar's DNS settings.
4. Wait for DNS verification. Railway provisions HTTPS automatically once the domain is verified.

## Important production note

This version uses a JSON file on the attached volume. It is good for a small demo or portfolio project. For many simultaneous users, automated backups, and stronger reliability, the next upgrade is PostgreSQL with a managed database service.
