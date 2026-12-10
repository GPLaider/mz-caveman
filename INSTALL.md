# Install MZ Caveman

Official: [GPLaider/mz-caveman](https://github.com/GPLaider/mz-caveman)

## Modes

| Invoke | Mode |
|--------|------|
| `/mz` `$mz` | default |
| `/mzu` `$mzu` | ultra short+funny |
| `/mze` `$mze` | extreme spam |
| `stop mz` / `mz off` / `normal mode` | off |

Codex: use **`$name`**, not slash.

## macOS / Linux (Bash — user-global)

```bash
REPO="https://raw.githubusercontent.com/GPLaider/mz-caveman/main"

# Grok
for n in mz-caveman mz mzu mze; do
  mkdir -p "$HOME/.grok/skills/$n"
  curl -fsSL "$REPO/skills/$n/SKILL.md" -o "$HOME/.grok/skills/$n/SKILL.md"
done

# Codex
for n in mz-caveman mz mzu mze; do
  mkdir -p "$HOME/.codex/skills/$n/agents"
  curl -fsSL "$REPO/skills/$n/SKILL.md" -o "$HOME/.codex/skills/$n/SKILL.md"
done
curl -fsSL "$REPO/agents/openai.yaml" -o "$HOME/.codex/skills/mz-caveman/agents/openai.yaml"
for n in mz mzu mze; do
  curl -fsSL "$REPO/skills/$n/agents/openai.yaml" -o "$HOME/.codex/skills/$n/agents/openai.yaml"
done
```

### Uninstall (macOS / Linux)

```bash
for n in mz-caveman mz mzu mze; do
  rm -rf "$HOME/.grok/skills/$n" "$HOME/.codex/skills/$n"
done
```

## Windows (PowerShell) — Grok (user-global)

```powershell
$repo = "https://raw.githubusercontent.com/GPLaider/mz-caveman/main"
foreach ($n in @("mz-caveman","mz","mzu","mze")) {
  $d = "$env:USERPROFILE\.grok\skills\$n"
  New-Item -ItemType Directory -Force -Path $d | Out-Null
  Invoke-WebRequest -Uri "$repo/skills/$n/SKILL.md" -OutFile "$d\SKILL.md" -UseBasicParsing
}
```

## Windows (PowerShell) — Codex (user-global)

```powershell
$repo = "https://raw.githubusercontent.com/GPLaider/mz-caveman/main"
$base = "$env:USERPROFILE\.codex\skills"
foreach ($n in @("mz-caveman","mz","mzu","mze")) {
  New-Item -ItemType Directory -Force -Path "$base\$n\agents" | Out-Null
  Invoke-WebRequest -Uri "$repo/skills/$n/SKILL.md" -OutFile "$base\$n\SKILL.md" -UseBasicParsing
}
Invoke-WebRequest -Uri "$repo/agents/openai.yaml" -OutFile "$base\mz-caveman\agents\openai.yaml" -UseBasicParsing
foreach ($n in @("mz","mzu","mze")) {
  Invoke-WebRequest -Uri "$repo/skills/$n/agents/openai.yaml" -OutFile "$base\$n\agents\openai.yaml" -UseBasicParsing
}
```

## Uninstall (Windows PowerShell)

```powershell
foreach ($n in @("mz-caveman","mz","mzu","mze")) {
  Remove-Item -Recurse -Force "$env:USERPROFILE\.grok\skills\$n" -ErrorAction SilentlyContinue
  Remove-Item -Recurse -Force "$env:USERPROFILE\.codex\skills\$n" -ErrorAction SilentlyContinue
}
```
