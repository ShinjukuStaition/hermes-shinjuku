# Shinjuku private wallet for Hermes

Pay for paid web services privately, read web pages through your private wallet, and keep a private balance
that only you control, from inside Hermes.

**New (November 2026).** The plugin is new. Its first version was checked in November 2026 in the Hermes
desktop app 0.23.1 on Windows with wallet 0.3.217 (the wallet card, a price check, a paid search, a private AI
answer and the receipts). This version starts the wallet you installed: first the one-line install from Shinjuku's page, else a
wallet installed with npm (the package `shinjuku`). It has no wallet version of its own. No test by a new user has passed yet.

What stays private: the seller does not see which wallet paid, and no transaction names your wallet as the payer. If you choose Tor in setup,
the sites and services the wallet reaches do not see your IP address. What does not change: your Hermes chat
still goes to its AI company, and that company reads what the wallet answers in the chat.

## What you need first

- **Hermes.** Install it from Nous Research's own page:
  https://hermes-agent.nousresearch.com/docs/getting-started/installation
- **No Node.js.** The wallet's install line brings the Node.js the wallet runs with.
- **Git.** The Hermes app needs Git to install a plugin: without it, the install stops with "spawn git ENOENT".
  On Windows, download Git for Windows from https://git-scm.com/download/win, run it with its default choices,
  then close Hermes and open it again. On Linux, install Git from your system's packages.

## 1. Install the plugin

In the Hermes desktop app: Capabilities → Plugins, search "Shinjuku", open the "shinjuku" card and choose
Install. Or Capabilities → Plugins → Install from Git, then paste `https://github.com/ShinjukuStaition/hermes-shinjuku`.
Or in a terminal:

```
hermes plugins install ShinjukuStaition/hermes-shinjuku
hermes plugins enable shinjuku
```

The first line shows a warning that the plugin is not from the Hermes catalog, and asks
"Enable 'shinjuku' now? [y/N]". Press Enter: the second line turns the plugin on.

The first time, the Hermes desktop app on Windows can show a red note: "MCP server shinjuku is not
connected". This is normal and you do not need to do anything. Hermes first prepares its own copy of
Node.js, and on a new computer that takes longer than Hermes waits. About a minute later, Hermes tries
again by itself and the plugin connects (70 seconds on our test computer). You can close the note.

## 2. Install and set up the wallet once

Start Hermes and ask "set up my Shinjuku wallet". Hermes gives you the address of Shinjuku's install page:
https://shinjukustaition.com/wallet#quick-start
If Hermes has no AI model yet, it cannot answer you: open that page yourself.
Hermes's free model first asks you to pass a quick check in your browser: open the link that Hermes shows. Or choose
another model with `hermes model`.

1. Open that page.
2. Under "Set up the wallet", copy the line for your computer: Windows PowerShell, Windows Command Prompt or Linux.
3. Paste it there and press Enter.

If you installed Shinjuku with npm on Windows and PowerShell says that running scripts is disabled, use the Command Prompt line on Shinjuku's install page.

That line downloads the wallet and the Node.js it runs with (you need no Node.js or npm), puts the `shinjuku`
command on your PATH and starts the wallet's setup. The download goes directly to shinjukustaition.com and
nodejs.org, before setup asks about Tor, so they see your IP address for it. If setup did not start, open a new
window and type `shinjuku setup`. Setup:

