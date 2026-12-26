# Dev Container

A lightweight Ubuntu Docker development environment with Zsh, Git, Vim, build tools and passwordless sudo.

**Tool** · 2025 · Docker · Shell · MIT · Archived

## Overview

A small, general-purpose development container: Ubuntu 22.04 with a non-root user, Zsh as the shell and common command-line tools. Your project folder and SSH keys are mounted in, so work happens inside the container while files stay on your machine.

Superseded by [claude-code-devcontainer-template](https://github.com/ghadj/claude-code-devcontainer-template), which adds filesystem isolation and a default-deny network firewall.

## Getting started

### Requirements

- [Docker](https://docs.docker.com/get-docker/)

### Build

```bash
./build.sh                                        # user devuser, email dev@example.com
./build.sh "your_username" "your_email@example.com"
```

The username and email set up the container user and its Git identity.

### Run

```bash
./run.sh                    # user devuser
./run.sh "your_username"    # must match the username used to build
```

`run.sh` mounts `./Project` (created if missing) at `~/Project` in the container, and your `~/.ssh` folder read-only.

## Repository structure

```
Dockerfile                          the image: Ubuntu 22.04, user, tools
build.sh                            builds the image with your user and email
run.sh                              runs it with the project folder and SSH keys mounted
.github/workflows/docker-image.yml  builds the image on every push
.dockerignore                       files left out of the build
```

## Context

Developed in 2025 as a personal project.

## License

[MIT](LICENSE) © 2025 Georgios Hadjiantonis
