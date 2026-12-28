# Aazhi: research and product proposal

*Aazhi (ஆழி) means the deep sea in Tamil. Research date: December 2026.*

## 1. The short version

- **The market is not short of places to put things.** Notes, bookmarks, papers, books and flashcards each have strong apps.
- **The weak point is what happens after saving.** People capture far more than they revisit (the "collector's fallacy").
- **Your ten systems should not be ten modules.** They are ten views of one set of linked objects.
- **Aazhi's promise:** *Nothing you save sinks without a trace.* Every item moves from captured, to understood, to connected, to used.
- **Aazhi's shape:** a local-first app for desktop and mobile, your data in plain files, AI that suggests and cites but never silently rewrites.

No single feature here is new on its own. The bet is that the combination, built around return and use, is not offered well by anyone. That bet needs testing before the full build (section 9).

### How to read the evidence

This covers the major apps in each category, not every app that exists. It comes from web search and vendor pricing pages, not hands-on testing. Prices marked ✓ were read from the vendor's page; others come from third-party reviews, which often disagree. Pros, cons and gaps are a synthesis of those reviews and my own judgement.

## 2. The landscape

### Notes and second brain

| App | Price | Pros | Cons |
|---|---|---|---|
| [Obsidian](https://obsidian.md/pricing) | Free; Sync $4/mo yearly ✓ | Local Markdown, huge plugin library, Bases, end-to-end encrypted Sync | Learning curve, assembly needed, no web app, phone editing feels secondary |
| [Notion](https://www.notion.com/pricing) | Free; Plus $10, Business $20 per seat ✓ | Databases, wikis, collaboration | Cloud-first, partial offline, slow with large databases, end-to-end encryption not stated |
| Logseq | Free (classic) | Open source, outliner, local files | Split between the classic Markdown app and a database version still in beta |
| Roam Research | About $15/mo, no free tier | Pioneered block references and backlinks | Expensive, cloud, slow pace |
| [Tana](https://tana.inc/pricing) | Free; Pro $15/mo yearly ✓ | Typed objects (supertags), strong AI, meetings | Steep learning curve, cloud |
| [Capacities](https://capacities.io/pricing) | Free; Pro $9.99 to $11.99/mo ✓ (page conflicts) | Object-based, clean, offline, all platforms | Object model takes time, mobile complaints |
| Anytype | Free tier | Local-first, end-to-end encrypted, peer-to-peer | Thin AI, sync complaints, rough edges |
| [Heptabase](https://www.heptabase.com/pricing) | $8.99/mo yearly ✓, no free tier listed | Visual whiteboards for deep study | Narrow use, paid only |
| Reflect, Mem, Craft, Bear | About $3 to $14/mo | Fast, polished, simple | Limited structure; Bear is Apple-centred |
| Apple Notes, Google Keep, OneNote | Free | Instant capture, already installed | Little structure or linking; tied to a vendor |
| [Evernote](https://evernote.com/compare-plans) | Free: 50 notes, 1 device ✓ | Mature clipper and search | Tight free tier, price rises |

### Bookmarks, reading and library

| App | Price | Pros | Cons |
|---|---|---|---|
| [Readwise Reader](https://readwise.io/pricing) | $7.99/mo Reader only, $9.99 full, yearly ✓ | Best highlighting and resurfacing, exports to note apps | Subscription only after 30 days; knowledge ends up elsewhere |
| [Raindrop.io](https://raindrop.io/pro/buy) | Free; paid Pro | Unlimited bookmarks, all platforms | Collects well, does little afterwards |
| Instapaper, Matter | Free tier; about $6 to $8/mo | Pleasant reading | Narrow scope |
| Karakeep, Wallabag | Free self-hosted | You own the data | Needs a server |
| Calibre | Free | E-book management and conversion | Dated interface, desktop-centred |
| Goodreads, StoryGraph, Hardcover | Free or freemium | Reading progress, discovery, statistics | Track books, not what you learned from them |

Pocket and Omnivore both shut down, so export and ownership are not theoretical concerns.

### Research, learning and graphs

| App | Price | Pros | Cons |
|---|---|---|---|
| [Zotero](https://www.zotero.org/storage) | Free app; storage from $20/yr ✓ | Best citation handling, open source | Built for references, not for thinking or experiments |
| DEVONthink | Paid, Mac | Powerful search over large archives | Apple only, steep learning curve |
| NotebookLM | Free; higher limits with Google AI plans | Answers grounded in your sources | Works per notebook, not a lifelong archive |
| [RemNote](https://www.remnote.com/pricing) | Free; Pro $8/mo ✓ | Notes and spaced repetition together | Study-centred |
| Anki | Free; iOS app $24.99 once | Excellent review scheduling | Cards live apart from your notes |
| roadmap.sh | Not checked | Ready-made developer learning paths | Not connected to your own notes |
| TheBrain, Kumu, InfraNodus | Freemium or paid | Deep relationship exploration | Specialist analysis tools |

### AI-first "save everything" apps

| App | Price | Pros | Cons |
|---|---|---|---|
| [Recall](https://www.recall.it/pricing) | Free; Plus $10/mo yearly ✓ | Auto-summaries, spaced repetition, API and MCP access | Cloud; summaries can stand in for reading |
| MyMind, Fabric, Saner.AI | About $7 to $8/mo and up | Little manual filing | Limited structure, cloud |

**Recall is the closest competitor** to the capture, AI, review and agent-access parts of this proposal. Capacities and Tana are closest on the object model, and Anytype on privacy. Try all four before building.

## 3. The gaps

1. **Saving feels like learning.** Most apps reward collecting. Few ask what you took from it or bring it back at a useful time.
2. **Knowledge is scattered.** A paper sits in Zotero, its highlights in Readwise, the idea it sparked in Keep, the flashcard in Anki. The links between them are lost.
3. **A forced trade-off.** Local and private (Obsidian, Anytype) tends to mean more setup or less AI. Polished AI apps tend to mean cloud storage.
4. **Links without meaning.** "A links to B" does not say whether A supports, contradicts or came from B. Graph views look good and answer little.
5. **AI blurs authorship.** It becomes hard to tell what you wrote, what a source said and what a model inferred.
6. **Learning is bolted on.** Roadmaps, notes and review rarely share data, so no app can say what you know about a skill.
7. **Research stops at citations.** Experiments, findings and the evidence behind a conclusion have no good home for individuals.
8. **Ideas have no life cycle.** They are written once and never tested, merged or retired.
9. **Organising is a chore.** Users must choose folders, tags and templates before getting any value.
10. **Phones are for capture only.** Triage, review and reading on mobile are usually an afterthought.

## 4. The Aazhi solution

### 4.1 One object model, ten views

Everything is a **node**: a Markdown file with a type, fields and links.

| Your system | In Aazhi |
|---|---|
| Second Brain | The whole vault and its search |
| Personal Wiki | `Person`, `Place`, `Event`, `Topic` nodes with generated backlink pages |
| Digital Library | `Source` nodes with the attached PDF, EPUB or web snapshot |
| Reading Management | Status, progress and highlights on a `Source` |
| Learning Management | `Skill` and `Goal` nodes, roadmaps, review cards |
| Research Management | `Question`, `Experiment`, `Finding`, `Claim` nodes |
| Idea Management | `Idea` nodes with stages: seed, explored, tested, adopted or dropped |
| Bookmark Manager | `Source` nodes of kind "web", saved with an offline copy |
| Note-taking System | `Note` and `Meeting` nodes, daily page |
| Knowledge Graph | Typed links across all of the above |

A bookmark that you read, highlight and learn from stays **one node** throughout. It is never copied between modules.

### 4.2 The loop

1. **Capture** in under three seconds: share sheet, browser clipper, widget, voice, photo, global hotkey. No filing required.
2. **Clarify** in an inbox. Aazhi suggests a type, title and links. You accept with a tap. It asks one question: *why did you save this?*
3. **Connect** with typed links: `supports`, `contradicts`, `derived from`, `example of`, `needed for`.
4. **Return** through the **Tide**, a daily review of about five minutes: a few things to triage, recall or revisit, chosen by what you are working on now.
5. **Use** it. Draft from your own nodes with citations. An item counts as used when it feeds a note, decision, project or answer.

Untouched items fade into the "deep": still searchable, never nagging. Nothing is deleted automatically.

### 4.3 What should set it apart

| Feature | What it means | Gap |
|---|---|---|
| Tide review | One queue for triage, recall and resurfacing | 1, 10 |
| Trace | Every claim links back to the exact passage, page or timestamp | 5, 7 |
| Visible authorship | Your words, source quotes and AI text are marked differently | 5 |
| Typed graph | Ask "what contradicts this?" or "what must I learn first?" | 4 |
| Skill map | A roadmap that shows what you have read, noted and can recall | 6 |
| Research board | Question → experiment → finding → claim, with evidence | 7 |
| Zero-setup start | Three types at first (note, source, idea); more appear when needed | 9 |
| Open by default | Plain files, full export, agent access with your permission | 2, 3 |

### 4.4 Rules for AI

- Suggestions wait for approval; AI never edits your text silently.
- Answers cite your nodes, and say so when your vault has nothing on the subject.
- Search and suggestions run on-device where the hardware allows. Cloud models are opt-in, and the app shows what will be sent.
- Every AI feature can be turned off, and the app remains fully usable.

## 5. Technical design (recommended starting point)

| Layer | Choice | Reason |
|---|---|---|
| Source of truth | Markdown with YAML frontmatter, attachments as files | Readable without Aazhi |
| Index | SQLite with full-text search and a vector extension, rebuildable from files | Fast, local, disposable |
| App shell | Tauri 2 for desktop and mobile | One codebase for Windows, macOS, Linux, iOS, Android |
| Editor | CodeMirror or ProseMirror | Mature web editors |
| Native pieces | Swift and Kotlin for share sheet, widgets, background sync | Capture speed depends on them |
| Sync | CRDT-based (for example Yjs or Loro), end-to-end encrypted | Offline edits merge cleanly |
| Agent access | Local MCP server with read and write permissions per node type | Lets your AI tools use the vault |

Two risks need a prototype before committing:

- **Files versus CRDT.** Keeping plain files and merge history consistent when another editor changes a file is the hardest problem here.
- **Tauri on mobile.** Test editor behaviour, large vaults and the share extension on real phones. Flutter or React Native are the fallbacks.

End-to-end encryption protects sync. Anything you send to a cloud AI model leaves that protection.

## 6. Build order

| Phase | Scope | Move on when |
|---|---|---|
| 0. Prove the loop | Capture, inbox, links, search, daily Tide; desktop plus a phone capture app; folder-based vault | You use it daily and return to saved items |
| 1. Library and reading | PDF, EPUB and web highlights with trace; imports from Obsidian, Notion, Raindrop, Pocket exports, Zotero | Your old material is in and you stop using the old reader |
| 2. Sync and intelligence | Encrypted sync, on-device search, cited answers, MCP server | Sync runs without data loss under deliberate conflict tests |
| 3. Learning and research | Skill map, review cards, research board | Used for a real skill and a real research question |
| 4. Ecosystem | Plugins, publishing, sharing | Outside users ask for it |

**Not in scope for version 1:** real-time team editing, project management, meeting bots, a social network. Each would pull Aazhi into a different market.

## 7. Business model (suggested)

- **Free:** the whole local app, unlimited nodes, export.
- **Aazhi Sync:** around $4 to $5 a month, in line with Obsidian Sync.
- **Aazhi Plus:** around $8 to $10 a month for sync and hosted AI. Bringing your own API key stays free.

## 8. How to know it works

Starting targets, to be revised with real data:

| Measure | Target |
|---|---|
| Captures revisited or linked within 30 days | 40% or more |
| Time from tap to saved on mobile | Under 3 seconds |
| Weeks with at least four Tide sessions | Most weeks |
| Search results found in the first three hits | 90% or more |
| Full export reopens in another Markdown app | Always |

## 9. Test before building everything

1. Run the loop by hand for two weeks in Obsidian or Capacities: an inbox, the "why did I save this?" line and a five-minute daily review.
2. Interview 10 to 15 people who have abandoned a second-brain system. Ask what they saved last month and what they used.
3. If the daily review is skipped, fix that idea first. Aazhi depends on it.

## 10. Open decisions

| Decision | Recommendation |
|---|---|
| Who is it for first? | Individual developers, students and researchers. Start with yourself. |
| Open source? | Open the file format and core; charge for sync and hosted AI. |
| Desktop or mobile first? | Desktop for the core, with mobile capture from the start. |
| Name | Check before launch. Search shows [Aazhi Digital](https://aazhidigital.com/), [AAzhi Technology](https://in.linkedin.com/company/aazhi-technology) and an [Aazhi IAS app](https://play.google.com/store/apps/details?id=co.diy14.ssfzi). Check trademarks, domains and app store listings. |
