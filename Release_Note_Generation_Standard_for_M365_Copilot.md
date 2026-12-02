# Release Note Generation Standard for Microsoft 365 Copilot

**Version:** 1.1  
**Effective date:** 2026-12-01  
**Purpose:** Enable another Microsoft 365 Copilot account to generate Excel release notes and Word System Change Request documents that follow the same approved structure, formatting, wording, and quality standard.

---

## 1. Core rule

Use the latest user-amended Excel, Word, and review email as the authoritative references. Treat the Excel and Word files as exact formatting masters. Preserve every box, table cell, font, font size, border, fill, merged cell, row height, column width, alignment, wrapping, hidden row or column, frozen pane, filter, number format, print setting, header, footer, signature block, and approval block. Replace content only.

Never copy obsolete request numbers, dates, environments, server names, patch lists, or impact statements from an older sample.

---

## 2. Required inputs

Obtain the latest approved Excel and Word templates, environment, change scope, target servers and roles, physical/virtual status, source and target OS, request and operation dates, approved maintenance window, responsible parties, backup and fallback requirements, verification steps, impact statement, patch list, request number, and review-email recipients.

If a request number is unknown, use `TBD` everywhere. Do not reuse the number from a sample.

---

## 3. Excel standard

Preserve worksheet order:

1. `Action Plan`
2. `Fallback`
3. `Patch List`
4. `Server List (PRD)` or `Server List (DR)`

Use the Action Plan columns in this exact order: Item No., Tasks, Duration (in mins), From Date, From Time, To Date, To Time, Responsible Parties, Corresponding Server, Impact Assessment.

Preserve Arial 12 pt in Action Plan and Fallback, Arial 10 pt in Patch List and Server List, cyan headers, yellow section rows, borders, wrapping, merged From/To headings, frozen rows 1 to 3, filters, and existing number formats.

Preferred sequence:

1. Backup Check and Environment Preparation
2. Main implementation or upgrade
3. Service Verification
4. Health Check and Completion

Include separate tasks for infrastructure health check, SolarWinds report, and completion notification.

Approved wording includes:

- `Ensure successful regular backup`
- `Snapshot the VM as a short rollback window`
- `Cloned the VM as a mid term rollback window`
- `Health check CHI and iCRMS infra (e.g. delete snapshots after upgrade successfully)`
- `Generate SolarWinds health check report`
- `Notify CSD and related parties on task completion`

Windows Server upgrade wording:

1. Mount the Windows Server 2022 ISO.
2. Run setup and choose keep files, settings, and apps.
3. Let the server reboot until setup completes.
4. Health check on OS version, Application Service, Domain.
5. Apply the license key.

For the amended NetBackup example, the responsible-party string is `LPS - Kabo Ip/Kelvin Tsui / Steven Chow/Eric Chan`.

Use formulas for end times where practical. Parallel tasks count once toward elapsed time. Do not deliver formula errors.

---

## 4. Word standard

Preserve the original Request metadata, Request Detail, Impact Assessment, Comment, Technical Advisor, Authorization, Implementation, and Verification boxes.

Request Detail order:

1. Background
2. Action Plan
3. Backup Plan
4. Fallback Plan
5. Upgrade Hostname List
6. Deployment Schedule
7. Detail Release Notes

Preserve the four-column Deployment Schedule table: Environment, Date, Timeslot, Remark.

Use `Production` in the deployment table for PRD when following the amended example. Word may show the approved high-level maintenance window while Excel contains detailed preparation tasks, but the two files must not contradict each other.

---

## 5. Physical NetBackup Media Server procedure

For a single physical Media Server, remove VM snapshot and clone tasks. Use this sequence when Acronis USB boot media is required:

1. Ensure successful regular backup.
2. Plug the Acronis Backup USB into the physical NetBackup Media Server.
3. Reboot the server and boot from the Acronis Backup USB.
4. Create a full disk-level backup image.
5. Reboot the server again.
6. Copy the Acronis image to the staging server.
7. Ensure the current OS is fully patched before upgrade.
8. Perform the Windows Server upgrade.
9. Verify NetBackup services, Master/Media communication, storage units, devices, policies, and catalog access.
10. Run a controlled test backup and restore.

Use explicit task rows and durations rather than combining the USB, reboot, image, copy, and OS-readiness activities into one vague task.

For one server, use singular wording:

- `Use Acronis Backup to create a full disk-level backup image of physical server <hostname>.`
- `Copy the Acronis image to staging server.`
- `NetBackup Media Server: full disk-level Acronis image for the physical server.`
- `NetBackup Media Server: Restore from Acronis recovery media and restore the validated full disk image.`

