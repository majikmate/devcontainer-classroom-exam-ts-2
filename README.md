# devcontainer-classroom-exam-ts

The image for classroom TypeScript exercises and exams, with the command `ts`
(Node.js). AI features are turned off, so students work without AI help;
the editor shows IntelliSense suggestions of the language service only.

**Image:** `ghcr.io/majikmate/devcontainer-classroom-exam-ts:2` · linux/amd64,
linux/arm64 ·
[release notes](https://github.com/majikmate/devcontainer-classroom-exam-ts/releases)

## Dependencies

```text
                                               Nightly Content
devcontainer-features                                  Go library of layers, compiled into devcon
  ▼
devcontainer-core:1                            22:17   Debian 13, devcon, user dev, zsh, SSH server
├── devcontainer-base:2                        23:17   + go, build-tools, node, ts, deno, prettier
│   ├── devcontainer-dev:2                     23:57   + github-cli
│   ├── devcontainer-classroom-web:2           00:07   + html-validate, classroom settings, AI off
│   └── devcontainer-classroom-web-advanced:2  00:17   + playwright-deps, html-validate, AI on
└── devcontainer-classroom-exam-ts:2           23:47   + build-tools, node, ts, AI off, IntelliSense on
```

This repository: **devcontainer-classroom-exam-ts**. Nightly checks in UTC.
Repositories: [core](https://github.com/majikmate/devcontainer-core) ·
[features](https://github.com/majikmate/devcontainer-features) ·
[base](https://github.com/majikmate/devcontainer-base) ·
[dev](https://github.com/majikmate/devcontainer-dev) ·
[classroom-web](https://github.com/majikmate/devcontainer-classroom-web) ·
[classroom-web-advanced](https://github.com/majikmate/devcontainer-classroom-web-advanced) ·
[classroom-exam-ts](https://github.com/majikmate/devcontainer-classroom-exam-ts)

## Use

Add `.devcontainer/devcontainer.json` to the exam (template) repository:

```jsonc
{
  "name": "Exam",
  "image": "ghcr.io/majikmate/devcontainer-classroom-exam-ts:2",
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
| (devcontainer-core) | Debian 13, user `dev`, zsh, locales, git settings, aliases, Pure prompt, SSH server on port 2222 | see [core](https://github.com/majikmate/devcontainer-core#content); Debian release: [`debianPin`](https://github.com/majikmate/devcontainer-core/blob/main/pkg/layers/os.go#L31-L34) |
| `build-tools` | make, gcc, g++, python3 (for native npm modules) | Debian packages of the Debian release ([`debianPin`](https://github.com/majikmate/devcontainer-core/blob/main/pkg/layers/os.go#L31-L34)) |
| `node` | nvm, Node.js, npm (no pnpm, no yarn) | Node.js 26.x LTS, the newest LTS release of the line ([`nodePin`, `nodeChannel`](https://github.com/majikmate/devcontainer-features/blob/main/node/node.go#L40-L45)) |
| `ts` | the command `ts` of [`@nimblescape/typescript`](https://www.npmjs.com/package/@nimblescape/typescript) (checks, compiles and runs TypeScript with tsc and Node.js), Tab completion in zsh and bash, VS Code extension nimblescape TypeScript | newest release ([`tsPin`](https://github.com/majikmate/devcontainer-features/blob/main/ts/ts.go#L35-L38)) |

- **No Go and no Deno**, for fast build times. The release workflow checks
  that the commands `go` and `deno` do not exist. Node.js and the build tools
  are here for the command `ts`.
- **Versions:** the features decide the lines and channels (Node.js 26, `ts`
  the newest release), not the Dockerfile
  ([rules](https://github.com/majikmate/devcontainer-features#versions)).
  When a pinned line reaches its end of life, the nightly check and the build
  fail.

## VS Code

- **Extensions:**
  [nimblescape TypeScript](https://marketplace.visualstudio.com/items?itemName=nimblescape.nimblescape-typescript),
  Prettier, Markdown preview. GitHub Pull Requests, GitHub Actions, Dev
  Containers and ESLint are removed.
- **ts:** `ts main.ts` checks `main.ts` with `tsc`, compiles it and runs it
  with Node.js. In the terminals of VS Code, `ts` uses the TypeScript of VS
  Code, so it needs no network. F5 runs a TypeScript file with the debug type
  `ts`.
- **Formatting:** Prettier formats on save with the standard Prettier style
  and 2 spaces. The Prettier extension brings its own Prettier.
- **AI features are turned off** (`chat.disableAIFeatures`, plus the settings
  for agents, inline suggestions and next edit suggestions).

  > Note for students: VS Code also turns off Copilot in your own (local) VS
  > Code after you have used this container. To use Copilot again, set
  > `chat.disableAIFeatures` to `false` in your user settings.

- **IntelliSense suggestions are on, without AI:** the suggestion popup of
  the language service appears as you type in code (not in comments and
  strings) and after trigger characters like `.`. Tab accepts a suggestion,
  Enter does not. Still off: word-based suggestions, inline suggestions (ghost
  text), parameter hints, snippets, light bulb.
- The welcome page and walkthroughs do not open; extension recommendations are
  off. The folders `.devcontainer`, `.github` and `.vscode` are hidden. A thin
  cyan line beside the selected Activity Bar icon marks the exam environment.

## Releases

- **Nightly check at 23:47 UTC** (01:47 CEST). A new version is released when an input
  changes: `.devcontainer`, `README.md`, the digest of `devcontainer-core:1`, or the
  version of a tool (Node.js, `ts`). Pending Debian updates and an age above
  7 days also lead to a new version.
- **Manual:** **Actions → Release → Run workflow**. The option `upstream` (on
  by default) first updates core; `force` releases without a change.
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
