# Problems and Fixes

Things that went wrong, and what fixed them.

## Setup

- Ubuntu did not install through WSL at first. `wsl --update` and then
  `wsl --install -d Ubuntu` sorted it out.
- `docker` was not found inside Ubuntu. I had to turn on WSL integration for
  Ubuntu in Docker Desktop.
- An "npipe" error when building meant Docker Desktop was not running.

## Git and GitHub

- Pasting multi-line commands into the terminal kept breaking them. Now I use
  single-line commands and create files with nano.
- I once committed on `develop` by mistake. The branch is protected, so the
  push failed. I moved the commit to a feature branch and merged it by PR (#18).
- `gh project link` did not accept `@me`, so I used my username. My board is
  project number 2.

## Docker and C++

- The first Docker build failed because `CMakeLists.txt` did not exist yet.
- I pasted `main.cpp` twice by accident and got compile errors.
- libpqxx 7.10 on my laptop warned that `exec0()` is deprecated, so I use
  `exec()`.
- On my laptop (newer compiler and libpqxx) the program crashes with
  "double free" after a connection error. The same crash made the first CI run
  fail on `ubuntu-latest`. Pinning the workflow to `ubuntu-24.04`, the same
  base as my Docker image, fixed CI. I do not know the exact cause, so I run
  and test everything in the container.
