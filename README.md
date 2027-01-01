<p align="center">
  <img src="images/icon.png" width="112" height="112" alt="">
</p>

<h1 align="center">Keystash</h1>

<p align="center">
  Passwords and API keys in one encrypted file on your Mac.<br>
  It syncs through your own Google Drive, unlocks with Touch ID,<br>
  and hands keys to your terminal without printing them.
</p>

<p align="center">
  <a href="https://github.com/saqibnoorani/keystash-releases/releases/latest/download/Keystash.dmg"><b>Download Keystash</b></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://buy.polar.sh/polar_cl_otC0H34G9DUBozYRQPL5wAT6aA5axyfqADP8D0qk58X"><b>Buy a license for $29</b></a>
</p>

<p align="center">
  <sub>Free for 14 days. Needs macOS 14 Sonoma or later, on Apple silicon or Intel.</sub>
</p>

<p align="center">
  <img src="images/overview.png" alt="The Keystash window: a vault health score of 92, an OpenAI key that expires in 8 days, keys recently used via Claude, via the CLI and by copying, and the AWS prod key open with its ready-made keystash run command.">
</p>

## One file you own

Everything lives in a single file, `Keystash.vault`, encrypted on your Mac with AES-256-GCM.
Put it in your Google Drive folder and Google's app syncs it to your other Macs. Google only
ever sees the encrypted file. There's no Keystash account and no Keystash server.

Your master password is never stored: Keystash turns it into the encryption key with 600,000
rounds of PBKDF2-SHA256. Day to day, you can unlock with Touch ID instead.

## Keys for your terminal

```sh
keystash run --env GH_TOKEN=github -- gh repo list

keystash run --env AWS_ACCESS_KEY_ID="aws prod#username" \
             --env AWS_SECRET_ACCESS_KEY="aws prod" -- aws s3 ls
```

After a Touch ID tap, Keystash starts the command with the key in its environment. The key
doesn't appear on screen, in your scrollback or in your shell history. Every item in the app
shows its own ready-made `keystash run` line to copy.

The `keystash` command also lists items, copies a secret to the clipboard, adds items and
generates passwords. `keystash scan` finds keys lying around in `.env` files,
`~/.aws/credentials` and similar places, and can copy them into the vault.

## Safe with AI coding agents

Inside Claude Code, the `keystash` command refuses anything that would show the agent a
secret: printing a key, revealing an item, exporting. `keystash run` still works, so the agent
can use a key without reading it, and the Overview shows which keys were used "via Claude".
A command that prints its own environment, such as `curl -v`, can still expose a key, so keep
an eye on what runs.

## Looks after itself

The Overview scores the vault's health and lists what needs attention: keys about to expire,
passwords that are weak or reused, and secrets nobody has changed in six months.

- Imports passwords from Chrome, Bitwarden, 1Password and Apple Passwords.
- Locks after 5 minutes idle (you can change that), when the Mac sleeps and when the screen locks.
- Copied secrets clear from the clipboard after 30 seconds and stay out of clipboard managers' history.
- The menu bar icon opens a quick search: find an item and copy its secret without opening the window.
- Groups, custom fields (region, account ID, recovery codes) and a Trash.

<p align="center">
  <img src="images/all-items.png" alt="All Items in Keystash: logins, API keys and a secure note sorted into Work, Personal and Side project groups, with GitHub open.">
</p>

## Price

**$29, once, for up to 3 Macs.** No subscription.

Every feature is free for 14 days. After that Keystash turns read-only until you add a license:
you can still see and copy everything, use `keystash run` and export, so you're never locked out
of your own passwords. Adding, editing, deleting and importing need the license.

[Buy a license](https://buy.polar.sh/polar_cl_otC0H34G9DUBozYRQPL5wAT6aA5axyfqADP8D0qk58X).
Polar handles the checkout, sales tax and receipt. Your key is in the
[customer portal](https://polar.sh/keystash/portal); enter it in Keystash → Settings → License.

## Privacy

Keystash never sends the contents of your vault anywhere. It connects to:

- **GitHub**, once a day, to check for updates. It sends the app's version number. You can turn
  this off in Settings.
- **Polar**, when you activate a license and at most once a week after that, to check it. It
  sends the license key and your Mac's name.
- **The websites you save**, to show their icons. You can turn this off in Settings.

## Questions

<details>
<summary><b>What if I forget my master password?</b></summary>

It isn't stored anywhere, so nobody can recover it. On a Mac where Touch ID unlock is on, you
can set a new one: Settings → Forgot? Reset with Touch ID / Mac password. Without that, the
vault can't be opened.
</details>

<details>
<summary><b>Can I use it on more than one Mac?</b></summary>

Yes, one license covers 3 Macs. Install Keystash and Google Drive on each, choose
Settings → Open Existing Vault… and pick the same `Keystash.vault`, then unlock it with the
same master password.
</details>

<details>
<summary><b>How do I move my license to a new Mac?</b></summary>

On the old Mac, choose Settings → License → Deactivate This Mac. If the old Mac is gone,
deactivate it in the [customer portal](https://polar.sh/keystash/portal). Then enter the key on
the new Mac.
</details>

<details>
<summary><b>Do I need Google Drive?</b></summary>

No. Without it, the vault is stored in Documents/Keystash on your Mac. If you install Google
Drive later, Settings → Move Vault into Google Drive moves it there.
</details>

<details>
<summary><b>How do I install the command-line tool?</b></summary>

In Keystash, choose Keystash → Install Command Line Tool….
</details>

## Download

[Download Keystash](https://github.com/saqibnoorani/keystash-releases/releases/latest/download/Keystash.dmg)
(a DMG). It's notarized by Apple and checks for its own updates. What changed in each version
is on the [Releases](https://github.com/saqibnoorani/keystash-releases/releases) page.

## Support

Report a bug or ask a question by
[opening an issue](https://github.com/saqibnoorani/keystash-releases/issues/new). Issues are
public, so never paste a license key or anything from your vault.
