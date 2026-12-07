# Start Investing 101

An educational website for teens (13 to 18) on how stocks and the stock market work. It has eight short lessons, games, flashcards and quizzes, guided by Penny the coin. It was made as an MYP Personal Project.

For learning only. It is not financial advice.

## What's here

- `index.html`: the whole site (HTML, CSS and JavaScript in one file)
- `assets/`: lesson pictures
- `frames/a`: the intro film's frames, used on phones and computers
- `frames/b`: extra frames that make the film play at 60fps on computers

## Run it

It's a static site with no build step. Any static host works (Vercel, Netlify, GitHub Pages).

On your own computer, serve the folder instead of double-clicking `index.html`, or the intro film won't load:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy on Vercel

Import the repo, set the framework preset to **Other**, leave the build command empty and the output directory as the root, then deploy.

It loads the Geist font, GSAP (scroll effects) and Three.js (Penny in 3D) from the web.