- asks whether to use Tor (yes is the default: then the services the wallet reaches do not see your IP
  address, and setup's other downloads go over Tor; Tor itself comes once straight from the Tor Project, which sees
  your IP address for that download, and setup's question says so),
- creates your private wallet and asks you to save its backup,
- downloads the wallet's proof programs, and Tor when you chose Tor,
- shows its list of AI apps.

In its list of AI apps, keep Hermes Agent ticked. This connects your new wallet to Hermes; the plugin from step 1
teaches Hermes how to use it. Setup also turns off Hermes's own page reader for links you type, unless you chose one
yourself. Setup says so on the screen, and how to turn it on again.

Hermes loads the wallet by itself within a minute after setup. Only if it does not show, reload the wallet in Hermes: in
a terminal, type `/reload-mcp`; in the Hermes desktop app, press Ctrl+K, type Restart gateway and choose it; if Hermes
then asks to restart the shared gateway, choose "Restart all" (this also reconnects the other bots that share that
gateway). (Closing the app window does not restart the wallet.)

Type `/shinjuku:wallet` to see your wallet card. It says whether Tor is on.

The wallet runs with Node.js on Windows (x64) and Linux. It does not run on a Mac yet.

## Use it

Ask in plain words:

- "What is my balance?": shows your private balance, pays nothing.
- "What does this API cost?" with its address: checks the price, pays nothing.
- "Find a paid API for weather data": searches public lists on your computer, pays nothing.
- "Read this page privately: https://example.com": the wallet reads the page and pays nothing. With Tor on, the site does
  not see your IP address. Of a long page Hermes gets the first part, and the wallet saves the page in a file.
- "Pay for this service, at most 5 cents": pays privately from your balance.
- "Show my receipts", "Send 2 USDC back to my wallet".
- Keep the wallet backup that setup saved (the recovery file and the passphrase file) in a safe place, away
  from this computer. Never share it: anyone with it can spend your balance.
- "Add funds": the wallet gives you an address. Send USDC on Solana to it from any wallet or exchange (no SOL
  needed), then tell Hermes "I sent it". Hermes checks your balance and tells you when the USDC arrived and
  when it is private and ready to spend.

The agent pays or sends only when you ask for that payment or send. The plugin marks the wallet as
untrusted, so Hermes 1.0.8 and later asks for your OK before each wallet call, a balance check too, except for a tool
on Hermes's permanent allowlist (below). An older Hermes runs the tools that the wallet marks read-only, such as
`wallet_balance`, `wallet_receipts` and `find_paid_services`, with no question. You can say no, and nothing happens.

In a Hermes terminal chat, Hermes asks in a box with the title "Dangerous Command": that is Hermes's own title. The
box names the wallet's tool, for example `wallet_balance`, and gives five choices:

- "Allow once" allows that one call.
- "Allow for this session" allows that tool in this chat.
- "Add to permanent allowlist" stops Hermes's question for that tool in every chat.
- "Deny" stops that call. Nothing happens.
- "Show full command" shows what the call sends. For a payment or a send, it shows the amount and the address.
  For a private AI question, it shows the model, your question and `max_payment`, the most it may pay.

For a payment or a private AI question, choose "Show full command" and check the amount and the address (for a private
AI question, `max_payment`), then allow that one call only ("Allow once"), never the permanent allow. A send
(`wallet_unshield`) is different: the wallet asks you itself before each send to an address that is not your own saved
address, in its own box with the amount and the whole address. So you may put `wallet_unshield` on the permanent
allowlist once; then the wallet's box is the only question at each send. For a
tool that starts no new payment or send, such as `wallet_balance` or `wallet_receipts`, you may choose the permanent
allow, so Hermes stops asking for it. Know what `wallet_balance` still does then with no question: it finishes a send
that you already allowed and that is under way, and when USDC you added is waiting, it makes that USDC private in your
own balance (the wallet start does that too). Your approval setting in Hermes can change when Hermes asks. The
wallet can also ask you itself ("Allow it once?") before some steps.

What to press, by what you asked for:

| You asked for | The box names | Press |
|---|---|---|
| your balance, receipts, a price, a paid API, the AI models | `wallet_balance`, `wallet_receipts`, `check_price`, `find_paid_services`, `inference_models` | 3 ("Add to permanent allowlist") if you want no more boxes for them: they check; nothing leaves your wallet. Or 1 or 2. |
| a private AI question or the private AI address | `ask_..._private`, `inference_chat`, `inference_server` | First set your limit for any 24 hours: type `shinjuku limits` in a terminal (or press [l] on the wallet's home screen). Then 3 once for each of these tools, and Hermes asks no more. Hermes remembers the tool, not the amount; the wallet's 24-hour limit counts each USDC that leaves your private balance for AI (an answer paid at its full price, or a move into your AI credit), and it stops a payment over the limit. |
| a send | `wallet_unshield` | 3 ("Add to permanent allowlist") once. Then at each send the wallet's own box shows the amount and the whole address. From wallet 0.3.381: 1 sends ("Send ... USDC to ..."), 2 sends nothing, Enter takes 1. An older wallet lists its choices in another order: read them before you press. No answer in time sends nothing. A send to your own saved address goes with no box. The 24-hour limit does not count a send to an address. |
| a payment | `pay_for_service` | 5 first (the amount and the address), then 1 ("Allow once"), each time. |
| money in, the AI credit back | `wallet_add_funds`, `inference_credit_refund` | 1 or 2: they bring money into your wallet; nothing leaves it. |
| anything else | the tool's name | 1 or 2; never 3 for a tool that can send money out. |

Press the number of a choice: Hermes takes it at once. A box with no answer closes after 5 minutes (Hermes 1.1.1), and
that step does not run; nothing happens, and you can ask again.

## Update the wallet

The plugin never installs or updates the wallet. When the wallet tells you a new version is out, run the same
line from the install page again (above): it keeps your wallet and its money. A wallet you installed with npm before
is found too, but the line does not update it: the line installs its own copy, which the plugin then starts first. On
Windows the line asks whether to remove the npm copy; on Linux the npm copy stays as it was. Then reload the wallet in
Hermes: `/reload-mcp` in a terminal; in the Hermes desktop app, press Ctrl+K, type Restart gateway and choose it (if
Hermes then asks to restart the shared gateway, choose "Restart all").

A plugin update (`hermes plugins update shinjuku`) changes only the plugin's own files.

## What wallet setup changes in Hermes

When Hermes Agent is ticked in the wallet's setup, setup changes these things in Hermes (in the Hermes profile you use
now):

- **The wallet entry.** Setup writes a `shinjuku` entry under `mcp_servers` in Hermes's settings file `config.yaml`:
  the line that starts the wallet with its start settings, your wallet folder, `trust: untrusted` (Hermes asks you
  before each wallet tool) and the wallet's time limits. To check the line, setup can start the wallet once the way
  Hermes will, with Hermes's own Node.js when it finds it.
- **Hermes's page reader.** Setup sets `extract_backend: ddgs` under `web:` in the same file, and asks no question
  first. Then Hermes reads no page for a link you type. A page reader you chose yourself stays.
- **Approvals of an earlier setup.** When all 11 approvals that setup of wallet version 0.3.374 wrote are still under
  `command_allowlist`, setup takes them out (see the end of this section). Setup writes no approval of a wallet tool.
- **A backup.** Before setup itself changes `config.yaml` for one of these three steps, it copies the old file beside
  it as `config.yaml.bak-<date and time>`.
- **The Shinjuku commands.** Setup installs a second plugin, `shinjuku-commands`: the `/shinjuku-...` commands. Setup
  writes its files into your wallet folder and runs its setup step with Hermes's own Python. That step:
  - copies the plugin into Hermes's `plugins/shinjuku-commands` folder and turns it on (`plugins.enabled` in
    `config.yaml`). If you turned it off before (`plugins.disabled`), it stays off.
  - writes the commands' permission to call the wallet through Hermes
    (`plugins.entries.shinjuku-commands.mcp_allowlist: [shinjuku]`), only after you answer yes to setup's question
    "May the /shinjuku- commands read your wallet through Hermes?". Setup does not ask when the permission is there
    already, and with no person to ask it writes no permission.
  - copies the commands' desktop half into Hermes's `desktop-plugins/shinjuku-commands` folder. In the Hermes desktop
    app it adds the Shinjuku theme, a card under the message box and a Shinjuku panel. At its first start it picks the
    Shinjuku theme, only when you have no theme pick of your own.
  - does the first two steps also in a Hermes profile named `shinjuku`, when that profile exists and has the wallet
    entry. There it also copies this plugin (`shinjuku`) from your main Hermes folder and turns it on, when it is on
    in the main folder and the profile has no plugin folder of that name.
  - removes the files of earlier versions of the commands (an old `dashboard` folder in the plugin, an old
    `desktop-plugins/shinjuku` folder), only when they are exactly as an earlier setup wrote them.
  - asks the Hermes gateway that runs now to load its plugins again.

  The commands move no money. They add hooks to Hermes: some refuse a wallet payment, a send or a paid AI step (for
  example while no Hermes window is open, or a payment with no top amount), and some show costs and balances in the
  panel.
