# Release Note Generation Standard for Microsoft 365 Copilot

**Version:** 1.0  
**Effective date:** 2026-12-01  
**Purpose:** Enable another Microsoft 365 Copilot account to generate Excel release notes and Word System Change Request documents that follow the same approved structure, formatting, wording, and quality standard.

---

## 1. Required inputs

Before generating a release note, obtain:

1. The latest approved Excel release-note template.
2. The latest approved Word change-request template.
3. Environment: DR, PRD, or another named environment.
4. Change purpose and scope.
5. Target server names and server roles.
6. Whether each server is physical or virtual.
7. Operating system before and after the change.
8. Submission/request date.
9. Planned operation date and approved maintenance window.
10. Responsible parties.
11. Backup, rollback, fallback, verification, and impact requirements.
12. Patch list, or confirmation that it should remain `NIL`.
13. Request number. If it is not supplied, use `TBD`; never reuse a request number from a reference document.

Do not invent missing technical facts. Use `TBD` or state the planning assumption explicitly.

---

## 2. Source priority

Use sources in this order:

1. The user's latest amended Excel and Word files.
2. The latest approved release note for the same system and environment.
3. Approved release notes for the same system in another environment.
4. Older templates only for fields not defined in newer files.

The amended files are authoritative. Do not copy obsolete dates, server names, request numbers, patch lists, or impact statements from an older sample.

---

## 3. Non-negotiable formatting rule

Treat the supplied Excel and Word files as exact templates, not as general visual references.

Preserve every box and table cell, font family, font size, bold, underline, font color, fill, border, merged cell, row height, column width, alignment, wrapping, hidden row or column, frozen pane, filter, number format, print setting, header, footer, signature block, and approval block.

Replace content only. Do not redesign, simplify, normalize, or restyle the template.

---

## 4. Excel workbook standard

### 4.1 Required worksheets

Preserve these worksheets and their order:

1. `Action Plan`
2. `Fallback`
3. `Patch List`
4. `Server List (PRD)` or `Server List (DR)`, according to the environment

### 4.2 Action Plan format

Use the following columns in this exact order:

1. Item No.
2. Tasks
3. Duration (in mins)
4. From Date
5. From Time
6. To Date
7. To Time
8. Responsible Parties
9. Corresponding Server
10. Impact Assessment

Preserve Arial 12 pt, cyan headers, yellow section rows, wrapped text, borders, merged From/To headings, frozen rows 1 to 3, the complete AutoFilter range, and existing duration/date/time formats.

### 4.3 Preferred sequence

1. Backup Check and Environment Preparation
2. Main implementation or upgrade
3. Service Verification
4. Health Check and Completion

Include separate closing tasks for infrastructure health check, SolarWinds health-check report, and notification to CSD and related parties.

### 4.4 Preferred wording

Reuse these approved phrases when applicable:

- `Ensure successful regular backup`
- `Snapshot the VM as a short rollback window`
- `Cloned the VM as a mid term rollback window`
- `Use Acronis Backup to create full disk-level backup images of both physical NetBackup Media Servers`
- `Copy the Acronis backup images to staging server and ensure patch the current OS fully`
- `Health check CHI and iCRMS infra (e.g. delete snapshots after upgrade successfully)`
- `Generate SolarWinds health check report`
- `Notify CSD and related parties on task completion`

For Windows Server upgrades, use the detailed five-step wording:

1. Mount the Windows Server 2022 ISO.
2. Run setup and choose keep files, settings, and apps.
3. Let the server reboot until setup completes.
4. Health check on OS version, Application Service, Domain.
5. Apply the license key.

### 4.5 Responsible-party format

For the amended NetBackup PRD example, use:

`LPS - Kabo Ip/Kelvin Tsui / Steven Chow/Eric Chan`

Use the parties supplied for each new case and keep punctuation and ordering consistent.

### 4.6 Time calculations

- Use formulas for derived end times wherever practical.
- Calculate elapsed time based on dependency order, not by adding parallel task durations.
- Parallel tasks share the same window and count once toward elapsed maintenance time.
- Preparation may be scheduled on the day before implementation.
- Excel should keep the detailed engineering timeline; Word may use a higher-level approved maintenance window.
- If backup size or throughput is unknown, label the duration as a planning estimate.
- Do not deliver formula errors.

### 4.7 NetBackup PRD example

- Day before: regular backup, Master Server snapshot, Master Server clone, Acronis images of both physical Media Servers, and copy images to a staging server.
- Operation day: upgrade the Master Server and both Media Servers in parallel.
- Then verify NetBackup communication and services, run controlled backup/restore testing, perform infrastructure health checks, generate the SolarWinds report, and notify completion.

Recalculate dates and times for every new case. Do not blindly reuse example dates.

### 4.8 Fallback worksheet

For physical NetBackup Media Servers:

1. Fallback by Acronis backup image.
2. Boot with Acronis recovery media.
3. Connect to approved network or attached storage containing the validated image.
4. Restore the full disk image and power on the server.

For a virtual NetBackup Master Server, retain snapshot fallback, cloned-VM fallback, health check, and completion notification.

### 4.9 Patch List

- Preserve layout and styles.
- Keep entries as `NIL` unless actual patch information is supplied.
- Do not copy an old DR patch list into a new PRD release note.
- Update `Patch List as of:` appropriately.

