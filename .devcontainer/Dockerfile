# SPDX-License-Identifier: MIT
# © 2026 Hannes Stauss (scalarion@nimblescape.com)
# Licensed under the MIT License. See LICENSE in the repository root for details.

# devcontainer-classroom-exam-ts-2: the base image with the exam settings and the
# block of the GitHub Copilot service, for TypeScript exams. Everything else
# comes from devcontainer-base (core, go, build-tools, node, ts, deno,
# prettier). The settings are in devcontainer.json.
#
# The layer tool devcon of devcontainer-core installs every layer.
# Layers and their arguments: https://github.com/majikmate/devcontainer-core/blob/main/docs/layers.md
FROM ghcr.io/majikmate/devcontainer-base:2

# block-copilot: points the host names of the GitHub Copilot service to 0.0.0.0
# in /etc/hosts, so inline suggestions (ghost text) and chat stay off even when
# a student turns the AI features on again. devcontainer.json runs it at every
# container start (Docker writes /etc/hosts then).
COPY --chmod=755 block-copilot /usr/local/sbin/block-copilot
