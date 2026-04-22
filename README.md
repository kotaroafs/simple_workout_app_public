# Simple Workout — Public pages

This repository hosts the **public-facing pages** for the [Simple Workout](https://apps.apple.com/) iOS app.

- `index.html` — Landing page
- `privacy-policy.html` — Privacy policy (JP / EN)

## Deployment

Served via **GitHub Pages** from the `main` branch root.

Published at: `https://kotaroafs.github.io/simple_workout_app_public/`

## How this is maintained

This repository is a **subtree** of the main (private) application repository. Edits are made in the main repo under the `public_repo/` directory and pushed here via:

```bash
# From the main workout-app repo
git subtree push --prefix=public_repo pages main
```

where `pages` is the remote pointing at this repository.

## License

All content in this repository is for informational purposes relating to the Simple Workout app. Do not redistribute or modify without permission.

© Simple Workout
