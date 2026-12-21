# JEIZI GitHub Profile - Setup

1. Open the `jczamora-git` profile repository: https://github.com/jczamora-git/jczamora-git
2. Keep a backup of the current `README.md` before replacing it.
3. Upload `README.md`, the complete `assets/` folder, and `.github/workflows/snake.yml` from this package to the repository root.
4. Commit the changes to the `main` branch.
5. In the repository, open Settings -> Actions -> General. Under Workflow permissions, select `Read and write permissions`, then save.
6. Open the Actions tab and run `Generate contribution snake` once if it does not start automatically. The workflow publishes the animated contribution SVGs to the `output` branch.
7. Refresh your GitHub profile after the workflow completes. The snake graphic may not appear until the first successful run.

The project images and portrait are embedded from the official Jeizi Productions website. The animated hero, dividers, brand mark, static hero fallback, and footer are included locally in `assets/`.

GitHub statistics, streak cards, technology icons, and the contribution snake use public image/action services. If one external service is temporarily unavailable, the rest of the README will continue to render.
