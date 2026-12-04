# MemorIA

> Permanent external memory, local-first and AI-friendly.

**MemorIA** is a permanent external storage system: a folder of Markdown files that any editor, sync tool or AI agent can read and write, without depending on a specific application. Applications are interchangeable layers; the files are the asset.

[Galego](README.md) · [Installation and infrastructure](SETUP.en.md)

## Manifesto

1. Memory should not live inside an application.
2. A text file is the smallest unit of freedom.
3. AI can read and write, but humans curate.
4. Sync is convenience; backup is survival.
5. The minimum structure is the one that lets you start today.
6. Organization emerges from use, not from a perfect taxonomy.
7. If the system survives a change of application, it is well designed.

## What it is and what it is not

**It is:**

- A convention of folders and Markdown files.
- A permanent external memory readable by people and machines.
- A local-first system that works without the Internet.
- An optional infrastructure for sync, history and backup.
- A base for any editor or AI agent to work with your files.

**It is not:**

- An application.
- A proprietary database.
- A cloud service.
- A sync system.
- A backup by itself.
- A replacement for thinking or human curation.

## Philosophy

- **Portability:** Markdown, UTF-8 and open or widely compatible formats.
- **Autonomy:** local-first and offline-first; texts and images live on your disk.
- **Application independence:** Obsidian, Logseq, VS Code, Neovim, a text editor or an AI agent are clients, not owners.
- **Durability:** history and independent backups, with restore tests.
- **Simplicity:** shallow folders, few rules and emergent organization.
- **Lightness:** optimized images; originals kept in a separate photo archive.
- **AI as an assistant:** readable context, clear boundaries and human review.
- **Layered privacy:** sensitive material is separated and not published.
- **Interoperability:** any tool that understands files can take part.

The central idea is simple: **knowledge belongs to the files, not to the application that opens them**.

## Layered architecture

| Layer | Responsibility | Examples |
|---|---|---|
| Data | Markdown, images, PDFs | file system |
| Application | edit, read, search | Obsidian, VS Code, Logseq, Neovim, CLI |
| Sync | replicate across devices | Syncthing, Nextcloud, git-annex |
| Private network | connect devices | Tailscale, WireGuard |
| History | version changes | Git |
| Backup | recover from loss | Restic, Borg |
| AI | summarize, search, suggest links | local or cloud agents |

```text
Editor / AI ─── Markdown files ─── Sync ─── Server
                                      │
                                      ├── History (optional)
                                      └── Backup
```

Layers are replaceable. If an application disappears tomorrow, the Markdown folder remains.

### Minimum viable setup

One folder, one text editor and this structure:

```text
MemorIA/
├── 00-Inbox/
├── 01-Ideas/
├── 02-Zettelkasten/
└── HOME.md
```

No server, sync, Git or AI is required to start.

### Full infrastructure

- Sync across devices.
- Private network.
- Git history.
- Independent backups.
- AI assistant with controlled access to the files.

The infrastructure is described in [SETUP.en.md](SETUP.en.md).

## Generic structure

```text
MemorIA/
├── 00-Inbox/              # Unprocessed GTD capture
├── 01-Ideas/              # Fleeting notes, questions, sparks
├── 02-Zettelkasten/       # Permanent, atomic, linked notes
├── 03-Personal/           # Example domain
├── 04-Deportes/           # Example domain (Sports)
├── 05-.../                # User-defined domains
├── 90-Arquivo/            # Inactive material (Archive)
├── 99-Recursos/           # Images, PDFs and attachments (Resources)
├── HOME.md                # Entry map
├── README.md              # Philosophy and structure
├── SETUP.md               # Infrastructure
└── AGENTS.md              # Rules for AI assistants
```

The template folders use Galician names: `04-Deportes` = Sports, `90-Arquivo` = Archive, `99-Recursos` = Resources. Rename them freely in your own vault. `HOME.md` is provided in Galician as a template; translate it when you adapt the vault.

| Folder | Purpose |
|---|---|
| `00-Inbox` | Everything enters here unclassified. Empty it during the weekly review. |
| `01-Ideas` | Fleeting notes, questions, possibilities and early projects. |
| `02-Zettelkasten` | Permanent notes, one idea per note, with links and sources. |
| `03-Personal` | Example domain: health, family, administration. |
| `04-Deportes` | Example domain: training, gear, races. |
| `05-...` | Your own domains: books, work, cooking, music, etc. |
| `90-Arquivo` | Inactive material that is not deleted. |
| `99-Recursos` | Images, PDFs and other attachments. |
| `HOME.md` | General map and entry point. |

General rules:

- At most two levels of depth.
- One idea per file.
- Descriptive and stable names.
- `YYYY-MM-DD` for dated notes.
- Relative links.
- Tags for cross-cutting themes; not a folder per tag.
- Archive before deleting.

Adding a new domain is as simple as creating `05-Books/`, adding a `README.md` or `HOME.md` inside if needed, and linking it from `HOME.md`.

## GTD lite + Zettelkasten

### GTD lite

GTD (Getting Things Done) manages commitments. MemorIA does not need a separate GTD folder:

| Practice | Where it lives |
|---|---|
| Capture | `00-Inbox` |
| Clarify | `01-Ideas` |
| Projects and areas | user domains (`03-...`, `04-...`, etc.) |
| Archive | `90-Arquivo` |
| Review | weekly review |

