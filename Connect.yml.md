#  `connect.yml` – Player Join Message

The `connect.yml` file defines the **welcome message** that is shown to players when they **join the server**.

This file supports:
- Multiple lines  
- Color formatting with `&` codes  
- Clickable links (using `< >`)

---

##  Format Example

```yaml
connect:
  - "&8[&aWELCOME&8] &fWelcome to the server, &a%player%!"
  - "&7Use &b/helps &7to learn the basics."
  - "&dWebsite: <https://www.my-net.asia>"
  - "&bDiscord: <https://discord.gg/yourinvite>"
```

---

##  Notes

- `%player%` will be replaced with the **joining player’s name**
- Clickable URLs **must be inside `< >`**
- Messages are sent **only once** per join

---

##  Enable or Disable

To enable or disable the welcome message, set this in `config.yml`:

```yaml
features:
  welcome-message: true
```