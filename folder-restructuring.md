# Project Folder Restructuring Plan - MVP-QRMenu

## Overview
The goal is to restructure the existing planning and brainstorm files into a professional documentation system following the `documentation-templates` skill, while preparing the `backend` and `frontend` directories for implementation.

## Project Type
WEB (FastAPI Backend + ReactJS Frontend)

## Success Criteria
- [ ] Root directory is clean (only essential system files and README).
- [ ] All planning documents are organized within `docs/planning/`.
- [ ] Filing naming follows English standards for documentation.
- [ ] `README.md` follows the professional structure template.
- [ ] `backend/` and `frontend/` folders are ready for development.

## Tech Stack
- Frontend: ReactJS (TailwindCSS)
- Backend: FastAPI (Python)
- Database: Supabase

## File Structure (Target)
```text
/
├── .agent/             # AI Agents and Skills (Keep)
├── backend/            # FastAPI Backend
│   └── .gitkeep
├── frontend/           # ReactJS Frontend
│   └── .gitkeep
├── docs/               # Documentation
│   ├── planning/       # Product Specs, Roadmap, Brainstorms
│   │   ├── mvp-spec.md (from Specific_Brainstorm.md)
│   │   └── mvp-spec.json (from Specific_Brainstorm.json)
│   ├── api/            # API Endpoints (Future)
│   │   └── .gitkeep
│   ├── architecture/   # System Design & Decisions (Future)
│   │   └── .gitkeep
│   └── design/         # UI/UX and Asset Specs (Future)
│       └── .gitkeep
├── CLAUDE.md           # System metadata (Keep)
└── README.md           # Main project entry (Update)
```

## Task Breakdown

### Phase 1: Directory Preparation
- **Task 1.1**: Create necessary directories if they don't exist (`docs/planning`, `docs/api`, `docs/architecture`, `docs/design`).
  - **Agent**: `orchestrator`
  - **Skills**: `clean-code`
  - **INPUT**: Root directory
  - **OUTPUT**: Directory structure
  - **VERIFY**: `dir docs /S`

### Phase 2: File Migration & Renaming
- **Task 2.1**: Move and rename `Specific_Brainstorm.md` to `docs/planning/mvp-spec.md`.
  - **Agent**: `orchestrator`
  - **Skills**: `clean-code`
  - **INPUT**: `Specific_Brainstorm.md`
  - **OUTPUT**: `docs/planning/mvp-spec.md`
  - **VERIFY**: File exists at new path
- **Task 2.2**: Move and rename `Specific_Brainstorm.json` to `docs/planning/mvp-spec.json`.
  - **Agent**: `orchestrator`
  - **Skills**: `clean-code`
  - **INPUT**: `Specific_Brainstorm.json`
  - **OUTPUT**: `docs/planning/mvp-spec.json`
  - **VERIFY**: File exists at new path

### Phase 3: Documentation Updates
- **Task 3.1**: Update `README.md` using the template from `documentation-templates/SKILL.md`.
  - **Agent**: `orchestrator`
  - **Skills**: `documentation-templates`
  - **INPUT**: Current `README.md` and project goal from `mvp-spec.md`
  - **OUTPUT**: Formatted `README.md`
  - **VERIFY**: Read `README.md`
- **Task 3.2**: Create placeholder `.gitkeep` files in empty directories to ensure they are tracked.

## Phase X: Verification
- [ ] All planning files migrated correctly?
- [ ] Root directory contains only `README.md`, `CLAUDE.md`, `.agent/`, `backend/`, `frontend/`, `docs/`?
- [ ] `README.md` content reflects the MVP goals?
- [ ] Build verification (N/A yet)
