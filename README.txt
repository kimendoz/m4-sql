Module 4 database controls assignment: student page
==================================================

What's in this folder
- index.html: the assignment page
- it_assets.sql.txt: the IT assets database (Postgres), with 3 planted negative-cost assets
- pglite/: Postgres compiled for the browser (PGlite 0.6.3, Apache 2.0 license, see pglite/LICENSE)

The page needs a web host. Opening index.html straight from your computer won't work,
because browsers block a local page from loading its own files.

Hosting it free on GitHub Pages (about 10 minutes)
1. Create a free account at github.com and sign in.
2. Click New repository. Name it (for example, m4-sql), choose Public, and create it.
3. Click "uploading an existing file". Drag in everything from this folder, keeping the
   pglite folder as a folder. Click Commit changes.
4. Go to Settings > Pages. Under Build and deployment, choose "Deploy from a branch",
   pick the main branch and the / (root) folder, and save.
5. After a minute or two, the page's address appears at the top of that screen,
   like https://yourname.github.io/m4-sql/. Put that link in Canvas.

Students download about 12 MB the first time they open the page. Their browser caches it after that.

Updating the page later: upload the changed file to the same repository. The live page updates within a minute or two.
