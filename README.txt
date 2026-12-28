PLAVILAV STUDIOS WEBSITE
1. Replace https://discord.com/ in index.html with your real Discord invite.
2. Replace https://www.roblox.com/ with your Roblox community URL.
3. Create a GitHub repository named plavilavstudios-website.
4. Upload all files and the assets folder to the repository root.
5. GitHub repository > Settings > Pages > Deploy from a branch > main > /(root) > Save.
6. In Settings > Pages, set custom domain to plavilavstudios.me and save.
7. In Namecheap > Domain List > Manage > Advanced DNS, add:
   A Record | Host @ | Value 185.199.108.153
   A Record | Host @ | Value 185.199.109.153
   A Record | Host @ | Value 185.199.110.153
   A Record | Host @ | Value 185.199.111.153
   CNAME Record | Host www | Value YOUR-GITHUB-USERNAME.github.io
   Replace YOUR-GITHUB-USERNAME with your exact GitHub username.
8. Remove conflicting parking/redirect records for @ or www. Save changes.
9. After DNS resolves, return to GitHub Pages and enable Enforce HTTPS.
DNS may take up to 24 hours to propagate. See official guides:
https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
https://www.namecheap.com/support/knowledgebase/article.aspx/9645/2208/how-do-i-link-my-domain-to-github-pages/
