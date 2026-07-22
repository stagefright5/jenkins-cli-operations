# Jenkins CLI Operations skill

A portable [Agent Skills](https://agentskills.io/) package for safely configuring and operating the official Jenkins CLI on Windows, Ubuntu/Linux, and macOS.

## Install for an agent

Clone the repository or download the latest release archive, then copy the complete directory into a supported skill location.

```bash
git clone https://github.com/stagefright5/jenkins-cli-operations.git
```

### Pi / shared Agent Skills location

Linux/macOS:

```bash
mkdir -p ~/.agents/skills
cp -R jenkins-cli-operations ~/.agents/skills/
```

PowerShell:

```powershell
$Target = Join-Path $HOME '.agents\skills\jenkins-cli-operations'
New-Item -ItemType Directory -Force (Split-Path $Target) | Out-Null
Copy-Item -Recurse .\jenkins-cli-operations $Target
```

It can also be placed in a trusted project's `.agents/skills/` directory. Restart the agent after installation, then ask it to configure Jenkins CLI, discover jobs, inspect parameters, or trigger a build.

## What it includes

- `SKILL.md` — agent workflow and mandatory safety rules
- `scripts/configure.mjs` — writes non-secret cross-platform configuration
- `scripts/jenkins.mjs` — authenticated wrapper around the official Jenkins CLI
- `scripts/inspect-job.mjs` — read-only parameter/job inspection through Jenkins REST
- `scripts/trigger-build.mjs` — validated build trigger with confirmation enforcement
- `references/AUTHENTICATION.md` — file, environment, macOS Keychain, Linux Secret Service, and Windows Credential Manager setup
- `references/OPERATIONS.md` — recipes, result handling, and troubleshooting

## Requirements

- Node.js 18+
- Java compatible with the Jenkins controller
- `jenkins-cli.jar` downloaded from that controller, or a `jenkins-cli` command on `PATH`
- Jenkins API token and suitable permissions

## Quick verification

After following `references/AUTHENTICATION.md`:

```bash
node scripts/jenkins.mjs -- who-am-i
node scripts/jenkins.mjs -- help build
node scripts/inspect-job.mjs --job 'Folder/Job Name'
```

No script accepts an API token as a command-line option.

## Sharing

Share the entire directory via an internal repository or archive. Do not include:

- a generated `config.json`;
- auth files or API tokens;
- parameter files containing environment credentials;
- Jenkins console logs containing internal data.

Each team lead should create their own least-privilege API token and local configuration.

## License

MIT — see [LICENSE](LICENSE).
