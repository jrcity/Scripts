# Linux Utility & Maintenance Scripts

A collection of standalone **Bash scripts** for Linux system maintenance, SSD health monitoring, swap tuning, cleanup, and GNOME/Orchis desktop theming.

---

## Included Scripts

| Script | Purpose |
| :--- | :--- |
| `ssd-maintenance` | Automated SSD maintenance routine (requires `sudo` / root) |
| `ssd-monitor` | SSD health and diagnostics monitor |
| `swap-optimizer` | Swap configuration and memory tuning utility |
| `system-cleaner` | General Linux system cleanup helper |
| `Orchis-theme` | Orchis desktop theme installer/setup script |
| `theme-setup` | Desktop theme setup utility (includes basic error checks & warning suppression) |
| `theme-setup-with-extensions` | Extended theme setup including desktop extensions |

---

## Usage

Make a script executable and inspect it before running:

```bash
chmod +x <script-name>
./<script-name>
```

Scripts that modify system-level settings or disks (such as `ssd-maintenance`) check for root privileges and should be run with `sudo`:

```bash
sudo ./ssd-maintenance
```

> **Note:** Always review shell scripts before running them with elevated (`sudo`) permissions on your machine.
