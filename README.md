# ui-ux-pro-max (Claude skill)

A copy of the **UI/UX Pro Max** skill, packaged for easy install across Claude Code machines and for upload to claude.ai.

**Credit:** all work belongs to the original authors at
[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT License, see `LICENSE`).
This repo is a redistribution of their skill folder with no claim of authorship. For updates, issues and the latest version, use the original repository.

## Install

**Claude Code (all projects on this machine)**
```bash
git clone https://github.com/Sufiyan112233/ui-ux-pro-max-skill.git
cp -R ui-ux-pro-max-skill/skills/ui-ux-pro-max ~/.claude/skills/
```

**claude.ai / desktop chat / Cowork**
Zip the `skills/ui-ux-pro-max` folder (so `ui-ux-pro-max/SKILL.md` sits at the zip root) and upload it in Settings, Capabilities, Skills.

**Official installer**
```bash
npm install -g ui-ux-pro-max-cli
uipro init --ai claude --global
```
