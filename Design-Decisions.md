# Design Decisions

- **Multi-stage Dockerfile.** The first stage has the compiler and `-dev`
  packages. The second stage only gets the finished binaries, so the final
  image stays small. It runs as a non-root user.
- **Private network, container names.** The app reaches the database at
  `sis-postgres`. No ports are published, so the database is not exposed.
- **Named volume.** Students survive `stop.sh`. Only `reset.sh` deletes them.
- **`pg_isready` over TCP.** While the PostgreSQL image initializes, a
  temporary server listens only on a local socket. Checking over TCP avoids
  declaring it ready too early.
- **Settings in `.env`.** Container names, password and image name are never
  hard-coded. The app reads its database settings from environment variables.
- **Parameterized queries.** Values go in as `$1, $2`, never into the SQL text.
- **One transaction per operation.** An update runs several statements in one
  transaction, so a duplicate email rolls back the whole update.
- **Validation first.** Bad input is rejected before the database is touched.
- **Own tiny test runner.** No external framework, so the image and CI stay
  simple.
