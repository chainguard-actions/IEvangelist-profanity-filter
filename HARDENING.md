<!-- markdownlint-disable -->

# Hardening Report: IEvangelist--profanity-filter/13.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **IEvangelist--profanity-filter/13.3.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/ievangelist/profanity-filter:latest'`. Pin to `ghcr.io/ievangelist/profanity-filter@sha256:<digest>`.

Locations:

- `action.yml:39`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 01cce0a..91d5913 100644
--- a/action.yml
+++ b/action.yml
@@ -36,4 +36,4 @@ inputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/ievangelist/profanity-filter:latest'
+  image: 'docker://ghcr.io/ievangelist/profanity-filter:latest@sha256:c472f7403a207cdc724fad5fb0d283c288c28a9ad412a0060eb4a1b86b7be436'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to a digest. The docker:// scheme and the :latest tag are kept inline: 'docker://ghcr.io/ievangelist/profanity-filter:latest@sha256:c472f740…'. This re-applies the previous harden's patch exactly, so the image stays the same one this version was already published with. Two things to check: (1) :latest now resolves to a different digest, sha256:5332996c…, so the image has been updated since the last harden. (2) A 13.3.0 tag also exists, at sha256:23ffe1e4…. I didn't confirm whether the pinned digest c472f740… is still in the registry. If it has been removed, change the pin to one of those two current digests.

