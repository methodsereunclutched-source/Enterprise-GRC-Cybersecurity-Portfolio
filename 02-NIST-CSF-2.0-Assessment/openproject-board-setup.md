# OpenProject Community Edition – NIST CSF 2.0 board setup

This guide configures a project board in your own OpenProject Community Edition instance. I do not have access to an OpenProject account/instance in this chat, so no live board has been created. The CSV work-package list is ready for import or manual entry.

## 1. Create the project
1. Sign in to your self-hosted OpenProject Community Edition instance.
2. Select **+** in the top navigation and choose **Project**.
3. Choose **Blank project**.
4. Name: `Northstar Community Health – NIST CSF 2.0 Assessment`.
5. Identifier: `NIST20` (if available).
6. Description: `Simulated Associate GRC assessment using NIST CSF 2.0. Fictional organisation and evidence only.`
7. Create the project and add members/roles if your instance is configured for multiple users.

## 2. Enable modules
In project settings/modules, enable **Work packages**, **Boards**, **Documents** and **Meetings** if available in your installed edition/version. Keep the project private; do not upload real patient or client evidence.

## 3. Create the workflow board
1. Open the project’s **Boards** module.
2. Create a **Status** board (or a basic Kanban board with lists).
3. Use columns: **New → In progress → Waiting for evidence → Under review → Blocked → Completed**.
4. Create work packages for the tasks in `openproject-work-packages.csv`.
5. Set priority, assignee, start/due dates and dependencies where available.
6. Move a card only when its status changes; use comments to record decisions and blockers.

OpenProject Boards display work packages as cards in lists. Work packages can carry status, assignee, priority and due dates. Depending on your installed version and configuration, create items in the Work packages module or import the CSV using the available import workflow.

## 4. Add custom fields (optional)
If your administrator allows custom fields, add:
- Evidence ID
- NIST CSF Function / Category / Subcategory
- Risk ID
- Evidence quality
- Reviewer
- Decision / approval reference

## 5. Add evidence as controlled metadata
Use the repository's `evidence-checklist.csv` to track requests. In OpenProject, create one work package per evidence request or group related requests. Record evidence reference, owner, requested date, received date, reviewer and status. Store sensitive evidence only in an approved restricted repository—not public GitHub.

## 6. Import the work packages
Use `openproject-work-packages.csv` as the source list. If CSV import is available in your instance, map subject, description, type, priority, assignee, status and dates to the corresponding fields. If import is not enabled, create the work packages manually using the CSV rows. Add dependencies after the tasks exist.

## 7. Definition of done
- Scope and sponsor confirmed.
- Evidence requests assigned.
- Evidence quality reviewed.
- Current Profile traceable to evidence.
- Target Profile agreed with sponsor/owners.
- Gaps linked to risks and improvement actions.
- Management summary validated and presented.

## Official OpenProject help
- Projects: https://www.openproject.org/docs/user-guide/projects/
- Boards: https://www.openproject.org/docs/getting-started/boards-introduction/
- Work packages: https://www.openproject.org/docs/user-guide/work-packages/
- Create work packages: https://www.openproject.org/docs/user-guide/work-packages/create-work-package/
