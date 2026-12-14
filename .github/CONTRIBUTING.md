# Contributing

Thank you so much for wanting to contribute to the Password Generator Pro
Website! There are a couple ways to help out.

## Evangelize

Just tell people about the Password Generator Pro Website. We believe that a
bigger, more involved community makes for a better framework, and that better
frameworks make the world a better place. We can always use more feedback.

## How to Contribute

Here are guides for submitting issues and pull requests.

### Bug Reports

If you encounter a bug that hasn't already been filed, please file a bug report.
Let us know of things we should fix, things we should add, questions, etc.

Warning us of a bug is possibly the single most valuable contribution you can
make to the the Password Generator Pro Website.

- Head [here](https://github.com/sebastienrousseau/password-generator-pro.github.io/issues/new)
  to submit a new issue.
- Include a descriptive title that is straight to the point.
- Write a detailed description on what the issue is all about.
- Wait for someone to get to the issue and add labels.
- The issue will be fixed soon!

### Code Contributions

Contributing code is one of the more difficult ways to contribute to the
Password Generator Pro Website.

#### Feature Requests

Filing feature requests is one of the most popular ways to contribute to the
the Password Generator Pro Website.

Is there some feature request that you'd like to code up yourself? Is there a
feature you asked for yourself that you'd like to code?

Here's how to contribute code for a new feature to the Password Generator Pro
Website. Pull Requests allow you to share your own code with us, and we can
merge it into the main repo.

#### Adding Code

- Fork the repo.
- Clone the Password Generator Pro Website repo by running:
  `git clone https://github.com/sebastienrousseau/password-generator.github.io.git`
- Install [mise](https://mise.jdx.dev/) and run `mise install`, which
  installs the pinned `ssg` release from `mise.toml`. Python 3.11 or newer
  runs the build scripts.
- Edit the pages in `_posts/` (English at the top level, German, Spanish
  and French in `de/`, `es/` and `fr/`). The layouts in `_layouts/` come
  from the `password-generator` theme in
  [ssg-themes.github.io](https://github.com/sebastienrousseau/ssg-themes.github.io):
  change them there, then run `make theme-sync`.
- Run `make build` to build the site into `public/` and run every check.
  Don't edit `public/`; it is generated.

#### Fixing an Issue

Have you found a solution to an issue? Here is how you can submit your code to
the the Password Generator Pro Website.

- Fork the repo, and refer above for how to change up code.
- Head to your local fork of the repo and click the "New Pull Request" button.
- Include a title that is straight to the point.
- Wait for someone to review the pull request, and then merge yours!
