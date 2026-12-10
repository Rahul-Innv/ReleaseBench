# Release commands

This skill prepares a local receipt and hands off the applicable commands. A later release can
carry out the steps the owner authorizes together, such as tagging, pushing and creating a draft.
Replace `OWNER/NAME`; GitLab API path is URL-encoded as `OWNER%2FNAME`. Token commands are the OWNER's
to run — give them the command with a `<TOKEN>` placeholder; never accept a pasted token in chat.

## CHANGELOG cut (Keep a Changelog)
Move `[Unreleased]` under `## [x.y.z] — YYYY-MM-DD`, add a fresh empty `[Unreleased]`, and update the
compare links for the selected host. Replace `main` with the project's default branch and use
a previous-version comparison only when a previous tag is known.

GitLab:
```
[Unreleased]: https://gitlab.com/OWNER/NAME/-/compare/vX.Y.Z...main
[X.Y.Z]: https://gitlab.com/OWNER/NAME/-/compare/vPREV...vX.Y.Z
```

GitHub:
```
[Unreleased]: https://github.com/OWNER/NAME/compare/vX.Y.Z...main
[X.Y.Z]: https://github.com/OWNER/NAME/compare/vPREV...vX.Y.Z
```

## Git tag (after confirmation)
```bash
git tag -a vX.Y.Z ACCEPTED_COMMIT -m "NAME X.Y.Z — <one-line>"
git push origin vX.Y.Z        # outward — confirm first
```

## Host Release for the selected tag
GitLab (owner token):
```bash
curl --request POST "https://gitlab.com/api/v4/projects/OWNER%2FNAME/releases" --header "PRIVATE-TOKEN: <TOKEN>" --data-urlencode "name=NAME X.Y.Z" --data-urlencode "tag_name=vX.Y.Z" --data-urlencode "released_at=YYYY-MM-DDT00:00:00Z" --data-urlencode "description=<notes; markdown ok>"
```
GitLab no-token UI: **Deploy → Releases → New release** → pick the existing tag → title + notes → Create.
Backdate `released_at` to the CHANGELOG date when backfilling older tags.

GitHub: after the owner verifies that the remote tag identifies the accepted commit, the following
command prepares a hosted draft. Publishing the reviewed draft is a separate owner action.
```bash
gh release create vX.Y.Z --repo OWNER/NAME --verify-tag --draft --title "NAME X.Y.Z" --notes "<notes>"
```

## Backfill check
Use local tags for the preparation receipt. If the owner requests a historical backfill, hand off
the specific tag and its source evidence for a separately authorized host check and Release.
