# bob-skills

Shared [IBM Bob](https://www.ibm.com/) skills. Each skill is a folder with a `SKILL.md`
(and any supporting files) that Bob reads to extend what it can do.

Skills in this repo:

- `fusion-hci-pricing` — IBM Fusion HCI T-shirt sizing and pricing
- `skill-builder` — build and improve Bob skills through conversation

Bob looks for skills in two places:

- `~/.bob/skills/` — global, available in every project on your machine
- `.bob/skills/` — per project, only that project (project skills override global ones with the same name)

## Install (easiest, no git needed)

1. Click the green **Code** button at the top of this repo and choose **Download ZIP**.
2. Unzip it.
3. Copy the skill folder(s) you want into your skills directory:
   - global: copy into `~/.bob/skills/`
   - one project: copy into that project's `.bob/skills/` folder (create it if it isn't there)

For example, to use the Fusion HCI pricing skill everywhere, copy the whole
`fusion-hci-pricing` folder into `~/.bob/skills/`. That's it.

This works whether or not you already have skills in place. You're just adding folders
next to whatever's already there.

## Install with git (optional, if you want easy updates)

Cloning lets you grab future updates with a single `git pull`.

If you don't have a `~/.bob/skills` folder yet, clone straight into it:

```bash
git clone https://github.com/Jacob-Brokloff/bob-skills.git ~/.bob/skills
```

Update later with:

```bash
cd ~/.bob/skills && git pull
```

If you already have a `~/.bob/skills` folder with skills in it, don't clone (it won't
write into a non-empty folder). Use the download method above instead, or clone the repo
somewhere else and copy the folders you want:

```bash
git clone https://github.com/Jacob-Brokloff/bob-skills.git ~/src/bob-skills
cp -r ~/src/bob-skills/fusion-hci-pricing ~/.bob/skills/
```

(If you use SSH instead of HTTPS, the URL is `git@github.com:Jacob-Brokloff/bob-skills.git`.)

## Notes

- Skills require Bob's Advanced mode.
- Bob asks before activating a skill unless you enable Auto-Approve for Skills in settings.
