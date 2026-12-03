# portfolio.derekcyr.ca

Personal portfolio for Derek Cyr. Static HTML, no build step. Self-hosted on Proxmox, deployed with Coolify from this repo, served through Nginx and Cloudflare.

## Structure

```
index.html              Home page          → /
homelab/index.html      Homelab tour       → /homelab/
resume/index.html       Resume + contact   → /resume/
demos/ledger.html       DG Ledger live demo (sample data, no database)
demos/watcher.html      Watcher live demo (sample data, no database)
Assets/Derek_Cyr_Resume.pdf
homelab.html            Redirect from the old URL to /homelab/
resume.html             Redirect from the old URL to /resume/
```

All links use root paths (`/homelab/`), so the site must be served from the domain root.
