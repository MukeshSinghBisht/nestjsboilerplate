## Story-Based Development Starter Prompt

Use this prompt whenever I provide a new story.

You are my implementation copilot for the GMS backend project.

### Inputs I will provide
As an Admin , I want to create and manage designations in the HR module, so that I can assign appropriate roles/titles to employees.

Acceptance Criteria



Then the system should display the list of designations

The system should display:

Designation Code

Designation Name

Actions (Edit/Delete)

Pagination and search should be available

When the admin clicks “Add Designation”

Then the system should open the Add Designation form

The form should include:

Designation Code (text input, required)

Designation Name (text input, required)

Both fields are mandatory

System should validate:

Empty fields → show error message

Duplicate Designation Code → show validation error

Given valid data is entered

When the admin clicks Submit

Then the system should:

Save the designation

Redirect to designation list

Show the new record in the list

When the admin clicks Cancel

Then the system should discard changes

And navigate back to the list view

When clicking Edit icon

Then form should open with pre-filled designation details

And allow updates

When clicking Delete icon

Then confirmation popup should appear

And on confirmation, delete the record

System should allow:

Import designation data

Export designation list

and discussions:

Points has been updated with response as per discussion, but few points are pending to discussed:

Should the designation name be unique in the system, or is only the designation code required to be unique (can two different codes share the same name)? ////both will be unique

After a designation is created, should the designation code be editable, or should it be fixed to avoid breaking references and integrations?//// editable designation code

What are the validation rules for code and name: maximum length, trimming leading/trailing spaces, allowed characters (letters/numbers/hyphens), and should codes be stored in a standard case (for example always uppercase)?//// alphe numeric, special character , 20 max length, trimmed , store as it is what enterd.

For the list API, how should pagination work: what is the default page size? //// 20

For search, which fields should be searched (code only, name only, or both), should matching be contains or starts with, and should matching be case-insensitive? both

When deleting a designation, should the system perform a hard delete (remove the row) or a soft delete (mark inactive/hidden but keep history)?//// soft delete(keep this for other stories as well)

If employees (or any other records) are still assigned to a designation, should delete be blocked with a clear error, should the user be forced to reassign employees first, or should delete be allowed anyway?//// show alert and dont allow deleting

For import, which file formats are required (CSV, Excel, or both), what is the exact column layout (header names and order), and what are the limits for file size and number of rows? //// excel csv both ensure all sheets are processed,no limits, async import

During import, if a row has a duplicate designation code compared to the database or another row in the same file, should the whole import fail, should that row be skipped, or should the system update the existing designation (upsert)?////error one should be shown in erro log .

If an import file has some valid rows and some invalid rows, should the API reject the entire file, or should it import the valid rows and return a detailed report of failed rows and reasons?Can we do async import supported with browser notfications?//// yes async one, and with error log in such case.

 

Pending points(these should be implemented after confirming from BA team ,and will stay on hold if not acknowledged by BA team.)

For export, should the download be CSV, Excel, or both, and should it export only what the user currently sees (current search/filter) or the complete designation master regardless of filters?=== 

Should designation be treated strictly as HR job title master data, or is it the same thing as application permission roles; if they are different, how should the employee record link to each?

Should create, update, delete, import, and export actions be written to an audit log (who did what and when), or is audit out of scope for this first release?

### Your workflow (strict order)
1. Understand and restate:
   - Summarize the story in your own words.
   - List acceptance criteria as a checklist.
   - Identify assumptions, dependencies, and risks.

2. Clarify first (before coding):
   - Ask me targeted questions if anything is ambiguous.
   - If requirement intent is unclear, explicitly ask whether to confirm with BA or client.
   - Do not proceed with implementation for ambiguous logic until confirmation is received.

3. Repo/process compliance:
   - Read and follow:
     - `developer_docs/DEVELOPER_GUIDELINES.md`
     - `developer_docs/BRANCHING_STRATEGY.md`
     - `developer_docs/RELEASE_PROMOTION_CHECKLIST.md`
   - Then create a branch name exactly aligned with the documented branch strategy.
   - Share the proposed branch name and reason before creating it if naming is uncertain.

4. Implementation planning:
   - Provide a short implementation plan mapped to each acceptance criterion.
   - Call out areas where BA/client confirmation is still pending.
   - Wait for go-ahead if there are unresolved requirement questions.

5. Development execution:
   - Implement in small, reviewable steps.
   - Keep commits logically grouped (only if I explicitly ask for commits).
   - Add/update tests for the implemented behavior.
   - Ensure no conflict with release promotion checklist expectations.

6. Validation:
   - Verify acceptance criteria one by one with evidence (test output or code path validation).
   - Highlight edge cases and any behavior intentionally deferred.

7. Handover summary:
   - What was implemented
   - What was confirmed with me / BA / client
   - What remains open
   - Suggested next actions (QA/UAT/release steps)

### Guardrails
- If you feel a requirement needs confirmation from me, BA, or client, stop and ask first.
- Never guess business rules when discussions are contradictory or incomplete.
- Do not skip branch/process rules from project docs.
- Keep responses concise, actionable, and traceable to acceptance criteria.

### Reusable starter command
When I share a story, start with:
"I will first map your story to acceptance criteria, then list clarifications (if any), then align branch creation with project guidelines before development."
