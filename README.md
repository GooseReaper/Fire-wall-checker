# Fire-wall-checker

Checks whether a firewall is active on the local machine and prints the result as JSON. It works on Linux, Windows and macOS.

| OS | What it checks |
| --- | --- |
| Linux | `ufw`, `iptables`, `nftables`, `firewalld` |
| Windows | Windows Defender Firewall (`netsh advfirewall`) |
| macOS | Packet Filter rules (`pfctl`) |

## Usage

```bash
python fire_wall_checker.py
```

Example output:

```json
{
  "name": "ufw",
  "enabled": true,
  "details": ["Status: active", "..."]
}
```

The exit code is `0` when a firewall is detected and `1` when it isn't, so you can use it in scripts. Some checks need admin rights (`sudo` on Linux/macOS, an Administrator terminal on Windows) to see the rules.

## Built with

Python standard library only (`subprocess`, `platform`, `json`).