Do not say `both Media Servers`, `each media server`, or `Master and both Media Servers` unless they are actually in scope.

The Fallback worksheet for a single physical server should contain only Acronis recovery, health check, and completion notification. It should not retain snapshot or cloned-VM sections.

---

## 6. Review email standard

Use a short operational email:

1. Greet the named reviewers.
2. Ask them to review the updated release note.
3. Identify the environment, server role, and hostname.
4. When required, ask to borrow the Acronis Backup USB to create a full backup image before upgrade.
5. Close with the approved sender signature.

Example:

`Dear <reviewers>,`

`Could you please review the updated release note, which covers the OS update for the <environment> NetBackup Media Server <number> (<hostname>)?`

`In addition, may I borrow the Acronis Backup USB to create a full backup image of <hostname> before proceeding with the upgrade?`

`Best regards,`

`<sender>`

Do not claim approval has been granted.

Reviewer comments in the email thread are authoritative amendments when clear. Examples include removing physical Media Servers from snapshot or clone tasks, enforcing a node-upgrade order, and seeking named approval after corrections. Map each comment to the affected document rows or sections and verify implementation before sending the revised email.

---

## 7. Mandatory consistency gate

Run a literal consistency scan across Excel, Word, filenames, and email for:

- `CS1` versus `CS2` site prefixes.
- `PRD`, `Production`, and `DR` environment wording.
- Target hostname in every worksheet and Word section.
- Server List worksheet title.
- Release-note filename.
- Detail Release Notes reference.
- Request number in filename, Word header, attachment name, and email.
- Singular versus plural server wording.

Block delivery if sources contain mixed environments or unrelated hostnames. Never allow a DR filename with PRD content, `Server List (PRD)` for a DR change, or a DR impact statement when the Purpose says PRD.

The request number must match the Word filename, Word header, email attachment name, and email body. If unconfirmed, use `TBD` everywhere.

Item numbers must be sequential and unique. Do not repeat an item number such as `0.4` for different tasks.

Verify date formulas carefully. A short same-day task must not accidentally show an end date one day later. The AutoFilter must include every activity row.

---

## 8. Patch and Server Lists

Keep patch entries as `NIL` unless actual patch information is supplied. Do not copy an old patch list into a new release. Update `Patch List as of:` appropriately.

The Server List sheet name must match the environment, include the correct hostname, and preserve owner, OS, Apply flag, formulas, filters, and hidden summary rows.

---

## 9. Quality assurance

For Excel, preserve styles, formulas, panes, filters, hidden rows, print area, widths, and heights; recalculate; check for formula errors; render and visually inspect every relevant worksheet; and confirm Excel compatibility.

For Word, edit existing cells rather than rebuilding the form; preserve headers, footers, signatures, margins, and layout; render every page; and inspect clipping, overflow, wrong fonts, bad page breaks, and missing signatures.

Do not deliver until Excel, Word, and email pass the consistency gate.

---

## 10. Copilot execution prompt

> Generate a new Excel release note, Word System Change Request, and review email by editing the attached approved references. Treat the templates as exact formatting masters. Preserve every box, cell, font, size, border, fill, merge, dimension, alignment, wrap setting, hidden item, pane, filter, number format, page setting, header, footer, signature, and approval block. Replace content only. Use the latest amended files and reviewer comments as authoritative. Keep Excel, Word, filenames, request number, environment, hostnames, server roles, actions, backup, fallback, impact, and email completely consistent. For physical Media Servers, remove VM snapshot and clone tasks and use the explicit Acronis USB boot, image creation, reboot, staging-server copy, and recovery procedure. Use singular wording for one server. Recalculate Excel times, prevent formula errors, render and inspect both files, and deliver only the final artifacts and review email.

Append the case-specific environment, request number, dates, maintenance window, target servers, physical/virtual status, OS versions, responsible parties, backup, fallback, patch list, impact, reviewer names, and any reviewer comments.

---

## 11. Final checklist

- [ ] Latest amended Excel, Word, and email used.
- [ ] Exact formatting preserved.
- [ ] Scope wording is singular or plural correctly.
- [ ] Physical servers have no VM snapshot or clone tasks.
- [ ] Acronis USB and staging-server steps included when required.
- [ ] Environment, site prefix, hostname, filenames, and sheet names agree.
- [ ] Request number agrees everywhere or is `TBD` everywhere.
- [ ] Item numbers are unique and sequential.
- [ ] Dates and formulas are correct.
- [ ] Reviewer comments are implemented.
- [ ] Patch list is current or `NIL`.
- [ ] Excel and Word are visually inspected.
- [ ] Review email accurately names the release and requests any required equipment.
