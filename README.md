# renovate-config

Shared [Renovate](https://docs.renovatebot.com) preset for Ezyo Studio repositories.

Use it in a repository with a `renovate.json`:

```json
{ "extends": ["github>ezyostudio/renovate-config"] }
```

- Weekly run, Monday before 6:00 (Europe/Zurich).
- Security fixes open a PR at any time, labelled `security`.
- Minor and patch updates are grouped in one PR; majors and base images get their own PR.
- Lock files are refreshed on the first day of each month.
- Base images are pinned to a digest. When the same tag is rebuilt (OS security patches), Renovate updates the digest and merges it on its own, which redeploys the app. New versions of an image (minor, major) still go through a PR.
