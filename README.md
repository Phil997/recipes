# Tandoor Recipes — Personal Fork

This repository is a personal fork of [vabene1111/recipes](https://github.com/vabene1111/recipes), the Tandoor recipe manager for private use.

- **No pull requests** are opened back to the upstream project.
- The upstream project is merged into this fork occasionally to stay up to date.
- Changes in this repository are kept **minimal** and limited to as few files as possible to avoid merge conflicts.

## Changes versus upstream

1. Changes in `version.py` for personal versioning scheme
2. Disable "Show Meal Plan on Start Page" by default in user settings
3. Hide the main navigation completely and hide Meal Plan, Shopping, Pantry and Database entries from Settings and from the recipe context menu
4. Use the search page as the main page. Path `/` as default (also when clicking the logo) and move the start page to `/home`
5. Show the Tandoor version next to the logo in the top navigation bar
6. Update tile overview
   - Hide keywords/tags below recipe tiles on search and start page
   - Show 4 recipe tiles per row on desktop in the search page
   - Use a smaller recipe title font on the mobile recipe view
7. Change servings directly in the recipe overview

## Versioning

This personal fork uses its own versioning scheme based on the upstream version:

- **Git tag:** `personal-<upstream>-<personal>` (e.g. `personal-2.7.12-1.0`)
- **Docker image:** `phil997/recipes:<upstream>-<personal>` (e.g. `phil997/recipes:2.7.12-1.0`)

## Contribute

### Test custom changes locally (Docker Compose)

1. From the repository root, build and start the stack:

    ```bash
    docker compose up --build
    ```

2. Open `http://localhost:8080` with user: `demo`, password `demodemo`

### Merge Upstream changes

If not done yet, do: `git remote add upstream https://github.com/vabene1111/recipes.git`

1. Get the newest branches from the upstream project:

   ```bash
   git fetch upstream master
   git fetch upstream develop
   ```

2. Merge the upstream to `personal` branch

    ```bash
    git checkout personal
    git merge upstream/develop
    ```

### Create and Publish new version

1. Set the current version number and determine the upstream ref:

    ```bash
    export VERSION=2.7.12-1.0
    ```

2. Create and push the Git tag:

    ```bash
    git tag -a personal-$VERSION
    git push origin personal-$VERSION
    ```

3. Build the Docker image and push it to Docker Hub:

    ```bash
    docker build \
        --build-arg VERSION=$VERSION \
        -t phil997/recipes:$VERSION
    ```

4. Push the image to DockerHub:

    ```bash
    docker push phil997/recipes:$VERSION
    ```
