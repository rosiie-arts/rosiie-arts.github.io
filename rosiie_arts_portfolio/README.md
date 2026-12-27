# Rosiie Arts — Portfolio starter

A simple, responsive portfolio website with an understated archival feel.

## Visual direction
- Soft eggshell background (`#F7F5EF`)
- Muted ivory surfaces (`#EEEAE1`)
- Warm charcoal text (`#39352F`)
- Antique taupe accents (`#B5A58D`)
- Serif headings, subtle borders, and a masonry-style gallery

## Preview locally
Open `index.html` in a web browser. An internet connection is needed to load the optional Google Fonts; the site otherwise works without it.

## Add your artwork later
1. Put your image files in `assets/artwork/`.
2. In `index.html`, replace a placeholder such as:
   `<div class="art-placeholder tone-one"><span>Artwork image</span></div>`
   with:
   `<img class="art-image" src="assets/artwork/your-image.jpg" alt="Description of your artwork">`
3. Add this rule to `styles.css`:
   `.art-image { display:block; width:100%; height:auto; border:1px solid var(--line); }`
4. Update the title, medium, year, and `data-category` to match the work.

Use these category values: `digital`, `traditional`, `studies`, and `projects`.

## Personalise
- Replace `YOUR_EMAIL_HERE` in `index.html` with your contact email.
- The Instagram link currently points to `gilchirosie.arts`; change it if you want a different profile.
- Edit the About text whenever you're ready.

## Publish with GitHub Pages
1. Create a new GitHub repository (for example, `rosiie-arts`).
2. Upload the contents of this folder to the repository's root (not the ZIP file itself).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. GitHub will provide your published website address after deployment.
