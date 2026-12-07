<!-- markdownlint-disable -->

# Hardening Report: IEvangelist--profanity-filter/13.4.6.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **IEvangelist--profanity-filter/13.4.6.2** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/ievangelist/profanity-filter:latest'`. Whoever controls that tag can change the image this action runs. Pin it to a digest, e.g. `docker://ghcr.io/ievangelist/profanity-filter@sha256:<digest>`.

Locations:

- `action.yml:48`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index e4885f1..f1d8495 100644
--- a/action.yml
+++ b/action.yml
@@ -44,4 +44,4 @@ inputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/ievangelist/profanity-filter:latest'
+  image: 'docker://ghcr.io/ievangelist/profanity-filter:latest@sha256:5332996cd87f08743de59b8d2dc28a9ab18d0a420cfbc9ddcda49c832295d9fc'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/ievangelist/profanity-filter:latest@sha256:5332996cd87f08743de59b8d2dc28a9ab18d0a420cfbc9ddcda49c832295d9fc (digest resolved via registry lookup; matches the prior harden). The docker:// scheme and tag are kept.

