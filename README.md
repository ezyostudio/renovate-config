# renovate-config

Shared [Renovate](https://docs.renovatebot.com) preset for Ezyo Studio repositories.

Use it in a repository with a `renovate.json`:

```json
{ "extends": ["github>ezyostudio/renovate-config"] }
```

- Weekly run, Monday before 6:00 (Europe/Zurich).
- Security fixes open a PR at any time, labelled `security`.
- Minor and patch updates are grouped in one PR; majors and base images get their own PR.
- Minor and patch updates (versions 1.0 and above) merge on their own once the release is 3 days old and every CI check on the PR passes. Majors, 0.x versions and new base image versions still wait for a review. A repository needs a CI check for this to be safe: without one, nothing stops a broken update.
- Lock files are refreshed on the first day of each month.
- Base images are pinned to a digest. When the same tag is rebuilt (OS security patches), Renovate updates the digest and merges it on its own, which redeploys the app. New versions of an image (minor, major) still go through a PR.
