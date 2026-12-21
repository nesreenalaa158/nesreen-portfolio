# How to put this site live

This folder is the whole site. `index.html` holds the layout, styles and script in one file, and `assets/` holds the images.

## 1. Get the files into your GitHub repo

The repo already deploys to https://nesreen-portfolio.vercel.app, so you only need to replace what is in it.

1. Open your repo on GitHub and go to the main branch.
2. Delete the old files at the top level: `index.html`, `project1.jpg` to `project5.jpg`, and the old resume PDF.
3. Upload everything from this folder: `index.html`, `Nesreen-Alaa-CV.pdf`, `README-deploy.md`, and the `assets` folder with its contents. You can drag the files straight into the GitHub page.
4. Commit the changes.

Vercel picks up the commit and rebuilds in about a minute. Open https://nesreen-portfolio.vercel.app and hard refresh (Ctrl + Shift + R) to see the new page.

## 2. Check it worked

- The page should start with the big "Nesreen Alaa" name and a green band with four numbers.
- The CV button at the bottom should download the PDF.
- Open it on your phone too.

## 3. Changing things later

**Text.** Every sentence is in `index.html`. Use Ctrl + F in any text editor, find the sentence, change it, save, and upload the file again.

**Images.** Each image sits in `assets/`. To replace one, upload a new file with the exact same name, for example `assets/ecommerce-revenue-returns.jpg`. The page keeps the same size and frame.

**The CV.** Replace `Nesreen-Alaa-CV.pdf` with a newer PDF, keeping the same file name.

## Notes

- The fonts (Fraunces, Inter, IBM Plex Mono) load from Google Fonts, so the page needs an internet connection to look right. Without it, the text falls back to Georgia and the system font, which still reads fine.
- The preview screenshots in `preview/` are only for reference. You do not need to upload that folder.
- Nothing else is required: no build step, no npm, no framework.
