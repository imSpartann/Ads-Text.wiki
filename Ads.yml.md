#  `ads.yml` – Broadcast Message Configuration

The `ads.yml` file controls the **automated broadcast messages** that appear at set intervals for all online players.

Each message can support:
- Multiple lines
- Clickable links (wrapped in `<` and `>`)
- Color codes using `&` (e.g., `&a` for green)

---

##  Format Example

```yaml
ads:
  - "&eNeed help? &aType &f/helps &afor server commands!"
  - "&dVisit our website: <https://www.my-net.asia>"
  - "&6Vote for rewards: <https://minecraftservers.org/vote>"
  - "&bJoin our Discord: <https://discord.gg/yourinvite>"
```

---

## 💡 Tips

- To use **multiple lines**, just add more list items (`-`) under `ads:`.
- Clickable links must be **enclosed in `<` and `>`** to open in the player’s browser.
- Supports all Minecraft formatting codes using `&`.

---

##  Broadcast Timing

The time between broadcasts is controlled by `interval-minutes:` in `config.yml`. Example:

```yaml
interval-minutes: 10
```

This means a random message from `ads.yml` will be shown every 10 minutes.