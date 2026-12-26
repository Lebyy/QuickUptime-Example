<h1 align="center">QuickUptime Discord.js Example</h1>
<p align="center">
  <img src="assets/banner.svg" alt="QuickUptime Example banner: a discord.js bot example for the quickuptime package" width="100%">
</p>
<p align="center">
  <a href="https://github.com/Lebyy/QuickUptime-Example/blob/master/package.json"><img alt="Version 1.0.0" src="https://img.shields.io/badge/version-1.0.0-blue?style=for-the-badge"></a>
  <a href="https://github.com/Lebyy/QuickUptime-Example/blob/master/LICENSE"><img alt="License: AGPL 3.0" src="https://img.shields.io/github/license/Lebyy/QuickUptime-Example?style=for-the-badge"></a>
  <a href="https://github.com/discordjs/discord.js"><img alt="discord.js 12" src="https://img.shields.io/badge/discord.js-12-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
  <a href="https://github.com/Lebyy/quickuptime"><img alt="quickuptime package" src="https://img.shields.io/npm/v/quickuptime?style=for-the-badge"></a>
</p>

A discord.js bot example for the [quickuptime](https://github.com/Lebyy/quickuptime) package. Each user can add URLs, configure an interval, and let the bot ping those URLs.

## 🧭 How it works

<p align="center">
  <img src="assets/flow.svg" alt="Command flow: a Discord command goes to a command handler, then to the QuickUptime client, then to the stored URL list, then to the target sites." width="100%">
</p>

## ⚙️ Setup

1. Install dependencies with `npm install`.
2. Put your Discord bot token in `token.json` under the `token` key.
3. Set the command prefix in `config.json`.
4. Start the bot with `npm start`.

The package uses `discord.js` 12 and `quickuptime`; both are listed in `package.json`.

## 💬 Commands

- `add` adds a URL to your list.
- `remove` removes one URL.
- `removeall` clears all of your URLs.
- `config` sets the ping interval.
- `profile` lists your saved URLs.
- `help` shows the commands.

Commands use the prefix from `config.json`.

## 🔗 Links

- [Documentation](https://quickuptime.js.org/)
- [quickuptime on GitHub](https://github.com/Lebyy/quickuptime)
- [Support Discord](https://discord.gg/anyF4j3MUu)
- [npm package](https://www.npmjs.com/package/quickuptime)

## 🙌 Credits

Built by **Lebyy**.

## 📝 License

[AGPL 3.0](https://github.com/Lebyy/QuickUptime-Example/blob/master/LICENSE)
