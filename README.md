# For Audrey

Open `index.html` in a browser. To preview the full sequence anytime, append `#preview` to the address and reload. London starts twelve seconds before midnight. Remove the suffix and reload for live time.

The page uses the device clock. At 7 pm in Park Ridge on December 31, 2026, London reaches midnight. During the last nine seconds, Park Ridge symbolically speeds ahead by five hours. Both clocks tick together for the last two seconds and strike midnight in unison. Park Ridge’s hours and London’s minutes then join into a single 00:00 before the year and letter appear. Reduced motion skips the rapid ticking and slide. Opening the page afterward automatically replays the last twelve seconds and the reveal.

## Personalize

- Search for “Edit the letter here” in `index.html` to change the wording and signature.
- For a small print below the signature, place a JPEG named `photo.jpg` next to `index.html`. Update the image’s `alt` description to match your picture. You can change the filename in `data-file`. A missing photo leaves no gap.

## Publish on GitHub Pages

**Privacy** — The following setup makes the letter, source code and any included photo public, even before midnight. Only upload what you're comfortable sharing publicly.

1. Create a public GitHub repository named `for-audrey` and initialize it with a README.
2. Choose **Add file → Upload files**. Upload `index.html` and optionally `photo.jpg` directly into the repository root. Commit to `main`.
3. Open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Choose **main** and **/(root)**, then **Save**.
4. Once publishing finishes, open the site link in **Settings → Pages**. Test it with `#preview` appended, then send Audrey the plain link, typically `https://YOUR-USERNAME.github.io/for-audrey/`.

[GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
