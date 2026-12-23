# Studio plugins

Plugins for using [Studio](https://withstudio.ai) with Claude. Studio is a Mac app that gives designers a place to feel at home in the codebase.

## Send to Studio

Say "Send this to Studio" in any Claude chat. Claude goes through the chat and the tools you've connected, such as Slack, Linear or Google Drive, and writes a brief with what Studio can't see in your code: who the work is for, what people have said, and what's been decided and why. Paste the brief into a new workspace in Studio as the first message.

Claude is told to leave out passwords, customer data and quotes from private messages. Read the brief before you paste it.

### Add it to Claude

1. In Claude, open **Plugins**, select **Add**, then **Add marketplace**.
2. Enter `ohmlabsai/studio-plugins`.
3. Find **Send to Studio** in the list and add it.

On a Team or Enterprise plan, if you don't see **Add marketplace**, ask an Owner whether members can add their own plugins.

To add it only to Claude Code, run:

```bash
claude plugin marketplace add ohmlabsai/studio-plugins
claude plugin install send-to-studio@studio-plugins
```

## Making changes

Raise `version` in `plugins/send-to-studio/.claude-plugin/plugin.json` with every release. Claude uses it to tell that there's something new.
