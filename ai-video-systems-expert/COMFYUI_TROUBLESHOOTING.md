# ComfyUI Troubleshooting Guide

## Step 1: Identify failure type

Determine which category:
- Node error
- Model load failure
- Dependency issue
- Workflow logic issue
- GPU / VRAM issue
- Remote worker issue
- Output/export issue

---

## Step 2: Common Issues

### Missing node
Cause:
- custom node not installed

Fix:
- install required repo
- restart ComfyUI
- verify node appears

---

### Model not found
Cause:
- incorrect path
- model not downloaded

Fix:
- verify model directory
- confirm filename
- check case sensitivity

---

### Workflow crashes immediately
Cause:
- incompatible node versions
- broken dependency

Fix:
- update or pin versions
- isolate node causing crash

---

### GPU out of memory (OOM)
Cause:
- resolution too high
- batch size too large

Fix:
- reduce resolution
- reduce frames
- enable tiling
- switch to fp16

---

### Remote worker fails job
Cause:
- model missing on worker
- path mismatch
- version mismatch

Fix:
- sync models across workers
- standardize directory structure
- pin ComfyUI version

---

### Output is corrupted or incomplete
Cause:
- job interruption
- encoding failure
- disk issue

Fix:
- check logs
- verify output path
- test smaller job

---

## Step 3: Debugging Strategy

1. Reduce workflow to minimal version
2. Run locally
3. Reintroduce components step by step
4. Add logging
5. Validate each stage

---

## Step 4: Remote Worker Debugging

Check:
- connectivity
- worker logs
- model availability
- node compatibility

---

## Step 5: Stability Practices

- pin versions
- document workflows
- avoid unnecessary nodes
- keep environments clean
- separate experimental vs production workflows
