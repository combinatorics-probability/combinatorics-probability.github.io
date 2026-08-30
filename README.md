# Interesting Ideas in Combinatorics and Probability

This course website uses the official [Just the Docs](https://github.com/just-the-docs/just-the-docs) Jekyll theme and the GitHub Pages workflow from the official template.

## Publish on GitHub Pages

1. Create the repository `combinatorics-probability.github.io` under the GitHub account `combinatorics-probability`.
2. Place the contents of this `webpage` folder at the root of that repository.
3. Push to the `main` branch.
4. Open `Settings → Pages → Build and deployment` and select **GitHub Actions** as the source.

The configured site address is <https://combinatorics-probability.github.io>.

The included `.github/workflows/pages.yml` workflow builds and publishes the site automatically.

## Local preview

With Ruby and Bundler installed:

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.

## Updating materials

Course files live in `materials/`. The navigation pages linking to them are:

- `materials/textbook.md`
- `materials/lectures.md`
- `materials/exercises.md`
- `materials/exams.md`
