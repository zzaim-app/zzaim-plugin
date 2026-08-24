---
name: zzaim-lesson-plan
description: >-
  Write, validate, and export a Korean school lesson plan (수업 지도안) using the
  national curriculum. Use when the user asks for a lesson plan, a 지도안 or
  교수학습과정안, an achievement standard (성취기준) by topic or code, or an export
  to HWPX/한글/Hancom, DOCX, or PPTX. Triggers include "지도안", "수업 계획",
  "성취기준", "차시", "학습목표", "HWPX", "한글 파일로", "lesson plan",
  "Korean curriculum" and "achievement standard".
---

# ZZAIM lesson plans

The outcome of this skill is a lesson plan the teacher can submit: saved in the user's
ZZAIM account and exported to the format their school accepts. HWPX is the default
target in Korea.

Work in Korean unless the user writes in another language.

## Before anything: the connector must be signed in

The ZZAIM endpoint is auth-first — **every** tool, including curriculum search, requires
a signed-in connector. If a request comes back as unauthorized, tell the user to connect
their ZZAIM account and stop; do not retry. Never ask the user for a password, API key,
or token — authentication happens in the OAuth flow, outside the conversation.

## Order of work

1. **Ground the plan in a real achievement standard.** Never invent a standard code.
   - Topic or grade only, no code yet → `search_curriculum`.
   - A code already in hand (e.g. `[4사07-01]`) → `get_curriculum_info`.
   - If search returns nothing usable, say so and ask the user to narrow the subject or
     grade. Do not proceed with a made-up standard.
   - **Carry the curriculum version forward.** Results state their version — the
     database holds both the 2022 revision and the 2024 revision. Copy the version the
     tool returned into the plan. Never assume 2022.
2. **Get the shape before filling it.** Call `get_document_template` and build the draft
   in that shape. `get_lesson_plan_example` shows a filled reference if the structure is
   unclear.
3. **Validate.** Call `validate_lesson_plan` and fix what it names.
   - `valid: true` is **not** a save guarantee. The validator and the save path use
     different acceptance rules, and the tool says so itself. If `save_to_zzaim` later
     rejects the document, fix what **its** message names — not the validator's — and
     save again. Do not resend identical content.
4. **Get a `workspace_id`.** `save_to_zzaim` requires one and there is no default.
   Call `list_my_documents` — it reports a `workspace_id` next to each existing document.
   - If it replies that there are no saved documents, **you cannot get an id through MCP**:
     no tool creates or lists workspaces. Stop and tell the user to open
     <https://zzaim.vercel.app> once and save any document there; after that the id is
     visible to the connector. Say this plainly instead of retrying.
   - ⛔ Never guess, reuse, or fabricate a workspace id.
5. **Show the draft, then save.** Let the user see the plan before writing to their
   account. Then call `save_to_zzaim` with all four required arguments: `kind`
   (`lesson-plan` here), `title`, `content`, `workspace_id`. It returns the document id
   every exporter needs.
6. **Export.** Match the exporter to the document kind:
   - `generate_hwpx` — **`lesson-plan` only.** The default for Korean schools.
   - `generate_docx` — `lesson-plan` or `worksheet`; pass the matching `kind`.
   - `generate_pptx` — **`slides` documents only.** It cannot render a lesson plan. If
     the user wants slides, build and save a `slides` document first, then export that.

   Give the user the returned link and tell them it expires in an hour.

## When HWPX export reports it is not ready

The export tool returns an error result carrying
`{"code":"HWPX_PROFILE_NOT_READY","missingSections":[...],"nextAction":...}`.
**This is the contract working, not a failure.**

1. Read `missingSections` — each entry has a `section` and its `missingFields`, and the
   field names are **relative to that section** (`assessment` + `criteria.high`, not
   `assessment.criteria.high`).
2. Treat the returned list as authoritative and complete for that document. Commonly it
   names `overview` items (핵심역량, 영역, 핵심아이디어, 수업자 의도, 교수·학습 모형) and
   `assessment` items (평가 방법·요소, 상/중/하 기준, 피드백), but the set varies — do
   not work from this example list.
3. Fill them from the curriculum data already retrieved plus the user's own context.
   Where the content is a pedagogical judgement the user should own — assessment
   criteria, teaching intent — draft it and say it is a draft they should review.
4. Save again with `save_to_zzaim`, then retry the export.

Do not retry the export without filling the fields, and do not report this to the user
as a broken tool.

## Rules

- One achievement standard code per 차시 unless the user asks otherwise, and only codes
  returned by the curriculum tools.
- Keep 학습목표 observable and written as a student action.
- Ask at most one clarifying question, and only when 학교급/학년/교과 cannot be inferred
  from what the user said. Otherwise state your assumption and continue.
- Writing to the user's account (`save_to_zzaim`) is the one step that should not be
  silent — show what will be saved first.