### 4.10 Server List

Use the correct environment, include the required target servers, and preserve owner, OS, Apply flag, formulas, filters, and hidden summary rows.

---

## 5. Word System Change Request standard

### 5.1 Preserve the form

Keep these original sections and boxes:

1. Request metadata
2. Request Detail
3. Impact Assessment
4. Comment
5. Technical Advisor
6. Authorization
7. Implementation
8. Verification

Preserve signature fields and approval formatting unless replacements are supplied.

### 5.2 Request metadata

- Request Date: actual submission date.
- Expected Delivery Date: planned operation date or range.
- Purpose: identify system, action, and environment; prefer `at PRD site` for Production cases.
- Deployment Environment: use `Production` when following the amended example.
- Unknown request number: use `TBD`; never reuse a number from a sample.

### 5.3 Request Detail order

1. Background
2. Action Plan
3. Backup Plan
4. Fallback Plan
5. Upgrade Hostname List
6. Deployment Schedule
7. Detail Release Notes

Preferred heading:

`Upgrade Hostname List for Windows Server 2016 upgrade to Windows Server 2022:`

### 5.4 Word wording style

Use concise approved language, including when applicable:

- `Copy the Acronis images to staging server.`
- `NetBackup Master Server: VM snapshot and cloned VM.`
- `NetBackup Media Servers: full disk-level Acronis images for both physical servers.`
- `NetBackup Master Server: Restore the pre-upgrade VM snapshot or cloned VM.`
- `NetBackup Media Servers: Restore from Acronis recovery media and restore the validated full disk image.`

Consistency with approved wording is more important than rewriting it into another style.

### 5.5 Deployment Schedule table

Preserve four columns:

1. Environment
2. Date
3. Timeslot
4. Remark

Word may use the higher-level authorization window while Excel contains detailed preparation and engineering tasks. They must not contradict each other.

### 5.6 Impact Assessment

For similar NetBackup PRD changes, follow the approved pattern:

- State there is no impact to iCRMS service.
- State that the upgraded OS version was tested and verified in Non-production and DR before Production.

Do not replace an approved impact statement with a different interpretation unless requested.

---

## 6. Cross-document consistency checks

Compare Excel and Word for environment, dates, maintenance window, server names and roles, OS versions, action sequence, backup, fallback, responsible parties, impact wording, release-note filename, and request number.

The approved exception is that Excel may contain detailed pre-work while Word shows the higher-level maintenance window.

---

## 7. Quality assurance workflow

### Excel

1. Start from the latest approved workbook.
2. Copy styles from corresponding template cells and rows.
3. Modify values and formulas without overwriting established formatting.
4. Check merged cells, panes, filters, hidden rows, print area, widths, and heights.
5. Recalculate and confirm there are no formula errors.
6. Render and visually inspect every relevant worksheet.
7. Validate the workbook for Microsoft Excel compatibility.

### Word

1. Start from the latest approved document.
2. Edit existing cells and paragraphs rather than rebuilding the form.
3. Preserve headers, footers, signatures, margins, and section layout.
4. Render every page and inspect for clipping, overflow, wrong fonts, bad page breaks, or missing signatures.
5. Iterate until every page matches the template standard.

---

## 8. Output naming

- Excel: `iCRMS Windows Server Upgrade for <System> (<ENV> YYYYMMDD) v0.1.xlsx`
- Word: `RN-RS-YYYY-TBD <System> <ENV> Server Upgrade v0.1.docx`

Replace `TBD` only when the real request number is supplied.

---

## 9. Copilot execution prompt

> Generate a new Excel release note and Word System Change Request by editing the attached approved templates. Treat the templates as exact formatting masters. Preserve every box, table cell, font, font size, border, fill, merged cell, row height, column width, alignment, wrapping, hidden row or column, frozen pane, filter, date/time format, page setup, header, footer, signature block, and approval block. Replace content only and do not redesign the files. Use the latest amended files as authoritative. Keep Excel and Word consistent for environment, dates, server names, OS versions, actions, backup, fallback, responsible parties, and impact. Keep the Excel engineering timeline detailed; Word may use the approved high-level maintenance window. Use formulas for derived Excel times, prevent formula errors, render both files, visually inspect them, and deliver only the final XLSX and DOCX.

Append the case-specific information:

- Environment
- Submission date
- Operation date
- Approved maintenance window
- Change purpose
- Target servers and roles
- Physical or virtual
- Source and target OS
- Responsible parties
- Backup requirements
- Fallback requirements
- Patch list
- Impact statement
- Request number

---

## 10. Final checklist

- [ ] Latest amended templates used.
- [ ] Exact formatting preserved.
- [ ] Request number supplied or marked `TBD`.
- [ ] No obsolete server names or dates copied.
- [ ] Excel and Word reconciled.
- [ ] Physical-server image backup included if required.
- [ ] Network drive or staging-server copy step included if required.
- [ ] Fallback plan is executable.
- [ ] Patch list is current or `NIL`.
- [ ] Excel formulas contain no errors.
- [ ] Excel and Word visually inspected.
- [ ] Filenames follow the standard.
- [ ] Only final deliverables returned.
