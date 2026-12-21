# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

- Add initial container image, Compose runtime, project automation, CI, and smoke test scaffold.
- Make rootless Docker the safer default; and keep rootful mode as an explicit compatibility path.
- Remove Starship, btop, and HTTPie from the default image. Vivarium uses its native Zsh prompt with the `VIVARIUM_PROMPT` override, retains `htop` for process monitoring, and keeps `xh` for interactive HTTP requests and `curl` for scripts.
