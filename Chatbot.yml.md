#  `chatbot.yml` – Auto Chat Response System

The `chatbot.yml` file enables **automatic responses** to keywords typed in chat by players.  
It’s perfect for answering common questions, giving tips, or guiding new players.

---

##  Format Example

```yaml
chatbot:
  hello:
    - "&8[&bBOT&8] &7Hello, &a%player%&7! Need help? Use &e/helps"
  discord:
    - "&8[&bBOT&8] &7Join our community Discord: <https://discord.gg/yourinvite>"
  vote:
    - "&8[&bBOT&8] &7Vote daily and get rewards: <https://vote.site>"
```

---

##  How It Works

- If a player **types a message containing the keyword** (e.g., `hello`), the bot responds with the configured message.
- Keywords are **case-insensitive**.
- You can define **multiple lines per keyword** using a list (`-`).
- Supports:
  - `%player%` to insert player’s name
  - `<https://link>` to make links clickable
  - `&` color codes

---

##  Response Delay

Set the response delay in `config.yml` to avoid spam:

```yaml
chatbot-response-delay-ticks: 1  # 20 ticks = 1 second
```

---

## ✅ Enable or Disable

Enable or disable the feature in `config.yml`:

```yaml
features:
  auto-respond: true
```