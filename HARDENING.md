<!-- markdownlint-disable -->

# Hardening Report: IEvangelist--profanity-filter/13.4.6.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **IEvangelist--profanity-filter/13.4.6.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag where it should use a SHA256 digest: `image: 'docker://ghcr.io/ievangelist/profanity-filter:latest'`. Pin it to a digest, for example `docker://ghcr.io/ievangelist/profanity-filter@sha256:<digest> # latest`.

Locations:

- `action.yml:40`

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

Pinned the image digest in runs.image and kept the docker:// scheme and the :latest tag inline. The new reference is docker://ghcr.io/ievangelist/profanity-filter:latest@sha256:c472f740... I used this digest because it is the one the 13.4.6.1 image tag resolves to, and it matches the previous harden. :latest now points to a newer image (sha256:5332996c...), which wasn't built for this version, so I didn't use it. No image is tagged with the upstream commit.

