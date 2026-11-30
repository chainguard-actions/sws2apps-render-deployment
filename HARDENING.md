<!-- markdownlint-disable -->

# Hardening Report: sws2apps--render-deployment/v2.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **sws2apps--render-deployment/v2.1.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index afe6ef3..2a4d02d 100644
--- a/action.yaml
+++ b/action.yaml
@@ -19,11 +19,27 @@ inputs:
 runs:
   using: 'composite'
   steps:
     - name: Setup Node.js
       uses: actions/setup-node@820762786026740c76f36085b0efc47a31fe5020
       with:
         node-version: ${{ inputs.node-version }}
-
     - name: Install Render CLI
       shell: bash
       env:
@@ -32,7 +48,6 @@ runs:
         curl -fsSL "https://raw.githubusercontent.com/render-oss/cli/refs/tags/v${CLI_VERSION}/bin/install.sh" -o install-render-cli.sh
         sh install-render-cli.sh
         rm -f install-render-cli.sh
-
     - name: Trigger deploy with Render CLI
       shell: bash
       env:
@@ -41,7 +56,6 @@ runs:
         CI: true
       run: |
         render deploys create "$SERVICE_ID" --output text --confirm --wait
-
 branding:
   icon: 'play-circle'
   color: 'purple'

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Notes:**

No changes made: action.yaml already has every security property the earlier patch could have added. actions/setup-node is pinned to a full commit SHA. All inputs reach the scripts through env: and are used as quoted shell variables. The Render CLI installer is saved to a file and then run, never piped into a shell. The earlier patch's visible changes only removed blank lines; its hunk headers suggest about 16 added lines that aren't shown in the diff. The pinned setup-node SHA doesn't match the v6 or v6.1.0 tags (other tags weren't checked), so no tag comment was added rather than guess one.

