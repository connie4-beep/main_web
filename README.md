# Connie Zhang’s portfolio

The portfolio is a static site. The homepage is `index.html`, and the featured project pages are standalone HTML files using `portfolio.css`. The Stride Club product page also uses `stride.css`. Inter is served from `fonts/` under the included SIL Open Font License.

## Run and deploy

1. From the repository root, run `python3 -m http.server 4173 --bind 127.0.0.1` and open [localhost:4173](http://localhost:4173/).
2. The HTML, CSS, and images are ready to serve directly. The portfolio has no dependency install or build step.
3. Push the changes to the existing GitHub Pages publishing branch. For a new configuration, choose **Deploy from a branch**, select **main** and **/(root)** under **Settings → Pages**, and keep the root `.nojekyll` file. Internal links and assets use relative paths so the site works at [`/main_web/`](https://connie4-beep.github.io/main_web/). [GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Assets and links to add

| Project | Shareable screenshots |
| --- | --- |
| UR2 TestKit | Lab-approved guided test, Photo Analysis Device capture, and sample result or report populated with demo data |
| Food Journal | Demo meal entry, editable estimate screen, and seven-day report using approved photos |
| OnCARE | Warning prompt, optional blur control, and check-in with demo posts |

Add a public CV PDF or URL when available. The GitHub link is verified and the LinkedIn URL comes from the existing portfolio. Add an approved demo, project page, or public code link for UR2 TestKit, Food Journal, or OnCARE if one becomes available. Stride Club links to the public web app, which returned HTTP 200 during review. LinkedIn could not be independently confirmed.

## Stride Club product page

The feature and release descriptions in `stride-club-case-study.html` follow the supplied Stride Club README. The three original product screenshots in `assets/stride-club/` come from the app repository’s documentation. Use the **Development status** section to record changes in pilot availability, physical-device verification, or iOS distribution.

## Existing stock dashboard

# stock_dashboard
1. Download the Code: Pull the code onto your local machine.
    git clone https://github.com/connie4-beep/stock_dashboard.git
    cd stock_dashboard

2. Create a Virtual Environment: Create an isolated environment so dependencies don't conflict with other projects.
    python -m venv venv

3. Activate the Environment: "Turn on" the environment.
    Mac/Linux: source venv/bin/activate
    Windows: venv\Scripts\activate

4. Install the Requirements: Safely run the installation command inside the isolated environment.
    pip install -r requirements.txt

5. Set up the Environment Variables: Create a `.env` file in the main folder and add your API key:
    GEMINI_API_KEY="your_api_key_here"

6. Run the App: Launch the dashboard!
    python app.py