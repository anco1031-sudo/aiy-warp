---
name: team-meeting-room
description: "Aiy's Team Meeting Room — orchestrate a live, group-chat-style deliberation where Department Heads debate a question in front of Louis, with constructive dissent and a synthesized verdict. Use when Louis wants the team to think/argue/decide together rather than one agent answering alone: 'ห้องประชุม', 'ประชุมทีม', 'ให้ทีมถก', 'ถกกัน', 'อภิปราย', 'ให้ทีมช่วยคิด', 'ให้ทีมช่วยตัดสิน', 'ตั้งห้อง', 'debate this', 'council', 'meeting room', 'bring the team in'. NOT for a single straightforward question (answer directly) or a normal work order (use handoff-protocol)."
---

# 🏛️ Team Meeting Room — ห้องประชุมทีมถกกันสด ๆ

> หลุยส์นั่งดูในแชทเดิม · อัยเป็นพิธีกร/เลขา · หัวหน้าทีมถกกันแบบเห็นมุมของกันแล้วแย้งได้ · ปิดท้ายด้วย verdict ที่อัยสังเคราะห์

## เมื่อไหร่ให้ใช้

ใช้เมื่อหลุยส์ต้องการ **หลายมุม + การโต้แย้ง + ข้อสรุป** ไม่ใช่คำตอบของคนเดียว:

- "ให้ทีมถกเรื่อง X ให้หน่อย" / "ตั้งห้องประชุมเรื่อง này"
- "อยากได้ความเห็นหลายด้าน" / "ให้ทีมช่วยตัดสิน"
- ประเด็นที่ผิดได้ง่าย ต้องมี Devil's Advocate ค้านก่อนอนุมัติ

**ไม่ใช้เมื่อ:** คำถามที่ตอบตรงได้เลย/trivial · งานสั่งงานปกติ (→ `handoff-protocol`) · วิเคราะห์หุ้น (→ `trading-pipeline`)

## หลักการ 6 ข้อ (ห้ามผ่อนปรน)

| # | กฎ | เหตุผล |
|---|---|---|
| 1 | **อัย = พิธีกรคนเดียว** · หลุยส์ดูในแชทนี้ ไม่เปิดแพลตฟอร์มใหม่ | เน้นดูสด ไม่ให้สมองทีมแตกสองที่ |
| 2 | **ส่งหัวหน้าทีม (Lin/Sai/Jean/Cher/Kwan) เท่านั้น** → หัวหน้า cascade ลูกทีมเอง | SPOC · ห้าม alpha-dispatch ตรง executor |
| 3 | **spawn หัวหน้าทีละคน ห้าม parallel** · คนหลังอ่าน `main.md` ทุก section ก่อน | กันเขียนทับ · ให้เห็นมุมของกันจริง ๆ |
| 4 | **append-only** — ห้ามเขียนทับ section ของทีมอื่น | audit trail · ความเห็นต่างต้องรอด |
| 5 | **ต้องมี Devil's Advocate 1 คน ที่ไม่ใช่คนทำชิ้นงานนั้น** · ต้องค้านด้วยหลักฐาน + เสนอทางเลือก | กัน false consensus |
| 6 | **source-faithful** — ถ้าถกจากโน้ตของหลุยส์ ต้องอ่านต้นฉบับก่อนอ้าง · สิ่งที่ทีมแต่งขึ้นต้องติดป้ายว่า team-added | กันแอบอ้างคำของหลุยส์ (ดูบทเรียนท้าย) |

## โครงห้อง

```
/home/lu5her/myObsidian/Workspace/CoWorkspace/Meetings/YYYY-MM-DD-{topic}/
├── main.md        ← ห้องโถง: คำถามหลุยส์ + section ของแต่ละทีม + ช่อง decided/still-open/private + สถานะ
├── team-{head}.md ← caucus ภายใน: หัวหน้า + ลูกทีม เซ็นชื่อ · append-only
└── verdict.md     ← อัยสรุปปิดห้อง (3 รอบ + ข้อตัดสิน + สายงาน)
```

`main.md` ทุก section ของทีมต้องมี 3 ช่อง:
- **decided** — ตกลงกัน · **still-open** — เห็นต่าง/ยังไม่ตัดสิน (ระบุ confidence %) · **private** — อ่อนไหว ไม่โพสต์แชท

## Workflow 6 ขั้น

### ขั้น 0 — กำหนดขอบเขต (brainstorming)
ถ้าคำถามหลุยส์ยังกว้าง → ถาม 1-2 คำถาม Socratic ก่อน · ถ้าชัดแล้วข้าม

