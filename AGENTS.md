# AGENTS.md: cf-companion

CF Companion is a small Python service in a Docker image. It watches Docker events and
creates Cloudflare DNS records for containers that carry Traefik labels. All of the code
is one file, `app/cloudflare-companion.py`; tests are in `tests/`. This repo is public:
nothing in it may be private.

## Commands

CI (`.github/workflows/build.yml`) installs the packages below and runs `pytest -q` on
Python 3.13, then builds and pushes the image on `main`.

```bash
pip install "docker>=7.0.0" "cloudflare>=4.1.0,<5.0.0" get-docker-secret requests pytest
pytest -q
docker build -t cf-companion:local .
```

Run `pytest -q` before saying anything is done and paste the real output.

## Code and test rules

- Never change a test to make code pass. A failing test means the code is wrong. Never
  edit an assertion or an expected value, and never delete or skip a test.
- A new behavior gets a test in `tests/`. The module is loaded by path in
  `tests/conftest.py`, because its file name is not a legal module name.
- Configuration is environment variables read at the top of the module. A setting that
  can be a Docker secret is read through `get_secret_by_env` (it handles `_FILE`), not
  straight from the environment. Keep the defaults safe; `DRY_RUN` must never write a record.
- A record's type is not changed unless `ALLOW_RECORD_TYPE_CHANGE` says so.
- The container runs as its non-root user; keep it that way.
- Keep the README, `FAQ.md` and `docker-compose.yml` in step with any setting you add.

## Never

- Never print, log or commit a Cloudflare token, key or email. Examples use
  placeholders only.
- Never add a real domain, zone ID or server address to a file. Use `example.com`.

## Branches and pull requests

- The default branch is `main`. One change per branch and pull request, `type/short-slug`
  such as `fix/auth-troubleshooting`, title `type: subject`.
- Pull requests run the tests and build the image without pushing it. A merge to `main`
  publishes the `latest` image, so merge only with the owner's yes.
- No `Co-Authored-By` lines. Never push to `main` without the owner's yes.

## Forbidden outright

- Any recursive force delete, in any spelling.
- `git stash`, or any git command that throws away uncommitted work.

## Read when

| When you are about to...         | Read                          |
|----------------------------------|-------------------------------|
| Change what CI runs or publishes | .github/workflows/build.yml   |
| Change a setting or label rule   | README.md and FAQ.md          |
| Report a security problem        | SECURITY.md                   |
| Change how the image is built    | Dockerfile                    |
