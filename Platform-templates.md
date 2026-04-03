# Platform templates

When you pass `--platform` at scaffold time, scaffy generates issue and PR/MR templates in the appropriate platform-specific directories. These are pre-filled with a structured format that matches the scaffy workflow — linked work items, validation evidence, risk assessment, and a reviewer checklist.

---

## GitHub

**Flag:** `--platform github`

**Files generated:**

| File | Purpose |
|---|---|
| `.github/ISSUE_TEMPLATE/issue-template.md` | Structured issue template |
| `.github/pull_request_template.md` | PR template shown when opening a pull request |

**Issue template fields:**
- Problem / opportunity
- Proposed solution
- Acceptance criteria
- Type (feature / bug / refactor / docs / chore)
- Priority
- Risk level
- Notes

**PR template fields:**
- Summary (what changed)
- Why (motivation)
- Linked issue(s)
- Validation (test types + evidence block)
- Risk assessment (regression / security / deployment)
- Reviewer checklist

**How GitHub uses these:**  
The issue template appears automatically when a user opens a new issue from the GitHub UI. The PR template is pre-filled in the description box when opening a new pull request. Both can be edited before submitting.

---

## GitLab

**Flag:** `--platform gitlab`

**Files generated:**

| File | Purpose |
|---|---|
| `.gitlab/issue_templates/issue-template.md` | Issue template (selectable in GitLab UI) |
| `.gitlab/merge_request_templates/merge-request-template.md` | MR template |

**Template fields** match the GitHub templates in structure and intent, adapted for GitLab conventions (MR instead of PR, GitLab-specific syntax for closing issues).

**How GitLab uses these:**  
In the GitLab new issue form, there's a "Choose a template" dropdown — your issue template appears there. For merge requests, the template is selectable from the MR description dropdown. Multiple templates per type are supported; scaffy creates one for each as a baseline.

---

## Azure DevOps

**Flag:** `--platform azure-devops`

**Files generated:**

| File | Purpose |
|---|---|
| `.azuredevops/pull_request_template.md` | PR template shown when creating a pull request in ADO |

> **Note:** Azure DevOps does not have a native file convention for issue/work item templates the way GitHub and GitLab do. Work item templates in ADO are configured through the process customization UI, not through repository files. Scaffy generates the PR template — the one piece that is file-driven — and leaves work item configuration to the ADO admin.

**PR template fields:**
- Summary (what changed)
- Why (motivation)
- Linked work item(s) — uses `AB#` syntax for ADO work item linking
- Validation (test types + evidence block)
- Risk assessment
- Reviewer checklist

**How ADO uses this:**  
Azure DevOps automatically picks up `.azuredevops/pull_request_template.md` and pre-fills it in the PR description when creating a new pull request. No additional configuration required in ADO — the file presence is enough.

**Multiple PR templates in ADO:**  
ADO supports multiple PR templates via the `.azuredevops/pull_request_template/` subdirectory (note: this is a directory, not a file). Scaffy generates a single default template. If you need multiple templates, you can create the subdirectory and move the file in.

---

## No platform (default)

**Flag:** `--platform none` (or omit `--platform`)

No platform-specific files are generated. You get the full `.collab/` workspace without any `.github/`, `.gitlab/`, or `.azuredevops/` directories.

Use this when:
- You're using a different hosting platform
- You prefer to manage issue/PR templates separately
- You're scaffolding a local-only project

---

## Using these templates with `--upgrade`

Platform selection is stored in `project.yaml`. When you run `scaffy --upgrade`, it reads the stored platform and checks whether the platform template files exist. If they're missing (e.g., you added a new team member who deleted them, or you added platform support after initial scaffold), `--upgrade` will add them.

`--upgrade` never overwrites existing platform files unless you pass `--force`.

---

## Customizing the templates

The generated templates are starting points, not contracts. Edit them to fit your team's workflow:

- Add or remove checklist items
- Change the risk labels to match your severity scale
- Add required fields specific to your project (ticket system links, deployment notes, etc.)
- Replace the scaffy-generated issue template with your own without breaking anything

Since `.collab/` is gitignored, the platform templates in `.github/`, `.gitlab/`, or `.azuredevops/` are the ones tracked in your repo — those are yours to own once generated.
