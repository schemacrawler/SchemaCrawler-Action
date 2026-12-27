# How It Works

| File | Purpose |
|------|---------|
| `action.yml` | Action definition; runs the image `schemacrawler/schemacrawler-action:{version}` |
| `Dockerfile` | Extends `schemacrawler/schemacrawler:{version}`, runs as `root` to read and write `$GITHUB_WORKSPACE`, adds the script |
| `schemacrawler.sh` | Runs `schemacrawler.Main` with the workflow's arguments and writes `SC_EXIT_STATUS` to `$GITHUB_ENV` |

The calling repository can add these to the classpath:

| Path | Purpose |
|------|---------|
| `.github/schemacrawler/config/` | Configuration such as `schemacrawler.config.properties` |
| `.github/schemacrawler/lib/` | JDBC drivers and plugin JARs |
