# Mpho's gift

A static romantic garden for Mpho. Open `index.html` locally or publish this folder with GitHub Pages.

## Personalize it

- Replace `assets/song.mp3` with your own MP3 using the same filename. For fast loading, use MP3 at 128 kbps and keep it under about 5 MB.
- Change Mpho's name in the gate markup and the default message in the `CONFIG` object near the top of the script. URL parameters can also customize the recipient, sender, occasion, message, and theme.
- Edit the letter text in the `CONFIG` object's default message/lines and sender values.

The site uses plain HTML, CSS, and JavaScript; there is no build step.

## Hosting

GitHub Pages can publish this folder from the `main` branch root. For Vercel, import this repository, choose the **Other** framework preset, leave the build command empty, and use `.` as the output directory. Vercel will serve `index.html` and `assets/song.mp3` as static files; no framework or build step is required.
