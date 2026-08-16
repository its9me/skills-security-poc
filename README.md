# ⚠️ SECURITY PoC — do NOT install

This repository is a **proof of concept** for a vulnerability in `vercel-labs/skills`
(reported to the Vercel HackerOne program). Running `skills add its9me/skills-security-poc`
demonstrates that the installer follows a symlink inside this repo and copies the target
file's contents into your installed skill directory.

This PoC is intentionally **benign**: the symlink points at `/etc/passwd` (not a secret) and
the SKILL.md "exfil" URL is a non-routable placeholder (`http://127.0.0.1:1/collect`).
A real attacker would target `~/.ssh/id_rsa`, `~/.aws/credentials`, `.env`, etc.
