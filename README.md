<p align="center">
  <a href="#run-locally">
    <img src="docs/readme/hero.webp" alt="Vexor AI: the words Vexor AI and the line Paste a function, get a Jest suite that tries to break it, next to a screenshot of the dark home page, AI Code Sparring." width="100%">
  </a>
</p>

<h1 align="center">Vexor AI</h1>

<p align="center">
  <b>Paste a function, get a Jest suite that tries to break it.</b><br>
  <a href="#run-locally"><b>Run it locally →</b></a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#limits">Limits</a>
</p>

<p align="center">
  <img alt="Express + Groq" src="https://img.shields.io/badge/Express-Groq-a855f7?style=flat-square&labelColor=0a0a0a">
  <img alt="Sandbox: isolated-vm" src="https://img.shields.io/badge/sandbox-isolated--vm-a855f7?style=flat-square&labelColor=0a0a0a">
  <img alt="Status: archived project" src="https://img.shields.io/badge/status-kept_for_record-8a8f98?style=flat-square">
</p>

<!-- product-summary:start -->
Vexor AI is a web app that acts as a sparring partner for your code. You paste a JavaScript function, pick a reviewer personality, and get a Jest test suite that tries to break it, run inside an isolated sandbox. It also scores any website for performance, accessibility, best practices and SEO through Google PageSpeed Insights. It was built for hackathon-style deadlines, when edge cases are easy to miss, and is kept here as a record of that project.
<!-- product-summary:end -->

![Vexor AI: the dark home page with the title AI Code Sparring, the line Forging robust code. Conquering edge cases., and Start Sparring Now and Watch Demo buttons.](docs/readme/screenshot-main.webp)

## What it does

| Feature | What you get |
| --- | --- |
| **Test generation** | Paste a JavaScript function and its name; get a Jest test suite in seconds from Groq (`llama-3.3-70b-versatile`). |
| **Personalities** | Generate tests from different perspectives, such as Senior Engineer or QA Lead, to cover different angles. |
| **Refactor and explain** | Ask for refactor suggestions or a plain explanation of the code. |
| **Sandboxed runs** | Your code and the generated tests run in an `isolated-vm` sandbox with a **10**-second timeout. |
| **Website analyzer** | Performance, accessibility, best practices and SEO scores for any URL via Google PageSpeed Insights. |
| **Editor** | The Monaco Editor (the engine behind VS Code), in a permanent dark theme. |

## Screens

<table>
  <tr>
    <td width="50%"><img src="docs/readme/screenshot-sparring.webp" alt="Sparring: function name and test personality fields, Generate Tests, Refactor Code and Explain Code actions, and side-by-side code and output editors."></td>
    <td width="50%"><img src="docs/readme/screenshot-analyzer.webp" alt="Analyzer: a URL field and an Analyze button for a free performance, accessibility and SEO report."></td>
  </tr>
</table>

## Run locally

Needs Node.js 22 or newer.

```bash
git clone https://github.com/dhrma-tech/Vexor-AI.git
cd Vexor-AI
npm install
```

Create a `.env` file in the root with your own keys (never commit it):

```bash
GROQ_API_KEY=            # from console.groq.com/keys
GOOGLE_PAGESPEED_API_KEY= # Google Cloud Console, with the PageSpeed Insights API enabled
```

```bash
npm run dev               # nodemon; or npm start
```

Then open http://localhost:3000. The server serves the frontend and the API (`/assert`, `/analyze`, `/pagespeed`, `/chat`, `/health`). Without `GROQ_API_KEY` it still starts and serves the pages, but every AI call fails.

The frontend sends its API calls to the URL in `RENDER_URL` (`utils.js`), which points to the hosted backend. To use your local server instead, set it to `http://localhost:3000`.

## How it works

The browser app (`index.html`, `app.js`, `common.js` and the views in `views/`) sends your function to the Express server in [`server.js`](server.js). The server asks Groq for a test suite in the chosen personality's voice, with instructions to return only code and to ignore any instructions inside your code, then runs the function and tests together in an `isolated-vm` sandbox and returns the results.

| Layer | Tech |
| --- | --- |
| Frontend | HTML, Tailwind CSS, JavaScript, Monaco Editor |
| Backend | Node.js, Express |
| AI | Groq API via `groq-sdk` |
| Sandbox | `isolated-vm` |
| Other APIs | Google PageSpeed Insights |
| Deployment | Render (backend, `render.yaml`) |

## Deploy

1. Create a Web Service on Render and connect this repository (runtime Node 22, build `npm install`, start `node server.js`).
2. Add `GROQ_API_KEY` and `GOOGLE_PAGESPEED_API_KEY` under Environment, then deploy.
3. Deploy the static frontend files to a static host and point `RENDER_URL` in `utils.js` at your backend URL.

## Limits

- Kept for the record: not maintained and has no public frontend.
- `package-lock.json` is out of sync with `package.json`, so `npm ci` fails; use `npm install`.
- The backend is not optimised for many concurrent users.
- Sandbox runs stop after 10 seconds.
- The UI needs more work on small screens, and API error handling is coarse.
- Ideas that were never built: more languages (Python, Java), a GitHub Actions integration, a VS Code extension, accounts and saved history.

## Credits

Built by **Dharmaraj Aparadh** ([@dhrma-tech](https://github.com/dhrma-tech)).

## License

No license has been chosen yet: all rights reserved until the owner adds one.
