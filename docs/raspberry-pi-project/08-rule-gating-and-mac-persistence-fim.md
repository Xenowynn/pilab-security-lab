# Section 08: Fail2Ban rule gating and Mac persistence monitoring

## Summary
- Restricted Fail2Ban rules 100100-100102 to events from the fail2ban log (`<location>fail2ban.log</location>` on base rule 100100).
- Baselined the Mac agent (001) and pushed a macOS-only FIM config from the manager to watch the LaunchDaemons/LaunchAgents folders.
- Investigated an indexer startup failure on cold boot (undervoltage). Power fix is still open.

## 1. Indexer failure and undervoltage
- Cold boot: wazuh-indexer hit the 180s start timeout (`Result: timeout`, exit 143 = SIGTERM from systemd, not an OOM kill).
- `dmesg` showed repeated "Undervoltage detected" events (14 in ~19 min); `vcgencmd get_throttled` returned `0x50000` (undervoltage and throttling occurred since boot). Temperature was ~44C, so heat is not the cause.
- First boot was I/O-bound (disk wait 62-96%). After a hard power cut and replug, the next cold boot started the indexer in 116s with 0 undervoltage events and ~0% disk wait.
- Conclusion: power is the leading explanation (moderate confidence, one data point). Not proven fixed. The supply and cable were not identified.
- Added `/etc/systemd/system/wazuh-indexer.service.d/10-timeout.conf` with `TimeoutStartSec=600` (verified: `TimeoutStartUSec=10min`). It treats the symptom only.
- Pre-session check added: `sudo dmesg -T | grep -c 'Undervoltage detected'`.

## 2. Fail2Ban rule gating
- Change: one line added to rule 100100 in `configs/wazuh/fail2ban_rules.xml`. Rules 100101/100102 inherit it through `if_sid`.
- Finding: `<location>/var/log/fail2ban\.log</location>` (full path with escape) did NOT match, in the tester or with `-l`. Cause not determined. `<location>fail2ban.log</location>` works.
- Tradeoff: substring match, so any source path containing `fail2ban.log` also matches. Acceptable for a single-host lab.
- Testing method: `wazuh-logtest -v -l <location>` with a real log line, filtered with `grep -nE 'Trying rule: 1001[0-9][0-9]|Rule 1001[0-9][0-9]'`. A control run with the original rules showed the tester itself works.
- Typed test lines did not decode because real Fail2Ban lines pad with extra spaces. Use lines taken from the real log.
- Verified live: after restart, a real ban/unban produced 100101 (level 8) and 100102 (level 3) with `location: /var/log/fail2ban.log`. Not verified live: that other sources are blocked (tested in `wazuh-logtest` only).

## 3. Mac agent (001) baseline
- Agent `macbook-pro-2019` is active, group `default`, macOS 26.7.3, no pending software updates.
- Top alerts: 34 netstat port changes (rule 533), 53 vulnerability alerts, screen lock/unlock, one rootcheck "hidden port 55555" alert (nothing listens on it; likely transient false positive, unverified).
- Listeners are routine: ControlCenter (5000/7000, AirPlay Receiver), rapportd, OneDrive, Tailscale, Adobe, and Apple `remoted` on link-local IPv6 ports (likely the source of rule 533 noise).
- Two Critical CVEs (CVE-2026-84625, CVE-2026-84520): Apple fixes them in macOS 27 only. The "Critical" score on 84520 conflicts with Apple's "local attacker" description. No 26.x fix available. Decision: no action now.

## 4. Persistence monitoring (FIM)
- Local agent FIM only watched `/etc`, `/usr/bin`, `/usr/sbin`, `/bin`, `/sbin` every 12 hours, which misses macOS persistence locations.
- Added `configs/wazuh/agent.conf` (installed at `/var/ossec/etc/shared/default/agent.conf`): `os="Darwin"` block, 600s scan, watching `/Library/LaunchDaemons`, `/Library/LaunchAgents`, `/Users/ryannguyen/Library/LaunchAgents`.
- Delivered automatically: manager regenerated `merged.mg`, agent logged `scan frequency: 600 seconds` and `Buffer agent.conf updated` with no restart.
- Verified: a test file in `~/Library/LaunchAgents` produced rule 554 ("File added to the system", level 5) at 21:56:32, in line with a 600s schedule.
- Not verified: deletion alerts, and behavior on vendor plist updates (expect modified-file noise from Adobe, Microsoft, Zoom, Google).
- MITRE mapping intended: T1543.001 (Launch Agent), T1543.004 (Launch Daemon). Not yet tagged in any rule.

## Key technical facts
- `wazuh-logtest -l <location>` sets the event location; `-v` prints rule evaluation. Default location is `stdin`.
- Shared folder files are pushed to agents, so keep backups outside `/var/ossec/etc/shared/default/`.
- `verify-agent-conf -f <file>` validates agent.conf syntax.
- Write sudo-owned files with `sudo tee`, not `>`. Globs are expanded by your own shell, so use `sudo ls <dir>` and not `sudo ls dir/*`.

## Open items
- Power supply and cable not identified; undervoltage last checked at 7 min uptime (0 events).
- Custom higher-severity rule for new files in the persistence folders (not built; built-in 554 is level 5).
- Rule 533 and rootcheck noise tuning.
- From Section 07: decoder is IPv4 only; wazuh-authd password enrollment still broken.
- Capacity baseline for MISP/Shuffle deferred, pending a clean power run.
