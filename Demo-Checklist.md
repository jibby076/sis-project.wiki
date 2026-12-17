# Demo Checklist

1. `./scripts/reset.sh -y` (clean start), then `./scripts/start.sh`
2. `./scripts/start.sh` again to show it is safe to repeat
3. `./scripts/status.sh`
4. `./sis add --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@school.edu`
5. `./sis list`
6. `./sis update --id 1001 --email ali.yilmaz@school.edu`
7. `./sis add` with a bad email, to show validation
8. `./sis delete --id 1001`
9. `./scripts/test.sh`
10. `docker exec sis-app cat /tmp/sis.log`
11. `./scripts/stop.sh`, then `./scripts/start.sh`, then `./sis list` to show the
    volume kept the data

Be ready to explain: the network, the volume, why the app finds the database by
name, what a transaction is, and why queries use parameters.
