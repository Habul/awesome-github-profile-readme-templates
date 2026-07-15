# Contributing Guidelines

Welcome, and thank you for considering contributing to this collection of awesome GitHub profile README templates! 🎉

This project is built entirely by the community: every template here was shared by a developer like you. Whether you want to add your own README, fix a broken link, or improve the documentation, your contribution is appreciated.

This is a curated list, so the goal is not to collect every possible README, but the ones that are helpful, creative, provide a unique perspective, or are of special significance.

## Ways to contribute

- **Add your profile README** — the most common contribution. Follow the step-by-step guide below.
- **Improve an existing entry** — fix broken images, dead links, typos, or formatting issues.
- **Improve the documentation** — clarify the README or these guidelines.
- **Start a discussion** — if you'd like to comment on or discuss content but don't have concrete changes yet, please [open an issue](https://github.com/durgeshsamariya/awesome-github-profile-readme-templates/issues). Questions and ideas are welcome!

## Adding your profile README (step by step)

### 1. Fork and clone

1. Fork this repository (click the **Fork** button at the top right).
2. Clone your fork to your local machine:

   ```bash
   git clone https://github.com/<your-username>/awesome-github-profile-readme-templates.git
   cd awesome-github-profile-readme-templates
   ```

3. Create a new branch for your change:

   ```bash
   git checkout -b add-<your-username>-readme
   ```

### 2. Add your template file

1. Create a new markdown file named after your GitHub username, e.g. `your-username.md`.
2. Copy and paste your GitHub profile README content into the new file.
3. At the end of the file, add a divider, credit, and date:

   ```markdown
   ------

   Credit: [your-username](https://github.com/your-username)

   Last Edited on: DD/MM/YYYY
   ```

   The date must be in `DD/MM/YYYY` format.

> **Note:** If you are adding someone else's README (with their permission or because it's publicly shared), credit **them** as the author, not yourself.

### 3. Register your template in README.md

Add an entry for your file in `README.md`, under the letter section matching the first character of your username (sections are alphabetical). Use this exact structure:

```markdown
[your-username](https://github.com/your-username)
<details>
<summary>Preview  </summary>

[your-username](your-username.md ':include')

</details>
```

Make sure there are blank lines before and after the `[your-username](your-username.md ':include')` line — the preview will not render correctly without them.

### 4. Commit, push, and open a pull request

1. Commit your changes with a clear message that contains your username, for example:

   ```bash
   git add your-username.md README.md
   git commit -m "Add your-username's profile README template"
   ```

2. Push your branch to your fork:

   ```bash
   git push -u origin add-<your-username>-readme
   ```

3. Open a pull request from your fork to this repository. In the PR description, briefly mention what makes your template interesting (e.g. animated stats, unique layout, dynamic content) — it helps reviewers and future visitors.

That's it — all done! 🎉

## Checklist before submitting

- [ ] The file is named exactly after the GitHub username (e.g. `your-username.md`).
- [ ] The file ends with the divider, credit link, and `DD/MM/YYYY` date.
- [ ] The entry in `README.md` is in the correct alphabetical section and follows the structure above.
- [ ] Images and links in the template work (no broken previews).
- [ ] The commit message contains the username.

## Review process

- A maintainer will review your pull request and may suggest small changes (usually formatting or placement fixes).
- Please be patient — this project is maintained by volunteers, so reviews can take a little time.
- Once approved, your template is merged and becomes part of the collection for everyone to learn from. Thank you!

## Need help?

Stuck on any step, or not sure whether your idea fits? Don't hesitate to [open an issue](https://github.com/durgeshsamariya/awesome-github-profile-readme-templates/issues) and ask — we're happy to help first-time contributors get their PR over the line.
