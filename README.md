<img src="https://raw.githubusercontent.com/sjw0328/OMEGA/main/docs/banner.svg" width="100%" alt="Gamehaja. Korean gaming community.">

<div align="center">

**A Korean gaming community for finding clubs by game and chatting with members.**

Clubs and club battles, installable as an app.

By [Juwon Seo](https://github.com/sjw0328) · [Korean](https://github.com/sjw0328/OMEGA/blob/main/README.ko.md)

[![Website](https://img.shields.io/badge/Website-%EA%B2%8C%EC%9E%84%ED%95%98%EC%9E%90.kro.kr-111111?style=flat-square)](https://게임하자.kro.kr)
[![Profile](https://img.shields.io/badge/Profile-pinnn.me-111111?style=flat-square)](https://pinnn.me/@seodes105)

</div>

<table>
<tr>
<td width="250" align="center"><h3>Clubs</h3>find by game</td>
<td width="250" align="center"><h3>Chat</h3>talk with members</td>
<td width="250" align="center"><h3>PWA</h3>home screen install</td>
<td width="250" align="center"><h3>Supabase</h3>data storage</td>
</tr>
</table>

## How it is built

A static site deployed with GitHub Pages. Data is stored in Supabase.

<table>
<tr>
<th width="300" align="left">File</th>
<th width="700" align="left">Role</th>
</tr>
<tr><td><code>index.html</code></td><td>The app itself (home, clubs, chat, profile)</td></tr>
<tr><td><code>support.js</code></td><td>App runtime; without it the screen stays blank</td></tr>
<tr><td><code>manifest.json</code></td><td>PWA install information (name, icons, theme color)</td></tr>
<tr><td><code>sw.js</code></td><td>Service worker: offline cache and home screen install</td></tr>
<tr><td><code>icon-192.png</code> <code>icon-512.png</code> <code>icon-512-maskable.png</code></td><td>Home screen icons</td></tr>
<tr><td><code>robots.txt</code> <code>sitemap.xml</code></td><td>For search engines</td></tr>
</table>

## Deployment

The admin page (`admin.html`) and the mobile preview (`mobile.html`) are left out on purpose. They are the owner's own tools.

<details>
<summary><b>Uploading</b></summary>
<br>

1. Create a new public repository on GitHub.
2. Upload all files in this folder to the **top level** of the repository. Uploading the `deploy` folder itself breaks the paths.
3. Go to Settings → Pages, set Source to `Deploy from a branch`, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the site opens at `https://<user>.github.io/<repository>/`.

</details>

<details>
<summary><b>Checklist</b></summary>
<br>

- [ ] The home screen opens (a blank screen means `support.js` is missing)
- [ ] Posts, clubs and chat are really saved (Supabase connection)
- [ ] A phone browser offers "Add to home screen"
- [ ] The icon shows the green logo

</details>

<details>
<summary><b>Updating the app</b></summary>
<br>

1. Edit `home.dc.html` in the project.
2. Copy it to `deploy/index.html`.
3. Raise the number in `gz-shell-v3` on the first line of `sw.js`, so returning visitors get the new cache.
4. Upload only the changed files to GitHub.

</details>

<details>
<summary><b>Supabase</b></summary>
<br>

- The key in `index.html` is the **publishable** key, which is meant to be public. Do not put a `service_role` key there.
- The current schema is `supabase-setup-v8.sql` in the project root. When moving to a new Supabase project, run that file in the SQL Editor.

</details>

---

<sub>This repository is provided "AS IS". Features and operation may change without notice.</sub>
