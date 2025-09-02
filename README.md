# Bayside Capital — Deploy to a permanent URL & custom domain

## Fast temporary URL
- Drag the folder into https://drop.netlify.com to get an instant public URL.

## Permanent URL on Vercel (recommended)
1. Create a new GitHub repo and add these files.
2. In Vercel: **Add New → Project → Import Git Repository**.
3. Framework: **Other**. Root = repo root. Deploy.
4. You now have a stable `https://<project>.vercel.app` URL.

## Map your custom domain `baysidecapital.com`
- In Vercel: **Settings → Domains → Add** `baysidecapital.com`
- In your DNS provider, set:
  - **A** record for apex `baysidecapital.com` → `76.76.21.21`
  - **CNAME** record for `www` → `cname.vercel-dns.com.`
- Wait for propagation; Vercel will issue SSL automatically.

(You can also use Netlify if you prefer; add the domain in Site Settings and follow their DNS prompts.)