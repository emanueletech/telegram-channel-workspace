<p align="center">
  <img src="docs/banner.svg" alt="Channel workspace: drafts that every admin can edit, comment, plan and publish, right inside Telegram" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Telegram-Web_A-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Web A" />
  <img src="https://img.shields.io/badge/TypeScript-Teact-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript with Teact" />
  <img src="https://img.shields.io/badge/demo-no_account_needed-2EE66B?style=for-the-badge" alt="Live demo, no account needed" />
  <img src="https://img.shields.io/badge/license-GPL--3.0-555?style=for-the-badge" alt="GPL-3.0 license" />
</p>

<p align="center">
  <b>Stop preparing channel posts in a group chat and a shared doc.</b><br />
  A workspace for the admins of a Telegram channel: a board and a calendar of drafts that everyone can edit,<br />
  with photos and videos, comments with <code>@mentions</code>, the history of who changed what, and a real preview.
</p>

<p align="center">
  <a href="https://emanueletech.github.io/telegram-channel-workspace/"><img src="https://img.shields.io/badge/▶_TRY_THE_LIVE_DEMO-2EE66B?style=for-the-badge" alt="Try the live demo" /></a>
  <a href="./docs/demo-editor.mp4"><img src="https://img.shields.io/badge/🎬_WATCH_THE_VIDEO-26A5E4?style=for-the-badge" alt="Watch the video" /></a>
  <a href="#-italiano"><img src="https://img.shields.io/badge/🇮🇹_ITALIANO-555?style=for-the-badge" alt="Italiano" /></a>
</p>

<p align="center">
  <img src="docs/demo.gif" alt="The draft editor: photos, comments on selected words, the changes of each admin, the preview" width="100%" />
</p>

---

## 💡 The problem

Channels run by a team prepare their posts outside Telegram: a group chat, a shared document, Saved Messages. Composer drafts are personal, so a co-admin can't review a post, see what someone changed, comment on a sentence, plan when it goes out or check how it will look.

## 🗂️ What it does

| | |
|---|---|
| 📋 **Board** | Drafts in *In progress* and *Ready to publish*, next to the posts already scheduled. Drag a card to change its state. Cards show the cover, the planned date, who worked on it and the open comments. |
| 📅 **Calendar** | A week with scheduled posts and planned drafts. Drag a draft from *Not planned* onto a day to plan it, or onto another day to move it. |
| 🖼️ **Photos and videos** | Drop them into the draft, reorder them, remove them. They are published as an album. |
| 💬 **Comments for admins** | Select words in the post to comment on them, `@mention` another admin, resolve the thread when it's done. |
| 🕓 **Who changed what** | Every save is a version. Pick one to see what that admin added and removed, in their color, words and media included. Restore any version. |
| 📱 **Real preview** | The post as subscribers will see it, on a phone or a desktop, in light or dark mode. |
| 🚀 **Publish or schedule** | The post then follows the normal flow: signatures, admin log, scheduled messages. |

Subscribers never see drafts, versions or comments. The workspace opens from the channel header, next to search, or from *Manage Channel → Workspace*, in a window at the center of the screen.

<p align="center">
  <img src="docs/screenshots/board.png" width="49%" alt="The board: in progress, ready to publish, scheduled" />
  <img src="docs/screenshots/calendar.png" width="49%" alt="The calendar: a week with scheduled posts and planned drafts" />
  <img src="docs/screenshots/changes.png" width="49%" alt="The changes of one admin: added and removed words in their color" />
  <img src="docs/screenshots/preview.png" width="49%" alt="The preview on a phone" />
</p>

🎬 Videos: [the draft editor](./docs/demo-editor.mp4) · [board and calendar](./docs/demo-board-calendar.mp4)

## ▶ Try it

