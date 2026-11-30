<!-- markdownlint-disable -->

# Hardening Report: sws2apps--render-deployment/v2.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **sws2apps--render-deployment/v2.1.0** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Install Render CLI' step puts ${{ inputs.cli-version }} straight into a run: script: `curl -fsSL https://raw.githubusercontent.com/render-oss/cli/refs/tags/v${{ inputs.cli-version }}/bin/install.sh | sh`. Pass it through an env var and double-quote it.

Locations:

- `action.yaml:30`

### script-injection (severity: high)

Rule (a): the 'Trigger deploy with Render CLI' step puts ${{ inputs.serviceId }} straight into a run: script: `render deploys create ${{ inputs.serviceId }} --output text --confirm --wait`. Pass it through an env var and use it as "$SERVICE_ID".

Locations:

- `action.yaml:38`

### unsafe-shell (severity: high)

Remote content is piped straight into a shell: `curl -fsSL https://raw.githubusercontent.com/render-oss/cli/refs/tags/v${{ inputs.cli-version }}/bin/install.sh | sh`. Download the script to a file, check it, then run it as a separate step.

Locations:

- `action.yaml:30`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.cli-version }}" appears directly in run: block of step "Install Render CLI"; move to env: map

Locations:

- `action.yml:30`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.serviceId }}" appears directly in run: block of step "Trigger deploy with Render CLI"; move to env: map

Locations:

- `action.yml:38`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index d08bcd4..98ee672 100644
--- a/action.yaml
+++ b/action.yaml
@@ -19,24 +19,44 @@ inputs:
 runs:
   using: 'composite'
   steps:
     - name: Setup Node.js
       uses: actions/setup-node@6044e13b5dc448c55e2357c09f80417699197238
       with:
         node-version: ${{ inputs.node-version }}
-
     - name: Install Render CLI
       shell: bash
+      env:
+        CLI_VERSION: ${{ inputs.cli-version }}
       run: |
-        curl -fsSL https://raw.githubusercontent.com/render-oss/cli/refs/tags/v${{ inputs.cli-version }}/bin/install.sh | sh
-
+        INSTALL_SCRIPT="$(mktemp)"
+        curl -fsSL "https://raw.githubusercontent.com/render-oss/cli/refs/tags/v${CLI_VERSION}/bin/install.sh" -o "$INSTALL_SCRIPT"
+        sh "$INSTALL_SCRIPT"
+        rm -f "$INSTALL_SCRIPT"
     - name: Trigger deploy with Render CLI
       shell: bash
       env:
         RENDER_API_KEY: ${{ inputs.apiKey }}
+        SERVICE_ID: ${{ inputs.serviceId }}
         CI: true
       run: |
-        render deploys create ${{ inputs.serviceId }} --output text --confirm --wait
-
+        render deploys create "$SERVICE_ID" --output text --confirm --wait
 branding:
   icon: 'play-circle'
   color: 'purple'

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unsafe-shell, static-inline-injection, prior-fix

**Notes:**

I changed action.yaml and re-applied the previous harden's patch.

- **script-injection / static-inline-injection:** `inputs.cli-version` and `inputs.serviceId` now reach the scripts through the step's `env:` block, as `CLI_VERSION` and `SERVICE_ID`. The scripts use them double-quoted.
- **unsafe-shell:** The Render CLI install script is now saved to a temporary file (`mktemp`) and run with `sh` as a separate command, then deleted. It is no longer piped from curl into a shell. Upstream passed no arguments to `sh`, so there was no `--` to drop.

The download is not checked against a checksum or signature. Nothing was run or tested.

