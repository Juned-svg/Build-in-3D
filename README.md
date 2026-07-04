TECHFEST '26 — "Circuit Bloom"

A single-file, dependency-light 3D site (Three.js r128 + GSAP ScrollTrigger) for the Techfest brief.
No build step, no backend — index.html is the whole project.

Concept

The fest is treated as a bare circuit board that only lights up when something worth
building runs through it. Scrolling flies the camera down a glowing PCB; the five
event tracks are real electronic components (chip, coil, crystal, capacitor, antenna)
floating on the board — hover to power them up, click to open the track brief.

What's interactive


Scroll-driven camera flight along a Catmull-Rom curve through the whole page
Clickable 3D components (raycast hover + click) → modal with track details
Mouse-parallax camera look-target, custom cursor with hover states
Dynamic transitions: fog color and light warmth shift as you approach the CTA ("power surge")
Scroll-reveal panels, responsive layout down to mobile, prefers-reduced-motion respected


Run it locally

Just open index.html in a browser — or, since some browsers restrict local file
requests for canvas/fonts:

bashpython3 -m http.server 8000
# then visit http://localhost:8000

Deploy to GitHub Pages (for your GitHub link submission)

bashgit init
git add index.html
git commit -m "Techfest 3D site"
git branch -M main
git remote add origin <your-empty-github-repo-url>
git push -u origin main

Then in the repo: Settings → Pages → Deploy from branch → main → / (root).
Your live link will be https://<username>.github.io/<repo>/.

Recording a screen capture (for the Drive submission)


Open the live (or local) site full-screen in Chrome.
Use OBS Studio, QuickTime (Mac: Cmd+Shift+5), or Windows Game Bar (Win+G) to record.
In the recording: let the loader finish, scroll slowly through hero → about → all
5 event components (click at least 2 to show the modal) → timeline → stats → CTA.
Upload the .mp4 to Google Drive, right-click → Share → "Anyone with the link: Viewer".
