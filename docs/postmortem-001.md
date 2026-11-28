# Postmortem 001: stalled nginx rollout (bad image tag)

- **Date:** 2026-11-28 (deliberate failure test, local `homelab` cluster, namespace `demo`)
- **Impact:** none. The 3 existing pods kept serving.

## What happened

I pushed a commit setting the nginx image to a tag that does not exist. ArgoCD synced it and Kubernetes started a rolling update. The new pod stayed in `ImagePullBackOff`, so the rollout stalled. The old pods were never removed, because a rolling update only removes an old pod once a new one is `Ready`.

## Detection

The `NginxReplicasUnavailable` alert fired about [x] minutes after the push (sync delay plus a 1-minute `for` period).

## Diagnosis and fix

`kubectl describe pod` showed the image pull failure in Events. I fixed it with `git revert`, and ArgoCD restored the healthy state.

## Root cause

An invalid image tag reached `main` with no check that the image exists.

## Follow-ups

- Check that the image exists in CI before merging.
- Add an alert for `ProgressDeadlineExceeded`.
