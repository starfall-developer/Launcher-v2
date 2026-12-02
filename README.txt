FIXED STARFALL LAUNCHER

The launcher now embeds your game from:
https://starfall-developer.github.io/cs2web/

IMPORTANT SETUP:
1. Open https://github.com/starfall-developer/cs2web/settings/pages
2. Under Build and deployment, select Deploy from a branch.
3. Choose branch main and folder /(root), then Save.
4. Wait for GitHub Pages to publish the project.
5. Host this launcher's index.html and index.svg on GitHub Pages too.

Why the change:
The old launcher used jsDelivr to open the game's .html file directly, which may show source code instead of executing it. GitHub Pages serves it as a webpage. jsDelivr can still be used by the game for scripts/assets where configured.
