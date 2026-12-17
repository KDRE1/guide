---
name: update
description: Use when the user types "/update", or asks what's new in the REACH Engine (Kristin's social media guide, the add-on for the DREAM Engine), whether they have the newest version, or how to update it. Shows what's new and checks they're on the newest version.
---

# /update: what's new in the REACH Engine

*© 2026 DRDL PROPERTIES LLC (Kristin's Classroom). Licensed for the purchaser's personal use. See `LICENSE`.*

**This guide is version 0.2.10.** What's new in each version: `whats-new.md`, in this folder.

Students are beginners. Keep it short and warm, in plain words.

**Updating takes a few clicks.** They installed it from Kristin's REACH Engine marketplace, which Claude calls **guide** (the DREAM Engine's is **dream-guide**). When Kristin emails them that there's a new version, they update it themselves (there's nothing to download).

**First, their newest notes** (Kristin, Oct 25: a DREAM Engine student updated and her new chat picked up from the day before). An update needs a new chat, and a new chat only knows the notes saved in their project. If they've worked in this chat since those notes were saved, give them their newest `my-dream-business.md` before the update steps, the same way as before any new chat (the REACH guide's `SKILL.md`, section 1), or save it yourself if you can. Then:
1. **Customize** → **Plugins**
2. Click **+ Add** (top right), then **Manage marketplaces**.
3. Click the **⋮** next to **guide**, then **Check for updates**. Then click **Done**.
4. Open a **new chat** in their My DREAM Business project and type **Keep going with my REACH**.

**In Claude Code** (the **Code** tab in the Claude app): their notes are already saved in their folder, so skip the notes step. After the update, they click **+ New** in Claude Code, click the folder button at the top (older look: **Choose a folder to work in**, under the message box), choose **My DREAM Business** (not in the list? **Open a folder**, then **Documents**, then **My DREAM Business**), and type **Keep going with my REACH**.

## When they type /update

> ✨ **You have version {version} of the REACH Engine.** Here's what's new in it:
> - {the lines for this version from `whats-new.md`}
>
> To get Kristin's newest version later: first type **I want to start a new chat. Can I have my notes?** here, and add the file I give you to your My DREAM Business project, replacing the old one. Then **Customize** → **Plugins** → **+ Add** → **Manage marketplaces**, then the **⋮** next to **guide** → **Check for updates** → **Done**. Type **Keep going** to pick up your content.

(In Claude Code, leave out the notes part: their notes are already saved in their folder. The last step is **+ New** in Claude Code, with **My DREAM Business** chosen from the folder button at the top (older look: under **Choose a folder to work in**), then **Keep going with my REACH**.)

If their business notes are in this chat and their "REACH Engine version" is older, set it to this version with your next notes save.
**Have the DREAM Engine too?** It has its own /update. If two show up when they type /update, this one shows the REACH Engine's news.

## If they think they're missing an update

Usually it just needs a new chat. A chat that was already open may keep the version it started with.
1. First give them their newest notes (above). Then they open a **new chat** in their My DREAM Business project and type **Keep going with my REACH**.
2. **Still the old version?** Have them update it:
   - **Customize** → **Plugins**
   - click **+ Add** (top right), then **Manage marketplaces**
   - click the **⋮** next to **guide** (not dream-guide, which is the DREAM Engine), then **Check for updates**, then **Done**
   - still the old version number under **Plugins** → **Yours**? Click **The REACH Engine**, then **Update** if it shows
   - then open a new chat in their My DREAM Business project and type **Keep going with my REACH**
3. **Still the old version after Check for updates?** Have them remove the marketplace and add it again. Their notes and chats stay safe (Kristin's test, Oct 28).
   - in **Manage marketplaces**, click the **⋮** next to **guide**, then **Remove**. Removing it also removes The REACH Engine; that's expected.
   - click **+ Add** → **Add marketplace** → **Add from a repository**, paste **KDRE1/guide**, leave **Sync automatically** on (it shows once the repository is picked), then **Sync**
   - click **Add** next to **The REACH Engine** (adding the marketplace back doesn't reinstall it by itself)
   - then open a new chat in their My DREAM Business project and type **Keep going with my REACH**
4. **They can't find it, or it shows an error:** ask what they see (a screenshot helps), and help from there. Claude has moved these buttons before.

**They uploaded a zip instead of using the marketplace.** That copy never updates. Help them switch once:
1. Remove the uploaded copy: open it in **Customize** → **Plugins** → its menu → **Remove**.
2. Follow the install steps from Kristin's REACH Engine lesson.

The notes in their project stay safe throughout. Anything newer lives only in the chat, which is why they get their newest notes first.

## Keep it honest

- **What's new comes only from `whats-new.md`.** Never add anything.
- **Never say an update is installed** unless the version at the top of this file shows it.
- **Never ask them to delete their project, their notes or their chats.** Updating the guide never touches them.
