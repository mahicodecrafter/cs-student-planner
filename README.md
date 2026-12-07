CS Planner 2027

A free, single-file planner for computer science students. Plan your 2027 with goals, habits, study tracking and a few AI helpers. There is no login and no backend, and nothing leaves your browser.

Features
Dashboard: a neural-network graphic that lights up as your progress grows, animated progress rings, a 7-day activity chart and a full-year heatmap.
Plan: a month calendar for 2027 with tasks, categories (DSA, Projects, Exams, Placements, AI/ML, Open Source, Health) and priorities.
Goals: yearly goals with milestones, deadlines and an on-track or behind status.
Habits: daily check-ins with streaks and a 14-day strip.
Study: subjects with topic checklists and a Pomodoro-style focus timer (15, 25 or 50 minutes) that credits time to a subject.
XP and levels: finish tasks, milestones, topics and habits to level up, from Hello World to Turing Legend.
AI Lab:
12-month roadmap generator for ML/AI, DSA and placements, full-stack plus AI apps, or research and grad school. One click adds it as quarterly goals.
Ask-the-mentor box that answers using your planner data.
12 ML and CS flashcards with a flip animation.
Prompt library for studying, debugging and interview practice.
An on-device coach on the dashboard that reads your progress and suggests next steps.
Light and dark themes, mobile friendly, and reduced-motion support.
Privacy

All data is saved in your browser's localStorage under the key csplanner2027.v1. There are no accounts, cookies or network calls from the planner itself.

Because data lives in one browser, use Dashboard → Your data → Copy backup to move it to another device, then paste it into Restore from pasted text. Clearing site data erases your planner, so keep a backup.

Run it

No build step and no dependencies.

Download index.html.
Open it in any modern browser.

Or serve the folder locally:

bash
python3 -m http.server 8000
# open http://localhost:8000
Deploy on GitHub Pages
Push index.html to the main branch.
Go to Settings → Pages.
Set the source to Deploy from a branch, choose main and / (root), then save.
Your planner will be live at https://<your-username>.github.io/cs-planner-2027/.
About the AI features

The roadmap generator, flashcards, prompt library and dashboard coach run entirely in the page with no API.

The Ask the mentor box can call a live Claude model when the page is opened inside Claude as an artifact. Anywhere else, such as GitHub Pages or a local file, it falls back to a built-in offline coach with short answers on common topics. To use your own model there, replace the ask() function in index.html with a call to your provider. Keep API keys on a server, never in this file.

Customising

Everything is in one file.

Colors and fonts are CSS variables at the top of the <style> block.
Categories live in the CATS object.
Roadmaps live in PATHS, flashcards in CARDS, and prompts in PROMPTS.
Starter example data is in seed(). Users can remove it with Clear examples.
Roadmap ideas
Import and export to .ics calendar files
Weekly review screen
Exam countdown cards
Optional bring-your-own-key AI mentor
Tech

Plain HTML, CSS and JavaScript. Canvas for the network graphic, SVG for rings. Fonts: Space Grotesk, Inter and JetBrains Mono from Google Fonts.

License

MIT. Use it, fork it and share it with your batch.
