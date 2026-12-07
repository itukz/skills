# Itukz Skills

Reusable Codex skills maintained for Itukz projects. This repository is private; authenticate with an account that can read it before cloning.

| Skill | Purpose |
| --- | --- |
| [`manifest-deploy`](skills/manifest-deploy/SKILL.md) | Prepare a new deployment or redeployment from a successful build and open a manifest PR. |
| [`itukz-implement`](skills/itukz-implement/SKILL.md) | Implement an Itukz task, validate and review it, and open a PR. |
| [`github-workflow`](skills/github-workflow/SKILL.md) | Set up stack-specific PR checks and a manual production image build for GHCR. |
| [`tukz-create-app`](skills/tukz-create-app/SKILL.md) | Take a new app from idea through Grill Me, planning, approved implementation, local testing, and a PR. |

The skills do not include project repositories, VPS credentials, SSH keys, or API tokens. `itukz-implement` needs the relevant project and task context; `manifest-deploy` needs the separate `itukz/manifest-deploy` repository and a successful build.

`tukz-create-app` uses AI Hero's [`grill-me` and `grilling` skills](https://www.aihero.dev/skills-grill-me) for the initial interview.

## Install on another device

Clone this repository with GitHub access, then copy the desired skill directories to the active Codex home. Existing installed skills should be reviewed or backed up before replacement.

```bash
git clone https://github.com/itukz/skills.git
cd skills
target="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$target"
for skill in manifest-deploy itukz-implement github-workflow tukz-create-app; do
  if [ -e "$target/$skill" ]; then
    echo "Skipping existing skill: $target/$skill"
  else
    cp -R "skills/$skill" "$target/$skill"
  fi
done
```

For PowerShell:

```powershell
git clone https://github.com/itukz/skills.git
Set-Location skills
$skillsRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME 'skills' } else { Join-Path $env:USERPROFILE '.codex\skills' }
New-Item -ItemType Directory -Path $skillsRoot -Force | Out-Null
foreach ($skillName in @('manifest-deploy', 'itukz-implement', 'github-workflow', 'tukz-create-app')) {
  $destination = Join-Path $skillsRoot $skillName
  if (Test-Path -LiteralPath $destination) {
    Write-Warning "Skipping existing skill: $destination"
  } else {
    Copy-Item -LiteralPath (Join-Path 'skills' $skillName) -Destination $destination -Recurse
  }
}
```

Start a new Codex session to discover newly installed skills. Invoke a skill by name when needed; supported slash or skill-picker syntax depends on the client.
