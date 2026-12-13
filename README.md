# devcontainer-classroom-exam-ts-2

The image for classroom TypeScript exercises and exams, with the command `ts`
(Node.js). AI features are turned off and the GitHub Copilot service is
blocked in the container, so students work without AI help, even when they
turn the AI settings on again; the editor shows IntelliSense suggestions of
the language service only.

**Image:** `ghcr.io/majikmate/devcontainer-classroom-exam-ts-2:2` · linux/amd64,
linux/arm64 ·
[release notes](https://github.com/majikmate/devcontainer-classroom-exam-ts-2/releases)

## Dependencies

```text
                                               Nightly Content
devcontainer-features                                  Go library of layers, compiled into devcon
  ▼
devcontainer-core:1                            22:17   Debian 13, devcon, user dev, zsh, SSH server
└── devcontainer-base:2                        23:17   + go, build-tools, node, ts, deno, prettier
    ├── devcontainer-classroom-exam-ts-2:2     23:47   + Copilot service blocked, AI off, IntelliSense on
    ├── devcontainer-dev:2                     23:57   + github-cli
    ├── devcontainer-classroom-web:2           00:07   + html-validate, classroom settings, AI off
    └── devcontainer-classroom-web-advanced:2  00:17   + playwright-deps, html-validate, AI on
```

This repository: **devcontainer-classroom-exam-ts-2**. Nightly checks in UTC.
Repositories: [core](https://github.com/majikmate/devcontainer-core) ·
[features](https://github.com/majikmate/devcontainer-features) ·
[base](https://github.com/majikmate/devcontainer-base) ·
[dev](https://github.com/majikmate/devcontainer-dev) ·
[classroom-web](https://github.com/majikmate/devcontainer-classroom-web) ·
[classroom-web-advanced](https://github.com/majikmate/devcontainer-classroom-web-advanced) ·
[classroom-exam-ts-2](https://github.com/majikmate/devcontainer-classroom-exam-ts-2)

## Use

Add `.devcontainer/devcontainer.json` to the exam (template) repository:

```jsonc
{
  "name": "Exam",
  "image": "ghcr.io/majikmate/devcontainer-classroom-exam-ts-2:2",
}
```

- `:2` receives all compatible updates (new versions of Node.js 26.x and
  `ts`, security updates).
- A full version (for example `:2.0.6`) stays available until five newer
  releases exist; only the newest 5 releases are kept.
  Use it when the image must not change during an exam period.

## Content

| Layer | Content | Version |
| ----- | ------- | ------- |
| (devcontainer-base) | Debian 13, user `dev`, zsh, SSH server on port 2222 (core); Go, build tools, Node.js, the command `ts`, Deno, Prettier | see [base](https://github.com/majikmate/devcontainer-base#content) |
| `block-copilot` | script that blocks the GitHub Copilot service in `/etc/hosts` at every container start ([`.devcontainer/block-copilot`](.devcontainer/block-copilot)) | this repository |

- **Everything except the exam settings comes from devcontainer-base.** The
  command `ts` (`@nimblescape/typescript`) checks, compiles and runs
  TypeScript with tsc and Node.js.
- **Versions:** the features decide the lines and channels (Node.js 26, `ts`
  the newest release), not the Dockerfile
  ([rules](https://github.com/majikmate/devcontainer-features#versions)).
  When a pinned line reaches its end of life, the nightly check and the build
  fail.

## VS Code

- **Extensions:**
  [nimblescape TypeScript](https://marketplace.visualstudio.com/items?itemName=nimblescape.nimblescape-typescript),
  Prettier, Markdown preview, and the extensions of devcontainer-base (Go,
  Deno (turned off), PlantUML, Mindbug, Comment Links, PDF viewer). GitHub
  Pull Requests, GitHub Actions, Dev Containers and ESLint are removed.
- **ts:** `ts main.ts` checks `main.ts` with `tsc`, compiles it and runs it
  with Node.js. In the terminals of VS Code, `ts` uses the TypeScript of VS
  Code, so it needs no network. F5 runs a TypeScript file with the debug type
  `ts`.
- **Formatting:** Prettier formats on save with the standard Prettier style
  and 2 spaces, with the same Prettier as the terminal (layer `prettier` of
  devcontainer-base).
- **AI features are turned off** (`chat.disableAIFeatures`, plus the settings
  for agents, inline suggestions and next edit suggestions).

  > Note for students: VS Code also turns off Copilot in your own (local) VS
  > Code after you have used this container. To use Copilot again, set
  > `chat.disableAIFeatures` to `false` in your user settings.

- **The GitHub Copilot service is blocked in the container.** Students can
  change every VS Code setting, so the settings alone do not stop inline
  suggestions (ghost text). VS Code runs Copilot in the container, and
  `onCreateCommand` and `postStartCommand` run
  [`block-copilot`](.devcontainer/block-copilot), which points the host names
  of the Copilot service (`*.githubcopilot.com` of the plans individual,
  business and enterprise, and the Copilot hosts on `githubusercontent.com`)
  to `0.0.0.0` in `/etc/hosts`. Copilot then gets no suggestions, even when a
  student turns it on again. GitHub (git, sign-in) stays reachable. Limits:
  - Students keep `sudo` and can remove the block.
  - In the desktop VS Code, the setting `remote.extensionKind` can move
    Copilot to the student's computer, where the block does not apply. The
    Codespaces web client (in a browser locked to the codespace, for example
    Safe Exam Browser) cannot run Copilot outside the container.
  - The setting `http.proxy` can route Copilot around the block.
  - `/etc/hosts` has no wildcards: a new Copilot host name needs a new
    line in `block-copilot`.

  A network firewall of the school that blocks `*.githubcopilot.com` closes
  all of these gaps.

- **IntelliSense suggestions are on, without AI:** the suggestion popup of
  the language service appears as you type in code (not in comments and
  strings) and after trigger characters like `.`. Tab accepts a suggestion,
  Enter does not. Still off: word-based suggestions, inline suggestions (ghost
  text), parameter hints, snippets, light bulb.
- The welcome page and walkthroughs do not open; extension recommendations are
  off. The folders `.devcontainer`, `.github` and `.vscode` are hidden. The
  status bar is cyan, so an exam environment is easy to recognize.

## Releases

- **Nightly check at 23:47 UTC** (01:47 CEST), 30 minutes after
  devcontainer-base. A new version is released when an input changes:
  `.devcontainer`, `README.md`, the digest of `devcontainer-base:2`, or the
  version of a tool. Pending Debian updates and an age above 7 days also lead
  to a new version.
- **Manual:** **Actions → Release → Run workflow**. The option `upstream` (on
  by default) first updates devcontainer-base (which first updates core);
  `force` releases without a change.
- **Pull requests** build and test both architectures and publish nothing.
- **Kept versions:** the newest 5 releases and the tags `2`, `2.x` and
  `latest`. Older releases are deleted after every release run, and workflow
  runs after 30 days. **Actions → Prune** lists or deletes them at once; the
  scope `all-but-newest` keeps only the newest release and the newest run of
  each workflow.

Rules: [Releases](https://github.com/majikmate/devcontainer-core#releases).

## Change the image

Change `.devcontainer/` or `README.md` through a pull request and consider the
effect on the students. After the merge, the new image is released
automatically (GitHub shows the README of the newest image on the package
page).

---

© 2026 Hannes Stauss (scalarion@nimblescape.com) · [MIT License](LICENSE).
