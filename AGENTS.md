# AGENTS.md — prototypowanie/pay-prototypowy-pl

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-prototypowy-pl`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/prototypowy.pl/pay-prototypowy-pl-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
