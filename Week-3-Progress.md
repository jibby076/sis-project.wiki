# Week 3: application, tests, CI, docs

- `reset.sh` and `push.sh` finished the script set. (PR #19)
- The CLI: `add`, `list`, `update`, `delete`, with input validation, logging
  and a transaction around every operation. (PR #20)
- 18 tests: 10 unit and 8 integration. They run inside the container with
  `./scripts/test.sh`. (PR #20)
- GitHub Actions: build, tests against a PostgreSQL service, ShellCheck and a
  Docker build. (PR #21)
- README, INSTALL and MANUAL. (PR #22)
- Release: `develop` merged into `main` (PR #23), tag `v1.0`, and the image
  pushed to Docker Hub as `latest` and `v1.0`.
- zip file and github repo submitted to blackboard

