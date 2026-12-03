# Implementer guide

This is a checklist for putting the course on your GitLab server. You need to be able to create groups and projects. It takes about two hours, most of
it waiting for images to build.

## 1. Move the repo

- [ ] Make sure the course is merged into `main`. Until it is, `main` has only a README.
- [ ] Copy the repo to your network. A bundle keeps the whole history in one file:

  ```bash
  git bundle create railcar.bundle --all
  git clone -b main railcar.bundle railcar
  ```

  Run the first command before the transfer and the second one after it.

## 2. Create the training group

- [ ] Create a public, top-level group called `training`.
- [ ] Add the engineers with the **Developer** role. Add instructors as **Maintainers**.
- [ ] Create an empty, public project in it called `railcar`. Don't add a README. Don't push to it yet.

## 3. Replace the placeholders

- [ ] Find every placeholder, and replace it with your own server or person:

  ```bash
  git grep -n -E 'gitlab\.example\.com|registry\.example\.com|@example-owner'
  ```

  You can leave the ones in `docs`. Names such as `dana@example.com` are only examples, so leave those too.

- [ ] Find the items that depend on your network, and settle each one:

  ```bash
  git grep -n -F '**Confirm**' course
  ```

- [ ] Ask each team to fill in [their conventions](course/team-conventions.md).

## 4. Prepare two images

| Image | Needs | Set it in |
|---|---|---|
| For the website | RHEL 9, Python 3, `python3-markdown`, and Bash | `SITE_IMAGE` in `.gitlab-ci.yml` |
| For `switchyard` | AdaCore's `gprbuild`, Git, and Bash | `ADA_IMAGE` in `switchyard/.gitlab-ci.yml` |

- [ ] Build both and push them to your registry.
- [ ] Make sure that pipelines in people's own forks can pull the `switchyard` image. The simplest way is to keep it in a public project.

## 5. Publish the website

- [ ] Commit your changes. Then point your copy at the `railcar` project instead of the bundle, and push it:

  ```bash
  git remote set-url origin git@gitlab.example.com:training/railcar.git
  git push -u origin main
  ```

- [ ] Select **Build > Pipelines** and wait for `publish-site` to pass.
- [ ] Select **Settings > General** and expand **Visibility, project features, permissions**. Set **Pages** to **Everyone with access**. If people still have to sign in, your server may not
  allow public Pages sites.
- [ ] Select **Deploy > Pages** to find the website's address. Share it with your instructors.

## 6. Create switchyard

- [ ] Create another empty, public project in `training`, called `switchyard`.
- [ ] Generate the repo. It prints the commands to push it:

  ```bash
  ./labs/make-switchyard.sh ~/switchyard
  ```

- [ ] In **Settings > Repository**, protect `main` so that only Maintainers can push and merge. Turn on **Require approval from code owners**.
- [ ] On the same page, protect tags that match `v*`, so that only Maintainers can create them.
- [ ] Check that the pipeline passed on `main` and failed on `broken-pipeline`. The failure is deliberate, and Module 5 needs it.

## 7. Smoke test

Do this as an ordinary engineer, with the Developer role and no special access:

- [ ] Open the website. Step through an animation, and open a lab link.
- [ ] Follow [Day-one setup](course/setup.md) on RHEL 7, RHEL 9, and Windows.
- [ ] Run `./labs/lab start first-push`, and follow its guide.
- [ ] Fork `switchyard` with **All branches**, and open a merge request back to it.
- [ ] Check that a pipeline runs in the fork, and that it can pull its image.
- [ ] Check that the code owner is asked to approve.
- [ ] Try `/request_review` and `/spend` in a comment.
- [ ] Make a comment template that contains a quick action, and see whether the action runs. GitLab's documentation doesn't say. If it does, tell your
  instructors, because it makes reviews faster.
- [ ] Try the **Update fork** button. GitLab's documentation says that it may not work when `main` is protected.

When it all works, delete your test fork and tell your instructors that the course is ready. Their guide is [INSTRUCTORS.md](INSTRUCTORS.md).

## Keeping it up to date

Merging a change to `main` updates the website by itself. [README.md](README.md) explains how to edit pages and animations. When you upgrade GitLab, check that the menu
names in Modules 3 to 5 still match.
