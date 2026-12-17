# Week 2: Docker and Bash

Goal for the week: containers and orchestration scripts.

- `.env.example` holds every setting (names, database user, password, image).
  The real `.env` is git-ignored. (PR #14)
- Multi-stage Dockerfile and a minimal C++ program that connects to PostgreSQL.
  (PR #15)
- `start.sh`, `stop.sh`, `status.sh`: private network, named volume, official
  PostgreSQL image, `pg_isready` wait, `set -euo pipefail`, a `trap`, and safe
  to run twice. ShellCheck is clean. (PR #16)
- First image pushed to Docker Hub, public.
- The `students` table is created on startup. (PR #17, small fix in #18)

The test that made me confident: the app container connected to the database
container by name over the private network.
