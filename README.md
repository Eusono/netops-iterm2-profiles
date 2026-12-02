# iTerm2 NetOps Profiles

This repo sets up Cisco and Fortinet highlighting profiles in iTerm2, automatic SSH session logging, and an `fzf` device picker (`s`) for network gear.

When you run `ssh`, a small ZSH wrapper checks the hostname against your naming patterns, switches iTerm2 to the matching `Cisco` or `Fortinet` profile, sets the tab title, and logs output to `~/.ssh/logs/`. When you exit the session, it switches back to your `Default` profile.

## What's included

- `profiles/Cisco.json`: Highlighting triggers for IOS, IOS-XE, and NX-OS (interfaces, BGP/OSPF/EIGRP neighbors, syslog messages, image filenames, status changes, and destructive commands like `write erase`, `delete`, and `format`).
- `profiles/Fortinet.json`: Highlighting triggers for FortiOS (prompts and VDOMs, interfaces, HA and SD-WAN states, IPs/MACs, and destructive commands like `delete`, `reboot`, `shutdown`, and `factoryreset`).
- `install.sh`: Installs the profiles, enables iTerm2 profile switching, installs `fzf` if needed, and adds the `ssh()` wrapper and `s` picker to `~/.zshrc`.

## Prerequisites

- macOS with [iTerm2](https://iterm2.com/)
- [Homebrew](https://brew.sh/) (used to install `fzf` if it is not already installed)

## Install

```zsh
git clone https://github.com/Eusono/netops-iterm2-profiles.git
cd netops-iterm2-profiles
./install.sh
source ~/.zshrc
```

Other flags:

```zsh
./install.sh --defaults   # non-interactive install using the default regexes and logging enabled
./install.sh --uninstall  # remove the ~/.zshrc block and DynamicProfiles file
```

### What `install.sh` changes

1. Checks for Homebrew and installs `fzf` if it is missing.
2. Enables OSC 50 profile switching in iTerm2 (`PreventEscapeSequenceChangeProfile = false`).
3. Writes `profiles/Cisco.json` and `profiles/Fortinet.json` to `~/Library/Application Support/iTerm2/DynamicProfiles/netops-iterm2-profiles.json` (or updates them in `~/Library/Preferences/com.googlecode.iterm2.plist` if they already exist).
4. Backs up `~/.zshrc` to `~/.zshrc.bak.<timestamp>` and appends a managed `# >>> netops-iterm2-profiles >>>` block containing the regexes, `ssh()` wrapper, and `ssh_selector` (`s`) alias.

### Default hostname regexes

The installer comes with generic starting patterns (hostnames containing `nac` stay on `Default`):

- Fortinet: `(fw|fgt|fmg|faz|fac|forti)`
- Cisco: `(sw|rt|rtr|core|dist|agg|wan|isr|asr|c9[0-9]{3}|n[3579]k)`

You'll definitely want to adjust these based on your fleet. You can enter your own patterns during interactive install, or set `NETOPS_FORTINET_REGEX` and `NETOPS_CISCO_REGEX` in your environment or a local `.netops.env` file.

## Usage

- `s` opens `fzf` against all `Host` entries in `~/.ssh/config`, `~/.ssh/session-manager`, and `~/.ssh/config.d/*`, then runs `ssh` on the device you pick.
- `ssh <host>` switches to the `Cisco` or `Fortinet` profile automatically when the hostname matches, writes a log to `~/.ssh/logs/<host>_<YYYY-MM-DD>.log`, and reverts to `Default` on `exit`.

## Manual setup

If you do not want to run `install.sh`:

1. Install `fzf` with `brew install fzf`.
2. In iTerm2, open Settings (`Cmd + ,`), go to **Advanced**, search for `escape`, and set **"Prevent control sequences from changing the current profile?"** to **No**.
3. Go to **Settings > Profiles > Other Actions... > Import JSON Profiles...** and import `profiles/Cisco.json` and `profiles/Fortinet.json`.
4. Copy the `ssh()` function and `ssh_selector()` block from `install.sh` into `~/.zshrc`, adjust `NETOPS_FORTINET_REGEX` and `NETOPS_CISCO_REGEX` for your fleet, and run `source ~/.zshrc`.
