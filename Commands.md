# Commands

Commands live in `src/commands/<category>/<name>.js` and are auto-loaded on startup.

## Command Shape

```js
export default {
  name: 'ping',
  minifiedDescription: '',
  description: '',
  usage: '!ping',
  aliases: ['pong'],
  category: 'Misc',
  cooldown: 8,
  limit: 0,
  status: 'enable',
  restrict: false,
  premium: false,
  async run(ctx, client, store) {}
};
```

## Valid Categories

`AI` · `AL-Quran` · `Anime` · `Anonymous` · `Converter` · `Debugging` · `Downloader` · `Games` · `Genshin Impact` · `Helper` · `Look-up` · `Misc` · `Moderation` · `News` · `Owner` · `Search`

## Run Function

```js
async run(ctx, client, store) {}
```

### Context (`ctx`) Properties

| Property | Description |
|----------|-------------|
| `ctx.from` | JID of the chat |
| `ctx.sender` | JID of the sender |
| `ctx.body` | Raw message text |
| `ctx.args` | `['arg1', 'arg2']` split by spaces |
| `ctx.cmd` | Command name without prefix |
| `ctx.query` | Everything after the command name |
| `ctx.prefix` | The prefix character(s) used |
| `ctx.isOwner` | True if sender is owner/team |
| `ctx.isGroup` | True if from is a group JID |
| `ctx.isAdmin` | True if sender is group admin |
| `ctx.isBotAdmin` | True if bot is group admin |
| `ctx.message` | Raw Baileys WAMessage object |
| `ctx.pushname` | Sender's display name |
| `ctx.settings` | Global settings from settings.json |

### Context Methods

| Method | Description |
|--------|-------------|
| `ctx.reply(text)` | Reply quoted to the message |
| `ctx.react(emoji)` | React to the message |
| `ctx.send(content, opts)` | Send to the chat |
| `ctx.sendTo(jid, content)` | Send to a specific JID |
| `ctx.delete()` | Delete the message |

### Client (`client`) Methods

| Method | Description |
|--------|-------------|
| `client.send(jid, content, opts)` | Send a message |
| `client.reply(jid, text, quoted)` | Reply with text |
| `client.updateGroup(jid, options)` | Group actions (add, remove, promote, etc.) |
| `client.socket` | Raw Baileys socket |

## Creating a Command

1. Create `src/commands/<category>/my-command.js`
2. Export default object with `name`, `category`, `usage`, `run`
3. Start the bot — auto-loads on startup
4. Or use `--watch` to hot-reload without restart

### Example

```js
import { defineCommand } from '../_define.js';

export default defineCommand({
  name: 'hello',
  description: 'Say hello',
  usage: '!hello',
  aliases: ['hi'],
  category: 'Misc',
  cooldown: 5,
  limit: 10,
  status: 'enable',
  async run(ctx) {
    await ctx.reply(`Hello, ${ctx.pushname}!`);
  }
});
```

## Command Piping (`--pipe` flag)

Chain commands with `|`:

```
.igpost <url> | .sticker
.ytaudio <url> | .soundremover
```

### Rules
- Max 3 stages
- Eval, Owner, Games, Moderation commands blocked from piping
- If a later stage fails, previous output is still delivered

## Execution Lock

Heavy commands (Downloader, Converter, Search, AI, Anime) acquire a per-user lock:
- One heavy command at a time per user
- "Please wait, your previous command (X) is still running."
- Auto-expires after 60s

## Multi-Command (`--multiCmd` flag)

Run multiple commands in one message with `&&`:

```
.ping && .menu && .info
```

## Auto-Correct

With `--autoCorrect` flag, misspelled commands are automatically corrected to the closest match.

## Loading Flow

1. `CommandLoader.load()` reads all `.js` files under `src/commands/`
2. Each file validated against Yup schema
3. Valid commands → `configuration.registry.commands` (Cache Map)
4. Aliases → `configuration.registry.aliases`
5. Duplicates/invalid files are logged and skipped
