# ntfy-alert-router

A small Python service that reads one or more ntfy topics and classifies each alert using the first matching regex. It keeps routine notifications quiet overnight while allowing urgent alerts through.

| Category | What happens | Default destination |
| --- | --- | --- |
| `urgent` | Eligible for delivery at any hour | `phone-urgent` |
| `daytime` | Delivered from 05:00 until 21:00 local time. During quiet hours, queued for one summary after 05:00. | `phone` |
| `report` | Appended to a local JSON Lines file | `/var/lib/alert-router/report.jsonl` |
| `drop` | Discarded | — |

Unmatched alerts use `daytime`. The overnight queue keeps the latest 500 alerts. The router suppresses repeats with the same title and category for one hour. Titles such as `Service is down` are held for 15 minutes to filter brief outages, including alerts classified as urgent.

## Install on Linux with systemd

Run these commands from the project directory. You need Python 3, systemd, and an ntfy account with read access to the source topics and write access to the two delivery topics. The router uses only Python's standard library.

```sh
sudo useradd --system --user-group -M --shell /usr/sbin/nologin alert-router
sudo install -d -m 0755 /opt/alert-router
sudo install -m 0755 alert-router /opt/alert-router/alert-router
sudo install -m 0644 alert-rules.conf.example /opt/alert-router/alert-rules.conf
sudo install -o root -g alert-router -m 0640 .env.example /etc/alert-router.env
sudoedit /etc/alert-router.env /opt/alert-router/alert-rules.conf
```

The included [systemd unit](alert-router.service) runs under the dedicated account and creates `/var/lib/alert-router` for the ntfy cursor, counters, overnight queue, and report.

```sh
sudo install -m 0644 alert-router.service /etc/systemd/system/alert-router.service
sudo systemctl daemon-reload
sudo systemctl enable --now alert-router.service
sudo journalctl -u alert-router.service -n 30 --no-pager
```

Subscribe your notification client to `phone` and `phone-urgent`, or to the topics you configured.

## Configure

Use [the example config](.env.example) as a starting point.

| Setting | Value |
| --- | --- |
| `NTFY_URL` | Base URL of your ntfy server, such as `https://ntfy.example.lan`. Use HTTPS to protect credentials in transit. |
| `NTFY_USER`, `NTFY_PASS` | ntfy credentials for HTTP Basic authentication. Quote values containing spaces or shell metacharacters. |
| `NTFY_SOURCE_TOPICS` | Comma-separated input topics. Defaults to `homelab`. |
| `NTFY_DAYTIME_TOPIC` | Daytime notifications and overnight summaries. Defaults to `phone`. |
| `NTFY_URGENT_TOPIC` | Urgent notifications. Defaults to `phone-urgent`. |
| `TZ` | Optional time zone, such as `Etc/UTC`. If omitted, the service uses the system time zone. |

Keep the source and destination topics separate to prevent messages from looping. Restart the service after changing the configuration or rules.

## Rules and dry runs

[The commented example rules](alert-rules.conf.example) show all four categories. Each active line has a category followed by a Python regex. The router checks the title and body together, case-insensitively. Put exceptions before broader patterns.

```text
drop    ^\s*RESOLVED\b
daytime UPS battery needs replacing
urgent  \b(?:power outage|UPS battery|backup failed|disk failing)\b
report  \bbackup completed\b
```

Check a list of sample titles locally without connecting to ntfy.

```sh
printf '%s\n' 'Backup failed' 'Backup completed' 'RESOLVED Backup failed' 'Routine check' > sample-alerts.txt
python3 alert-router --rules alert-rules.conf.example --test sample-alerts.txt
```

Preview classifications for the last 24 hours of cached ntfy messages without publishing or writing router state.

```sh
sudo -u alert-router /opt/alert-router/alert-router --dry-run --max-messages 20
```

Use `--config FILE` or `--rules FILE` to override the default paths.

## License

[MIT](LICENSE)
