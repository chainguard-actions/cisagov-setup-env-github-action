<!-- markdownlint-disable -->

# Hardening Report: cisagov--setup-env-github-action/v1.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cisagov--setup-env-github-action/v1.3.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 3aabe93..eb49952 100644
--- a/action.yml
+++ b/action.yml
@@ -1,4 +1,3 @@
----
 name: Setup Environment
 author: CISA Development Team
 branding:
@@ -32,7 +31,7 @@ outputs:
     description: The version of Terraform to use.
   terraform-docs-version:
     description: The version of terraform-docs to use.
-
 runs:
   main: dist/index.js
   using: node20

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

Re-applied the previous patch to action.yml: removed the leading '---' document marker and the blank line before 'runs:'. Neither change affects security. action.yml is a node20 action that only declares outputs. It has no uses:, run: steps, expressions or credentials, so there was nothing else to fix.

