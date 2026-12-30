# javascript

<!-- docs:configuration:a90a6d62 -->
## Configuration

Runtime settings are read from configuration files and environment variables.

- Put local overrides in the untracked configuration file.
- Prefer environment variables in CI and production.
- Restart the process after changing connection settings.
<!-- /docs:configuration:a90a6d62 -->

<!-- docs:faq:1e92a689 -->
## FAQ

If something does not work on the first try, start with the checks below.

- Configuration is ignored: confirm the file path and the override order.
- Tests fail locally but pass in CI: check tool versions and environment variables.
<!-- /docs:faq:1e92a689 -->
