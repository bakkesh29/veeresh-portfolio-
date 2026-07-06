# Dr. Veeresh Y M R — Portfolio Site

A single-page, futuristic portfolio site for an MBBS graduate, built with plain HTML/CSS/JS
(no build step, no dependencies) so it deploys straight to GitHub Pages.

## 1. Edit your details

Open `index.html` and replace the placeholder text (name, MBBS college, year, registration
number, bio, education timeline, specialties). Everything you need to change is in plain
English inside the `<main>` section — search for things like "Your Name", "20XX", and
"College Name".

## 2. Add the photo

Drop the doctor's photo into the `assets` folder and name it exactly:

```
assets/photo.jpg
```

The page automatically detects it and fills the scan-frame on the right of the hero section.
(If you'd rather use a `.png`, update the `src` references — search for `photo.jpg` in
`index.html`, there are two spots.)

## 3. Make the contact form actually deliver email

Right now the form uses a `mailto:` link — clicking "Send Request" opens the visitor's own
email app pre-addressed to the doctor. This needs **zero setup** but requires the visitor to
have an email client configured.

Set the doctor's real email once, near the bottom of `index.html`:

```js
const DOCTOR_EMAIL = "veereshymr@gmail.com";
```

### Optional upgrade: silent delivery with Formspree (recommended)

If you'd rather have submissions land directly in the doctor's inbox without opening an email
app:

1. Go to [formspree.io](https://formspree.io) and sign up free with the doctor's email.
2. Create a new form — Formspree gives you an endpoint like
   `https://formspree.io/f/abcd1234`.
3. In `index.html`, replace the `<form>` opening tag:

   ```html
   <form class="terminal" id="requestForm">
   ```

   with:

   ```html
   <form class="terminal" id="requestForm" action="https://formspree.io/f/abcd1234" method="POST">
   ```

4. Delete (or comment out) the `<script>` block's `form.addEventListener('submit', ...)`
   handler so the form submits normally to Formspree instead of opening mailto.
5. Formspree will email a confirmation link the first time — the doctor needs to click it once
   to activate the form.

That's it — after that, every submission is emailed straight to the doctor automatically.

## 4. Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `dr-yourname-site`).
2. Upload `index.html`, the `assets/` folder (with your photo inside), and this `README.md`
   to the repo — either via `git push` or by dragging the files into GitHub's web uploader.
3. In the repo, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to `Deploy from a branch`, branch `main`,
   folder `/ (root)`. Save.
5. Wait ~1 minute, then your site will be live at:

   ```
   https://<your-github-username>.github.io/<repo-name>/
   ```

### Command-line version, if you prefer git:

```bash
cd doctor-site
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then enable Pages as in step 3–4 above.

## Notes

- The design is fully responsive (mobile, tablet, desktop) and respects reduced-motion
  accessibility settings.
- No frameworks or build tools — just open `index.html` in a browser to preview locally.