Project and domain folders are already GTD. Lists of next actions, “waiting for” or “someday” can be notes with tags and statuses inside `01-Ideas` or the domains.

### Zettelkasten

Zettelkasten develops ideas. The basic practice:

1. **Fleeting notes:** quick thoughts in `01-Ideas`.
2. **Literature notes:** source summaries, with `source` in the frontmatter.
3. **Permanent notes:** one idea per note, written in your own words, in `02-Zettelkasten`.
4. **Links:** connect related notes; links are part of the value.
5. **Maps of content:** index notes that group and orient.

A permanent note is not a copy of a book or a task list. It is your own idea: small, reusable and connected.

### How they combine

- GTD decides **what to do**.
- Zettelkasten decides **what to think and how to connect it**.
- `00-Inbox` captures.
- `01-Ideas` clarifies and incubates.
- `02-Zettelkasten` preserves and connects.
- Domains preserve context and projects.
- `90-Arquivo` closes cycles.

## Workflow

1. **Capture** in `00-Inbox` without thinking about organization.
2. **Clarify** during review: task, idea, reference, archive.
3. **Promote** ideas to `02-Zettelkasten` or a domain.
4. **Connect** related notes.
5. **Express** knowledge in writing, projects or conversations.
6. **Archive** what is no longer active.

### Weekly review

- [ ] Empty `00-Inbox`.
- [ ] Review `01-Ideas`.
- [ ] Update projects and next actions.
- [ ] Add links to new notes.
- [ ] Review permanent notes without connections.
- [ ] Check sync and backups.
- [ ] Archive inactive material.

## AI-friendly conventions

MemorIA is AI-friendly because its files are readable, stable and contextualized. Not because it depends on a specific model.

Rules:

- Standard Markdown, UTF-8, no plugin-only syntax.
- Minimal, consistent frontmatter:
  ```yaml
  ---
  title: ...
  created: YYYY-MM-DD
  tags: []
  source: ...
  status: ...
  ---
  ```
- One idea per note.
- Descriptive names.
- Relative links.
- `HOME.md` as the context map.
- `AGENTS.md` as the contract with AI.
- Sources cited and uncertainty marked.
- Clear separation between your notes, sources and attachments.

Summary of the [AGENTS.md](AGENTS.md) contract:

- Read `README.md` and `HOME.md` before acting.
- Do not move, rename or delete without confirmation.
- Preserve frontmatter and links.
- Use `99-Recursos` for attachments.
- Do not access `03-Personal` without explicit permission.
- Cite sources and do not invent.
- Make small, reviewable, explainable changes.

Example AI tasks:

- “Read `00-Inbox` and propose a weekly review.”
- “Find notes in `02-Zettelkasten` without links.”
- “Summarize this source into a literature note.”
- “Suggest links between new and existing notes.”
- “Do not delete anything; propose a diff.”

A vector database is not required to start. A good index, clear names and tools such as `rg` or `fd` solve most cases.

## Durability, privacy and ownership

- **Open formats:** Markdown, UTF-8, WebP/PNG/JPEG images and PDFs.
- **History:** Git is optional but recommended.
- **Backups:** Restic or Borg to an independent destination.
- **3-2-1:** three copies, two media, one off-site.
- **Restore tests:** an unverified backup is not a backup.
- **Sync ≠ backup:** Syncthing replicates; it does not protect against deletion or corruption.
- **Privacy:** separate sensitive material, protect backups and do not publish personal repositories.
- **Git history:** it may retain deleted information; review before publishing.
- **Secrets:** outside the vault.

Ownership is a consequence of design: if the data is local files in open formats, you do not depend on the survival of a company or an application.

## Getting started

1. Copy this structure into a local folder.
2. Edit [HOME.md](HOME.md) with your map.
3. Open the folder with any Markdown editor.
4. Capture for a week in `00-Inbox`.
5. Do the first weekly review.
6. Add sync, Git and backups when you need them.

For the full infrastructure, see [SETUP.en.md](SETUP.en.md).

## Origin and inspiration

MemorIA grew out of the practice of migrating a personal library from a proprietary tool to Markdown files. The experience confirmed three ideas:

- Data should outlive applications.
- Organization should be able to grow without giving up simplicity.
- AI is more useful when its boundaries and context are explicit.

The main methodological references are:

- **GTD:** David Allen, *Getting Things Done: The Art of Stress-Free Productivity* (2001; revised edition 2015). Official site: <https://gettingthingsdone.com/>.
- **Zettelkasten:** Sönke Ahrens, *How to Take Smart Notes: One Simple Technique to Boost Writing, Learning and Thinking* (2017; second edition 2022).
- **Zettelkasten, original source:** Niklas Luhmann, “Kommunikation mit Zettelkästen. Ein Erfahrungsbericht” (1981); English translation: “Communicating with Slip Boxes”, <https://luhmann.surrey.ac.uk/thinking/communicating-with-slip-boxes>.

Reference tools: [Obsidian](https://obsidian.md/), [Syncthing](https://syncthing.net/), [Tailscale](https://tailscale.com/), [Git](https://git-scm.com/), [Restic](https://restic.net/) and [BorgBackup](https://borgbackup.readthedocs.io/).

References are inspiration, not dependencies.

## License

- Documentation: [CC BY-SA 4.0](LICENSE).
- Future scripts: [MIT](LICENSE-MIT).

---

**Applications are replaceable. Knowledge is the asset.**
