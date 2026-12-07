# KV OF Medak — Annual Day Portal

Independent Annual Day website for PM SHRI Kendriya Vidyalaya, Ordnance Factory Medak, Eddumailaram, Telangana.

## Repository
- GitHub: https://github.com/PMSKVOFMK/KV-OF-MEDAK-ANNUAL-DAY
- Default branch: `main`
- Hosting target: GitHub Pages

## Current status
The first responsive public homepage is available in `index.html`. It includes:
- School/event introduction
- Annual Day highlights
- Indicative programme outline
- Role overview for the planned secure portal
- Gallery placeholders
- Mobile-friendly navigation

The login panel intentionally states that authentication is not configured. It is not a working login system, and no private student records are stored in this static site.

## Publish with GitHub Pages
1. Open the repository's **Settings**.
2. Select **Pages** in the left navigation.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site. The published URL will be shown in the Pages settings.

## Backend work still required
Before enabling private dashboards, configure a separate Supabase project for this Annual Day portal. Do not reuse the CBT or OYMS database. Implement Supabase Auth, PostgreSQL tables, Storage policies and Row Level Security. Keep secret/service-role keys off the browser. Add and test role-based policies before storing student data.

## Content notes
Event date, timings, dignitary names, final programme and photographs have not been supplied in this initial build. Replace placeholders only with school-confirmed information and approved media.
