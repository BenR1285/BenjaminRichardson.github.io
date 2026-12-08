# Benjamin Richardson — Engineering Portfolio

**Public site:** https://benr1285.github.io/BenjaminRichardson.github.io/

**Owner dashboard:** https://benr1285.github.io/BenjaminRichardson.github.io/editor.html

## Enable GitHub Pages (one time)
Open Settings → Pages → Build and deployment. Choose Deploy from a branch, select main and / (root), and save. The published address uses the account name and repository name, not the repository name alone.

## Add or edit content
Open editor.html. Select Profile, Projects, Experience, or Skills. Add projects, photos, PDFs, links, and detailed engineering sections. Select the project publication checkbox when it is ready. Preview the draft and use Backup draft to download a portable JSON copy. Drafts are stored in IndexedDB in this browser only; keep backups. Import backup restores them.

## Publish
1. In GitHub, create a fine-grained personal access token: https://github.com/settings/personal-access-tokens/new
2. Select only BenjaminRichardson.github.io, and set repository permission Contents to Read and write. Choose an expiration date.
3. In the dashboard choose Publish to website, enter the token, and confirm. The dashboard does not persist the token. Never put it in the repository or a chat message.
4. The dashboard updates portfolio.json on main; GitHub Pages then redeploys. If direct publishing fails, choose Download public data and upload the resulting portfolio.json to the repository root, replacing the existing file.

## Files
- index.html: public portfolio, reads portfolio.json.
- editor.html: owner dashboard (its interface is publicly accessible; only local browser drafts and a valid GitHub token allow editing/publishing). It loads public content from main on first use.
- portfolio.json: only published content. Images/PDFs are embedded; keep total published data under 20 MB for dashboard publishing.
- .nojekyll: serve files unchanged.

Only publish content you are authorized to share. Never upload confidential or controlled research, personal secrets, or private information. Browser drafts are local, not encrypted; do not use a shared browser.