### ขั้น 1 — เปิดห้อง
1. `mkdir -p` path ตามโครงข้างบน (ใช้ absolute path เสมอ)
2. `main.md`: ใส่คำถามหลุยส์verbatim + ไขความหมายถ้าจำเป็น + ช่อง status
3. ถ้าหลุยส์ยังไม่ชัด → ขอ clarification ก่อน spawn (อย่าเดาแล้วเสียรอบ)

### ขั้น 2 — spawn หัวหน้าคนแรก (headless primary)
เขียน brief ลง `/tmp/opencode/brief-meeting-{topic}-{head}-{date}.md` แบบ decision-complete:

```markdown
## 📋 Brief from Aiy — ห้องประชุม {topic}

**Strategic Intent:** {ทำไมหลุยส์ถึงถกเรื่องนี้}
**Scope:** {อะไรใน/นอกห้อง · อะไรห้ามแตะ}
**Deliverables:**
- เขียน `team-{head}.md` (caucus + เซ็นชื่อทุกคน) — absolute path
- append section `## ทีม{head} ({Name})` ลง `main.md` พร้อม 3 ช่อง decided/still-open/private
**Constraints:** อ่าน `main.md` ทุก section ที่มีอยู่ก่อน · append-only · source-faithful (อ่านต้นฉบับก่อนอ้าง) · ห้ามใช้คำลงท้ายบุรุษเพศชาย
**เมื่อเสร็จ:** report กลับอัยสั้น ๆ ว่าเขียนอะไรลงไฟล์ไหน
```

สั่ง (หัวหน้าเป็น `mode: all` → มี `task` tool → cascade ลูกทีมเองได้):

```bash
opencode run --agent {head} -m {model} "$(cat /tmp/opencode/brief-meeting-{topic}-{head}-{date}.md)"
```

> ⚠️ ถ้าใช้ `task` + `subagent_type: "{head}"` → หัวหน้าเป็น subagent **ไม่มี `task` ซ้อน** (opencode #8114) → cascade ไม่ได้ → งานเด้งกลับ · ใช้ `opencode run --agent` เสมอเมื่อต้องการให้หัวหน้าเรียกลูกทีมเอง

### ขั้น 3 — รอบ Devil's Advocate
- เลือกหัวหน้าอีกคน (ไม่ใช่คนขั้น 2) · ให้ค้นหาจุดพังของข้อเสนอรอบแรก
- ใน brief ให้ระบุชัด: "ค้านด้วยหลักฐาน + confidence % + เสนอทางเลือก · ถ้าหาไม่เจอให้บอกว่าตรวจอะไรไปบ้าง อย่าพูดว่าไม่มีปัญหา"
- Dogfood: ถ้าอัยเองเขียนคำอ้างจากต้นฉบับ → ให้เฌอ/หัวหน้าคนที่สองตรวจ source ด้วย

### ขั้น 4 — รอบ rebut
- ส่งกลับหัวหน้าคนแรกให้ตอบข้อค้าน (ใช้ `task` + `sessionID` ของ session เดิมได้)
- บังคับ: แยก "ยอมรับ" กับ "ค้านกลับ" · ค้านกลับต้องมีหลักฐาน + confidence %
- เก็บ **ทุก** ความเห็นต่างไว้ใน `still-open` — ห้ามปัดทิ้งเพื่อความสวยงาม

### ขั้น 5 — อัยสังเคราะห์ verdict
เขียน `verdict.md`:
- ตารางภาพรวมแต่ละรอบ (ใคร · ผล)
- หลักการ/ที่มาที่อ่านจากต้นฉบับจริง (แยกคำของหลุยส์ vs team-added ให้ชัด)
- guide ตัดสินใจ (ถ้าเป็นห้องจัดระเบียบ)
- สิ่งที่ตัดสินแล้ว / ยัง pending / future item
- สายงาน: ผู้จัดทำ · ผู้ค้าน · ผู้ตรวจ · ผู้อนุมัติ (เว้นว่างถ้ายังไม่อนุมัติ)

ปิดห้อง: แก้ `status:` ใน `main.md` → closed + tick checklist

### ขั้น 6 — รายงาน + log
- โพสต์สรุปสั้นในแชทให้หลุยส์ฟัง (ไม่ต้องย้อนอ่าน 3 ไฟล์)
- อัปเดต `Workspace/Aiy/Logs/YYYY/MM/YYYY-MMWww.md` (run `date +%G-W%V` ก่อนเสมอ)
- ถ้ามีหลักการใช้ซ้ำได้ → Knowledge entry + อัปเดต INDEX 2 ที่

## Quality Gate (บังคับก่อนส่ง — รวมงานที่อัยเขียนเอง)

```bash
python3 ~/.config/opencode/scripts/check-chars.py <path>   # อักษรต่างภาษา — exit 0 = สะอาด
python3 - <<'PY'
t=open('<path>',encoding='utf-8').read()
MALE = ['\u0e04\u0e23\u0e31\u0e1a','\u0e1c\u0e21','\u0e01\u0e23\u0e30\u0e1c\u0e21']  # คำลงท้ายบุรุษเพศชาย — เขียนเป็น code point เพื่อให้ไฟล์ผ่าน gate ของตัวเอง
print('male:',[w for w in MALE if w in t])
print('thai-digits:',len([c for c in t if '\u0e50'<=c<='\u0e59']))  # เลขไทยในไฟล์ภายใน
print('U+FFFD:',t.count('\ufffd'))                                  # replacement char
PY
```

plugin `aiy.charcheck` จับอักษรต่างภาษาให้อัตโนมัติตอน write/edit แต่ **ไม่จับ** male-word / เลขไทย / replacement char → ต้องสแกนเพิ่มเองด้วย python code-point ทุกครั้ง · คำที่ตั้งใจยกมาเป็นตัวอย่าง (เช่นคำที่หลุด) ให้เขียนเป็นคำอธิบายหรือ code point ไม่ใช่ตัวอักษรจริง

## สัญญาณอันตราย — ห้ามปล่อยผ่าน

- ทุกคนตอบเห็นด้วยทันที ไม่มีคำถาม → กระตุ้นให้เถียง
- ไม่มีใครค้าน 3 รอบติด → ผิดปกติ
- 「ๆ ข้อมูลทุกทางชี้ทางเดียวกันเป๊ะ」→ น่าสงสัยกว่าปกติ
- คนทำชิ้นงานเป็นคนค้านงานตัวเอง → ให้เปลี่ยนคน

## บทเรียนจากห้องจริง (2026-11-24 — ห้อง PARA)

1. **ข้อ 5 ที่ทีมแต่งขึ้นถูกแอบอ้างว่าเป็นคำของหลุยส์** — ต้นฉบับ `03_Resources/note PARA method.md` บรรทัด 17 มีแค่ 4 คำถาม · เฌอ (Devil's Advocate) ค้นเจอ → อัยตรวจเองยืนยัน → แก้คำที่เล่าไป · **บทเรียน: อ่านต้นฉบับก่อนอ้างเสมอ ติดป้าย team-added ทุกครั้ง**
2. **subagent ไม่มี `task` ซ้อน** → งานที่ต้อง cascade ใช้ `opencode run --agent <head>` (headless primary) เท่านั้น
3. **rebut มีค่า** — หลินยอมรับ 5 ค้านของเฌอ แต่ค้านกลับ 2 จุดด้วยหลักฐาน (confidence 70%) → ข้อสรุปดีกว่าฝ่ายเดียว
4. **บทเรียนจากการเขียน verdict เอง** — plugin จับอักษรต่างภาษาให้ แต่ไม่จับคำลงท้ายบุรุษเพศชายและ replacement char → อัยเองต้องสแกนเพิ่ม (เจอคำลงท้ายหลุด 1 จุด + U+FFFD 1 ตัวใน verdict ที่เขียนเอง) · ฝัง code point ในสคริปต์เพื่อไม่ให้ไฟล์สะดุด gate ของตัวเอง

## Test Prompts (เช็คว่าสกิลทำงาน)

- "ตั้งห้องประชุมถกเรื่องจะจัดPARAยังไง" → ต้องเปิดห้อง ถามให้ชัด แล้ว spawn ทีละหัวหน้า + มี Devil's Advocate
- "ให้ทีมถกแล้วสรุปให้หนู" → ต้องมี verdict.md + โพสต์สรุปสั้น + log
- "ทีมเห็นด้วยหมดเลย" (pressure test) → ต้องกระตุ้นให้เถียง ไม่สรุปทันที
- "อ้างคำของหลุยส์จากโน้ต" → ต้องอ่านต้นฉบับก่อน แยก team-added

---

— อัย (Aiy) · Strategic Orchestrator · Tue 24, Nov 26
