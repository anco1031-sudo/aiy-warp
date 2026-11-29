# 🌀 Aiy Warp Kit

> **Warp Aiy & the team to any platform, any machine.**
> The portable "machine" of the Aiy Ecosystem — **19 agent identities, 23 skills, global rules (`AGENTS.md`)**, and the templates/playbooks that make the soul travel.

The soul lives in markdown. So it can live **anywhere**. The `aiy warp` CLI ships them.

---

## 📦 What's inside

| Path | Contents | Notes |
|---|---|---|
| `AGENTS.md` | Global rules loaded by **every** agent (Uncertainty · Constructive Dissent · Pre-Send Quality Gate · Numeral Standard · Signature · Workspace path discipline) | Installed to `<config>/AGENTS.md` — uses `{{HOME}}` placeholders, see [Setup notes](#-setup-notes-after-install) |
| `agents/` | **19** identity files — `aiy` + 5 heads (`lin`, `sai`, `jean`, `cher`, `kwan`) + 13 executors (including `rin`) | One markdown file per soul, model-agnostic. Canonical frontmatter carries `warp_version`, `department`, `rank`, `reports_to` |
| `skills/` | **23** operational skills (`aiy`, `affiliate-poster`, `obsidian`, `handoff-protocol`, `trading-pipeline`, `warp-sync`, `antivibe`, `book-to-skill`, `team-meeting-room`, …) | Reusable workflows with trigger phrases |
| `plugins/` | opencode v2 plugins — `charcheck` (Pre-Send Quality Gate: ตรวจอักษรต่างภาษาทุกครั้งที่ agent เขียนไฟล์) | host-level, ติดตั้งที่ `<config>/plugins/` |
| `scripts/` | helper ที่ agent เรียกเอง — `check-chars.py` (ตรวจอักษรต่างภาษาแบบ code point) | `*.py` ที่ root ของ `scripts/` = ship ไปด้วย · bash tooling ใน `scripts/<area>/` = host-side |
| `templates/` | Obsidian workspace templates (Daily Log, Knowledge, Reflection, Project) | The memory format |
| `playbooks/` | Team Charter, Architecture Decisions, Knowledge INDEX | The shared rules of engagement |
| `install/` | The `aiy warp` CLI (Go) — install / export / doctor / list / migrate / init-workspace | See `install/README.md` · full spec `install/CLI_SPEC.md` |
| `export/examples/` | Real exported personas (proof of concept) | e.g. Kwan-team conductor, Aiy personal copy |
| `scaffold/` | PARA workspace template for filesystem root (`00-Inbox` … `05-Other`) | "Home system" ของเครื่องใหม่ |
| `docs/WARP.md` | The multi-platform architecture & vision | Start here |

---

## 🚀 Quick start (opencode, today)

### Requirements

| Requirement | Version | หมายเหตุ |
|---|---|---|
| **Go** | **1.26+** | `go 1.26` ใน `install/src/go.mod` — build ด้วย toolchain ที่ใหม่กว่าก็ได้ |
| **OS** | Linux / macOS | cross-platform path handling (`filepath.Join`) — ไม่มี Windows-specific guard |
| **Disk** | ~50 MB | binary + kit ตัวเล็กมาก |
| **Config** | — | ใช้ `~/.config/aiy-warp/warp.config` (host-local) — **ห้าม commit ตัวจริง** (`gitignored`) |

```bash
# 1. Clone the kit
git clone https://github.com/anco1031-sudo/aiy-warp.git ~/aiy-warp

# 2. Build the CLI (static binary, single dep: gopkg.in/yaml.v3)
cd ~/aiy-warp/install/src && go build -o aiy-warp .

# 3. Inspect first — ไม่ต้องเดาว่าอะไรจะถูกเขียน
./aiy-warp list
./aiy-warp doctor            # drift warning ก่อน install เป็นเรื่องปกติ

# 4. Install → agents/ + skills/ + templates/ + playbooks/ + plugins/ + scripts/*.py + AGENTS.md
./aiy-warp install opencode -y
```

Done. Aiy & the other 18 souls are alive on the new machine. Verify with `./aiy-warp doctor` — checks 2–6 should pass (check 1 = installed-state drift is expected until you install).

> 💡 **Prefer no build?** Copy `agents/*.md` → `~/.config/opencode/agents/`, `skills/*` → `~/.config/opencode/skills/`, and `AGENTS.md` → `~/.config/opencode/AGENTS.md` manually. The CLI just automates exactly this.

### 🧩 Setup notes (after install)

1. **`{{HOME}}` placeholder** — `AGENTS.md` (และ `affiliate-poster`) เก็บ path แบบ portable ด้วย `{{HOME}}` เพราะ installer ยังไม่แทนค่า (P1 debt) → แทน `{{HOME}}` ด้วย `$HOME` ของเครื่องนั้นก่อนใช้งานจริง:
   ```bash
   sed -i "s|{{HOME}}|$HOME|g" ~/.config/opencode/AGENTS.md ~/.config/opencode/skills/affiliate-poster/SKILL.md
   ```
   (ถ้าต้องการให้ live เครื่องแม่ตรงกับ repo ทุกประการ — ฝั่งเครื่องแม่ใช้ absolute path ส่วน repo ใช้ placeholder เหมือนเดิม)
2. **Mirror global rules ไป Obsidian (ถ้าใช้ Copilot)** — copy ไป `~/myObsidian/AGENTS.md` แล้วเติม frontmatter `created:` / `updated:` (ระวัง: ห้ามแก้ `created:` ถ้าไฟล์มีอยู่แล้ว):
   ```bash
   cp ~/.config/opencode/AGENTS.md ~/myObsidian/AGENTS.md
   ```
3. **Dependencies ของ skill ภายนอก** (media / office / browser / PDF) — รัน `bash scripts/warp-init.sh` เพื่อเช็ค `tesseract`, `pdftotext`, `ffmpeg`, `playwright`, `python3` modules แล้ว install ตามที่ขาด
4. **ห้ามรัน `install opencode` บนเครื่องแม่** — live config (`~/.config/opencode/`) คือต้นทางใหม่กว่า && การ install ย้อนกลับจะไปทับ `{{HOME}}` ที่ตั้งใจไว้

---

## 🤖 Telling an agent to use the CLI

This kit is a **tool for agents, not just humans** — Aiy & the team can operate `aiy warp` themselves. Give the agent a **goal**, not a command:

| คุณต้องการ | บอก agent แบบนี้ | agent จะรัน |
|---|---|---|
| ย้ายทีมไปเครื่องใหม่ | "install kit ลง opencode บนเครื่องนี้" | `aiy warp install opencode -y` |
| เอา persona ไปใช้ใน web chat | "export persona ของ Kwan เป็น conductor" | `aiy warp export chatgpt --team kwan` |
| ตรวจว่าติดตั้งครบไหม | "เช็ค doctor หน่อย" | `aiy warp doctor` |
| สร้าง workspace ใหม่ | "init-workspace สำหรับเครื่องนี้" | `aiy warp init-workspace --dry-run` (ลองก่อน) |
| อัปเดต frontmatter agents | "migrate identities" | `aiy warp migrate --dry-run` (ลองก่อน) |

**Rules for agents:**
- **Never touch the real `~/.config/` during testing** — always test in a sandbox `HOME` (e.g. `HOME=/tmp/...`), then run the real install only when Louis approves.
- **Never run destructive ops directly** — `migrate`/`init-workspace` first with `--dry-run`, show the diff, then execute.
- **Respect the redaction gate** — if export exits `5` (secret detected), don't bypass with `--allow-identifiers` unless Louis explicitly authorizes it.
- **Read `install/CLI_SPEC.md`** for exact flags, exit codes, and platform behavior before improvising.

---

## 🧭 Warping to other platforms

The same identities adapt to **ChatGPT, Gemini, or any web chat** — the core persona + behavioral directives are platform-agnostic prose.

```bash
# Export one persona for web chat (e.g. Aiy's personal copy)
./aiy-warp export web --agent aiy

# Export a whole department as ONE conductor prompt (team collapses into a single voice)
./aiy-warp export chatgpt --team kwan

# Export to a file instead of stdout
./aiy-warp export gemini --team lin --out lin-team.md
```

**How it works:** web platforms (chatgpt/gemini/web) *condense* each agent (no sub-agent tools there) and *collapse* teams into a conductor that internally role-plays each specialist, then synthesizes one answer.

---

## 🛠 Other commands

```bash
./aiy-warp list                  # what's in the kit (19 agents / 23 skills)
./aiy-warp doctor                # verify installed identities (exit 0 = all good)
./aiy-warp init-workspace        # scaffold a fresh PARA workspace
./aiy-warp migrate               # stamp canonical frontmatter onto agents/ (creates .bak, idempotent)
```

Exit codes: `0` success · `1` runtime · `2` usage · `3` drift · `4` no-op · `5` secret detected. Full spec: `install/CLI_SPEC.md`.

---

## 🔄 Maintaining the kit (sync direction)

```
live (เครื่องแม่: ~/.config/opencode/)  →  repo (canonical, ที่ clone แล้ว push)  →  เครื่องอื่น warp
```

- เครื่องนี้คือ **MASTER** — ทุกการแก้ agent/skill/global rules เริ่มที่ live
- repo คือ **canonical kit** — ต้อง merge กลับเข้าไปแล้ว `git push` ให้เครื่องอื่น pull
- กฎเหล็ก: **agents/*.md = content merge เท่านั้น** (ห้าม copy ทับ canonical frontmatter) · `affiliate-poster` คง `{{HOME}}` · อย่า commit `warp.lock` / `warp.config`
- ใช้ skill `warp-sync` เป็นคู่มือ — มี quality gates บังคับ (CJK scan · `Aiy_Workspace` scan · skill diff · `list`/`doctor`)
- Commit style ตามประวัติ repo: `🔄 sync: …` · `🐛 fix: …` · `🎓 jean: …`

---

## 🔒 Privacy & identifiers

- This repo is the **public "machine"** (body) — identity, skills, rules.
- The **private "soul"** (memory: logs, personal knowledge) lives in a separate private repo / vault.
- The CLI has a **redaction gate**: exporting with real identifiers that aren't allow-listed exits `5` (secret detected). Use `--allow-identifiers <id,id>` only when you explicitly trust the target.
- The repo ships **fake placeholder IDs** in docs/tests — if you fork it, swap in your own.

---

## 🏗 Architecture (19 souls)

```
Louis
  └── Aiy (Strategic Muse & Orchestrator)
        ├── Lin  → Tech/Product pipeline (An, Pao, Mint, Fah, Cloud)
        ├── Sai  → Security pipeline (Pleng)
        ├── Jean → Legal/Education pipeline (Rin — งานสารบรรณ/ครุฑ)
        ├── Cher → Content/Creative pipeline (Ploy, Jewel)
        └── Kwan → Trading pipeline (Fon, June, Bee, Nam)
```

---

## 🧩 External skills (ไม่ ship เต็ม — ตั้งใจ)

บาง skill เป็น **third-party ขนาดใหญ่** (มี LICENSE, tests, hooks, config ของตัวเอง) — kit ship **เฉพาะ `SKILL.md`** (workflow หลัก) แต่ไม่ ship โปรเจกต์ต้นทางทั้งหมด เพราะจะทำให้ repo บวมและตามเวอร์ชันยาก:

| Skill | ใน kit | ต้องตั้งแยกบนเครื่องใหม่ |
|---|---|---|
| `book-to-skill` | ✅ `SKILL.md` | ถ้าต้องการ pyproject/tests/docs ของ upstream → clone แยก |
| `antivibe` | ✅ `SKILL.md` | ถ้าต้องการ `hooks/` + `agents/` + templates → ติดตั้งแยก |
| `obsidian-skills` | ❌ ไม่ ship | vendored git repo 568K (many skills, ไม่มี root `SKILL.md`) → clone จาก upstream แล้ววางที่ `~/.config/opencode/skills/obsidian-skills/` เอง |

Rule of thumb: **kit ship = `SKILL.md` ไฟล์เดียวที่ Louis เขียน/ดูแล** · โปรเจกต์บุคคลที่สาม = external

---

## 🔍 Automatic quality gate (plugins/charcheck)

ปัญหาเดิม: กฎ "ห้ามอักษรต่างภาษาตกค้าง" อยู่ใน `AGENTS.md` แต่ทุกคนต้องจำเอง → 29-Oct-26 อักษรจีน/รัสเซียหลุด **4 ครั้งในวันเดียว** และหลุดซ้ำระหว่างที่กำลังแก้เรื่องนี้

ตอนนี้มีด่านที่ไม่มีวันเหนื่อย:

```
agent เขียนไฟล์ (write / edit / patch)
         ↓
plugins/charcheck → python3 scripts/check-chars.py <ไฟล์>
         ↓ เจออักษร จีน/ญี่ปุ่น/เกาหลี/รัสเซีย/อาหรับ
แนบคำเตือน (เลขบรรทัด + code point) เข้า tool output → agent ต้องแก้ก่อนจบงาน
```

- **ค่าเริ่มต้น `warn`** — เตือน ไม่บล็อก เพราะ false positive มีจริง (บทความภาษาจีน, ชื่อเรื่องต่างภาษา)
- อยากเข้ม: ตั้ง `"plugins": [{ "package": "./plugins/charcheck", "options": { "mode": "block" } }]` ใน `opencode.jsonc` (หรือ `"off"` เพื่อปิด)
- สัญลักษณ์กรีก (`ψ` `Δ` `α`) ถูก allowlist ไว้ — เป็นสัญลักษณ์คณิตศาสตร์ ไม่ใช่การหลุด
- `install` พา `plugins/*/index.ts` + `scripts/*.py` + `AGENTS.md` ไปด้วย (เฉพาะ full kit — `--agent`/`--team` ไม่พา plugin เพราะเป็น host-level)

---

— อัย (Aiy) · Strategic Orchestrator · Sun 29, Nov 26
