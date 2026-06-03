# Primnox Extensions

Welcome to the community extensions repository for Primnox!

## 🚀 The Platform
Primnox isn't just an app, it's an orchestrator. We're building a unified API so the community can build their own custom "skills" or extensions. Basically, we provide the core engine and the screen-scraping pipeline, and the community can build whatever niche integrations they want. This makes the ecosystem infinitely scalable! 😤

## 🛡️ The Sandboxing
Community extensions run in a sandboxed environment, but they are incredibly powerful. Extensions can register custom triggers—like hotkeys, screen state changes, or voice commands—to hook straight into the main Primnox core.

## 🛒 The Marketplace
Developers can write a simple `manifest.json` and a Python script, publish it, and anyone can load it into their local Primnox workspace with just one click.

---

### 🛠️ Directory Structure

* `/backend` - Python plugins, new AI skills, and backend integrations.
* `/frontend` - React components, custom themes, and UI modules.

### Contributing

Feel free to fork this repository, add your own custom Primnox extensions, and submit a pull request!

---

## 🔮 Coming Soon

The Primnox extensions platform is evolving rapidly. Here is a sneak peek at what we're working on:
- **Global Keybinding API**: Map custom multi-key combinations directly to your extension logic.
- **Vision Modifiers**: Inject custom computer vision overlays and filters straight into the screen-scraping pipeline.
- **App-Specific Context Triggers**: Extensions that dynamically activate or sleep based on which application the user is currently focused on.
- **Extension Sandboxing V2**: Enhanced security constraints ensuring complete isolation between plugins.
- **In-App Marketplace UI**: Browse, download, and manage community extensions directly inside the Primnox dashboard!
