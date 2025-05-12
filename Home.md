#  Ads-Text Plugin Wiki

**Ads-Text** is a lightweight, user-friendly plugin for Minecraft servers running Paper or Spigot. It allows you to:
- Broadcast scheduled messages to all players  
- Send custom welcome messages to players when they join  
- Automatically respond to keywords in chat  

Easy to configure, reloadable without server restart, and supports clickable links using `<http://your.link>` format.

> 🔗 [GitHub Repository](https://github.com/imSpartann/Ads-Text)  
> 🌐 [Spigot Page](https://www.spigotmc.org/resources/ads-text.124798/)

---

##  Features

- ✅ Auto-broadcast messages (`ads.yml`)
- ✅ Welcome message on join (`connect.yml`)
- ✅ Smart chat auto-response (`chatbot.yml`)
- ✅ Reload config with `/ads reload`
- ✅ Supports clickable web links (`<https://your.site>`)

---

## 📂 Configuration Files

| File         | Description                                                   |
|--------------|---------------------------------------------------------------|
| `config.yml` | Toggles features and sets broadcast interval/chatbot delay    |
| `ads.yml`    | Messages to broadcast on a schedule                           |
| `connect.yml`| Welcome message shown to players when they join the server    |
| `chatbot.yml`| Keywords and automatic responses for the chat system          |

### Example `config.yml`

```yaml
features:
  ads: true
  welcome-message: true
  auto-respond: true

interval-minutes: 10

chatbot-response-delay-ticks: 1 # 20 ticks = 1 second
```

---

## 💬 Commands

| Command         | Description                     | Permission        |
|-----------------|---------------------------------|-------------------|
| `/ads reload`   | Reloads all plugin configurations | `adstext.reload` |

---

##  Permissions

```yaml
adstext.reload:
  description: Allows use of /ads reload
  default: op
```

---

##  Installation Guide

1. **Download** the plugin jar from Spigot or GitHub Releases.
2. **Place** the file into your `/plugins` folder.
3. **Start** the server to generate default config files.
4. **Edit** the YAML files to customize messages and behaviors.
5. Use `/ads reload` to apply changes without restarting (note: toggling features still requires restart).

---

## 🧾 Requirements

- ✅ Minecraft Server: **Paper or Spigot 1.21.x**
- ✅ Java Version: **Java 21+**

---

## ❤️ Support the Project

If you enjoy using **Ads-Text**, please consider:
- ⭐ Leaving a **5-star review** on [Spigot](https://www.spigotmc.org/resources/ads-text.124798/)
- 📝 Submitting ideas or issues on [GitHub Issues](https://github.com/imSpartann/Ads-Text/issues)