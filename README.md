# Lion Aviation Practice Exam

Replace the questions by editing `questions.json`: a flat JSON array of `{"id", "question", "choices", "answer", "explanation"}` objects, where `answer` is the zero-based index into `choices` (2–6 choices per question) and `explanation` may be an empty string.

Test locally by serving the folder over HTTP rather than opening the file directly, because browsers block `fetch()` on `file://` — run `python -m http.server 8000` in this folder and visit `http://127.0.0.1:8000/`.

Publish to GitHub Pages by pushing `index.html`, `questions.json`, and this README to a repository, then opening **Settings → Pages** and selecting **Deploy from a branch** with branch `main` and folder `/ (root)`.

Your quiz goes live at `https://<your-username>.github.io/<your-repo>/` within about a minute; the same folder also works unchanged on Netlify Drop or Cloudflare Pages.