**Live demo, no account needed:** [emanueletech.github.io/telegram-channel-workspace](https://emanueletech.github.io/telegram-channel-workspace/). It's the real Telegram Web A with this change, running offline on a sample channel: open **Emanuele Tech**, then the workspace button next to search. Nothing you do leaves your browser.

**On your machine:**

```sh
git clone https://github.com/Ajaxy/telegram-tt.git
cd telegram-tt
git checkout f67802b
git apply /path/to/telegram-channel-workspace/changes.patch
npm ci
cp .env.example .env
echo "FEATURE_PREVIEW=1" >> .env
npm run dev
```

Then open <http://localhost:1234/?demo> for the offline demo, or <http://localhost:1234/> to sign in with your account (set your own `TELEGRAM_API_ID` and `TELEGRAM_API_HASH` from [my.telegram.org](https://my.telegram.org)): the workspace appears in the channels where you can post.

## 🧩 The code

The change sits on top of Telegram Web A: [read the full diff on GitHub](https://github.com/emanueletech/telegram-tt/compare/f67802b...channel-workspace) or browse the [`channel-workspace` branch](https://github.com/emanueletech/telegram-tt/tree/channel-workspace). The same diff is in [`changes.patch`](./changes.patch).

| Part | Files |
|---|---|
| Workspace window, board, calendar, draft editor, preview | `src/components/modals/channelWorkspace/` |
| Entry points | `src/components/middle/HeaderActions.tsx`, `src/components/right/management/ManageChannel.tsx` |
| Actions and state | `src/global/actions/api/channelDrafts.ts`, `src/api/types/channelDrafts.ts` |
| Word-level changes between versions | `src/util/textDiff.ts` |
| Stand-in for the server methods | `src/util/featurePreview/channelDrafts.ts` |
| Offline demo | `src/util/featurePreview/demo.ts`, `src/global/featurePreviewDemo.ts` |

Everything is behind `FEATURE_PREVIEW`: without it the app behaves exactly as upstream. It follows the project's code style and passes its type check, ESLint and Stylelint.

## 🔌 Proposed API

Drafts need to live on the server so all admins share them. The proposal adds `channelDraft`, `channelDraftVersion` and `channelDraftComment`, the methods `channels.getDrafts`, `saveDraft`, `setDraftState`, `setDraftPlannedDate`, `deleteDraft`, `getDraftVersions`, `restoreDraftVersion`, `getDraftComments`, `addDraftComment`, `toggleDraftCommentResolved`, and three updates. Publishing reuses `messages.sendMessage` / `sendMultiMedia`.

Full schema: [`docs/proposal.md`](./docs/proposal.md). In the prototype a stand-in keeps drafts in the browser, with one function per method, so wiring the real API means replacing that file with `callApi` calls.

## 👤 Credits

Made by **Emanuele Esposito** · [Emanuele Tech](https://github.com/emanueletech).

Built on [Telegram Web A](https://github.com/Ajaxy/telegram-tt) by Telegram. The sample images in the demo are placeholders made for it.

## Disclaimer

An independent feature proposal, not affiliated with or endorsed by Telegram. Telegram is a trademark of its owner.

## License

[GPL-3.0](./LICENSE), the same license as Telegram Web A, which this code changes.

---

## 🇮🇹 Italiano

Proposta di una nuova funzione per Telegram: un **workspace per gli admin dei canali**. Chi gestisce un canale in squadra oggi prepara i post fuori da Telegram, perché le bozze sono personali. Qui invece c'è una **bacheca** delle bozze (in lavorazione, pronte, programmate) e un **calendario** settimanale dove pianificarle trascinandole. Nell'editor si aggiungono **foto e video**, si **commentano le parole** selezionate con le **@menzioni**, si vede **cosa ha cambiato ogni admin** (nel suo colore, con il ripristino) e l'**anteprima** su telefono e computer, chiara o scura. Poi si pubblica o si programma.

**Provala subito, senza account:** [emanueletech.github.io/telegram-channel-workspace](https://emanueletech.github.io/telegram-channel-workspace/). È il vero Telegram Web A con questa modifica, in funzione offline su un canale di esempio: apri **Emanuele Tech** e poi il pulsante del workspace accanto alla ricerca.

Il codice è una modifica a Telegram Web A ([diff](https://github.com/emanueletech/telegram-tt/compare/f67802b...channel-workspace), [`changes.patch`](./changes.patch)), attiva solo con `FEATURE_PREVIEW`. La proposta dei metodi server è in [`docs/proposal.md`](./docs/proposal.md).

<p align="center"><sub>⭐ If your channel would use this, a star helps the proposal get noticed.</sub></p>
