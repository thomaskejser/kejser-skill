---
name: docker
description: How a project organises Docker images: few images with the role chosen at run time, a docker/ folder holding only what builds and runs the container, builds from the project root, Arm64 preferred. Use whenever creating or changing a Dockerfile, a docker/ folder, or container deploy scripts.
---

# Docker

How a project organises its container images.

- Docker containers live in the repo root under `docker/`

## Few images with more functionality

- The same docker container can be used for multiple programs
- Startup parameters or environment bvariables determine behaviour of the image when it starts

## `docker/` holds only the container

- the `docker/` folder contains only stuff needed for the container to build
  - The application it runs is stored outside this folder
- `docker/` holds:
  - the `Dockerfile` and its `Dockerfile.dockerignore`;
  - files the image installs (e.g. `install-extensions.sql`);
  - the deploy scripts, in `docker/deploy/`;
  - a run script
  - a `README.md` on building, running and deploying the image.
- The application the image runs lives outside `docker/`, in its own top-level folders
- If more than one docker container is needed for the repo, each receives a subfolder under `docker/`

## Building

- Build from the project root, so the Dockerfile can `COPY` the application folders:

  ```sh
  docker build -f docker/Dockerfile -t <project> .
  ```

- `docker/Dockerfile.dockerignore` keeps the root build context small.
  Docker reads it because it sits next to the Dockerfile with that name.

## Arm64 over Intel

When building for the cloud, prefer docker images that run on Arm64.

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
