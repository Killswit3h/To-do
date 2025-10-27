# To-do

## Features (current)
- Calendar (jobs, multi-day events)
- Employees & Assignments
- Finance (labor cost per project — WIP)
- Sidebar navigation (“shelf”), dark UI

## Planned (near term)
- **Tasks module** (CRUD, autosave, due dates, calendar overlay)
- Email → Task parsing (stubs first)
- OneDrive doc links per Project (MS Graph later)
- Inventory (barcode check-in/out)
- Equipment & fuel cost tracking

---

## Quick Start

```bash
# clone
git clone <YOUR_REPO_URL>
cd my-calendar

# deps
npm i  # or pnpm i

# env
cp .env.example .env
# fill values (see below)

# prisma
npx prisma generate
npx prisma migrate dev -n "init"

# dev
npm run dev