- **Removal.** `shinjuku remove-from hermes` takes the wallet entry and the Shinjuku commands out of Hermes again. The
  page reader setting stays.

Setup of wallet version 0.3.374 put 11 of the wallet's tools on Hermes's permanent allowlist, so Hermes ran them
without its question. None of them starts a new payment or send. But `wallet_balance` can finish a send that you
already allowed, `wallet_balance` and `wallet_pay_me_status` make USDC that arrived private in your own balance, and
`wallet_backup` copies your recovery file and passphrase file to a folder that you or the agent names: with that
approval, an agent can copy them with no question from Hermes. Setup of version 0.3.378 and later puts no
tool there. An update with the install line takes those 11 out when all 11 are still there, and
so does `shinjuku setup --add-to hermes` of those versions. To make Hermes ask before every wallet call, delete the
lines that start with `- mcp:shinjuku/` under `command_allowlist:` in Hermes's settings file `config.yaml`; setup
shows its path.

## What the plugin does on your computer

So you know before you install:

- **Network:** the plugin itself makes no connection and downloads nothing. It starts the `shinjuku` command
  you installed: it looks first in the install line's own folder (`%LOCALAPPDATA%\Shinjuku` on Windows,
  `~/.local/bin` on Linux, or the folder you set with `SHINJUKU_INSTALL_DIR` or `SHINJUKU_BIN_DIR`), then in npm's
  own global folders (only the one in `npm_config_prefix`, when that is set in Hermes's environment; else npm's usual
  folders, then `~/.local`, `~/.npm-global` and `/usr/local` on Linux; when more than one of them holds the wallet,
  the newest version starts); it never searches your PATH. The wallet connects to Shinjuku's payment service
  (pay.shinjukustaition.com, or its .onion with Tor on), which takes a fee for each payment, and to the services you
  pay, over Tor when you chose Tor. A private AI question sends your question to Shinjuku's AI address (its .onion
  with Tor on; with Tor off pay.shinjukustaition.com on the normal web, where Shinjuku's server sees your IP address
  and keeps no log of it). Shinjuku's server asks Lyber with one Shinjuku key, so Shinjuku's server and Lyber read
  the question, and Lyber can pass it to another AI company. Your Hermes chat still goes to Hermes's own AI company. Before setup, the install line downloads the wallet from shinjukustaition.com and Node.js from
  nodejs.org directly, not over Tor; with Tor chosen, the wallet also downloads Tor once directly from
  archive.torproject.org (an npm install carries Tor in its package).
