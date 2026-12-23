# Brian Bui — Personal Portfolio

A responsive personal portfolio built with HTML, CSS, and a little JavaScript.

## Preview
1. Unzip the downloaded folder.
2. Open `index.html` in a browser.
3. Recommended: open the folder in Visual Studio Code and use the Live Server extension for automatic refresh when you save.

## Personalize it
- Replace the BB initials in `index.html` with a profile photo (instructions below).
- Edit the About section and experience descriptions to reflect the details you want public.
- Add real case studies or links to projects in the Impact section. The current cards summarize selected outcomes from the resume, rather than claiming they are public portfolio projects.
- Check your email and LinkedIn links before publishing.

## Add your profile photo
Put a square or portrait image in this folder and name it `brian-headshot.jpg`. In `index.html`, find:
`<div class="portrait-initials">BB</div>`
Replace it with:
`<img class="profile-photo" src="brian-headshot.jpg" alt="Portrait of Brian Bui">`
Then add this CSS rule to `style.css`:
`.profile-photo { width: 100%; height: 100%; object-fit: cover; }`
Use a photo you own or have permission to publish. The supplied resume did not contain a profile headshot, so this starter uses a designed initials placeholder.

## Learn the files
- `index.html`: content and page structure.
- `style.css`: colors, spacing, typography, cards, and mobile layout.
- `script.js`: mobile menu behavior and current footer year.

## Easy first edits
At the top of `style.css`, change the variables in `:root` to experiment with the color palette. In `index.html`, edit the headline and About paragraphs to adjust the voice. Change one thing at a time, save, and refresh.