- **Background:** Hermes starts the wallet as a background program while it runs. With Tor on, the wallet
  starts its own Tor in the background on Windows and on Linux x64, with no window: from the Tor files in its npm
  package for an npm install, else from the Tor program that setup downloads once from the Tor Project (each checked
  by its pinned sha256). On other Linux computers, setup says how Tor runs on your computer. If Tor cannot start, the
  wallet pays and sends nothing and says what to do; after it, reload the wallet: `/reload-mcp` in a terminal, or
  in the Hermes desktop app press Ctrl+K, type Restart gateway and choose it (if Hermes then asks to restart the shared gateway, choose
  "Restart all"; this also reconnects the other bots that share that gateway).
- **Files:** the wallet keeps its keys, its backup and its records in its own folder in your user account. A backup
  (`wallet_backup`) copies the recovery file and the passphrase file to a folder that you or the agent names.
  To find and start the installed wallet, the plugin reads, and never changes: the install line's `shinjuku` launcher,
  the `install.json` beside the wallet file, and the whole wallet file once, to check its SHA-256 against
  `install.json`; or, for an npm install, npm's global folders and the `package.json` of the `shinjuku` package there.
  It checks which wallet folders exist, and until the wallet is set up it reads the wallet's `config.json` every 5
  seconds to see whether setup has finished. It never reads your npm settings file (`.npmrc`) or any other credential
  or token file. It stores nothing. Installed the wallet with npm into another folder of your own? The plugin does not
  look there: run the install line on Shinjuku's page once.
- **No telemetry:** the plugin sends no usage reports.

## Files

- `plugin.json`: the plugin, and the setting that makes Hermes ask before the wallet changes
  anything.
- `mcp.json`: how Hermes starts the wallet: `node launch.mjs`, with no wallet version.
- `launch.mjs`: finds your installed wallet (the one-line install, or an npm install) and starts it with `mcp`,
  or tells you the install page when it is not installed yet, and switches to the wallet by itself when setup ends.
- `skills/wallet/SKILL.md`: how Hermes uses the wallet, and the `/shinjuku:wallet` card.
- `LICENSE`: MIT, for the files of this repository only. The wallet (the npm package `shinjuku`) has its own license.
