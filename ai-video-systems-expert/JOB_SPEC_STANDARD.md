# Job Spec Standard for AI Video Systems

This document defines the standard job payload format for AI video generation systems.

Its purpose is to create one shared language for:
- local execution
- ComfyUI-based execution
- headless inference workers
- remote workers
- cloud VM workers
- Kaggle burst workers
- future queue systems
- future API services

A job spec should be:
- explicit
- portable
- machine-readable
- resilient to environment changes
- easy to validate
- easy to route
- easy to retry

## Core principle

Every job should be representable as a single structured payload.

That payload should describe:
- what to do
- with what assets
- using what model
- using what settings
- where outputs go
- how to track status
- how to recover if it fails

## Design goals

The standard must:
1. support both ComfyUI and headless workflows
2. support both local and remote execution
3. support both persistent and ephemeral workers
4. separate execution instructions from implementation details
5. make retry, logging, and routing straightforward
6. preserve reproducibility as much as possible

---

## Canonical job spec structure

Use this as the default structure:

```json
{
  "job_id": "job-0001",
  "job_type": "image_to_video",
  "priority": "normal",
  "created_at": "2026-03-30T12:00:00Z",
  "requested_by": "user-or-system",
  "workflow": {
    "workflow_id": "cinematic-i2v-v1",
    "workflow_mode": "headless",
    "workflow_version": "1.0.0"
  },
  "model": {
    "model_id": "example/model-name",
    "model_version": "main",
    "model_source": "huggingface",
    "local_path_hint": "models/video/example-model"
  },
  "inputs": {
    "prompt": "A moody cinematic shot of a businessman stepping out into a gray Manhattan morning.",
    "negative_prompt": "warped face, flicker, unstable motion, extra limbs, distorted hands",
    "image_uri": "s3://bucket/input/frame001.png",
    "mask_uri": null,
    "control_inputs": []
  },
  "settings": {
    "resolution": {
      "width": 704,
      "height": 416
    },
    "fps": 24,
    "num_frames": 81,
    "guidance": 7.5,
    "seed": 123456,
    "sampler": "default",
    "scheduler": "default"
  },
  "execution": {
    "target_worker_type": "persistent_remote",
    "gpu_class_hint": "24GB+",
    "max_runtime_minutes": 45,
    "requires_comfyui": false,
    "supports_retry": true,
    "retry_count": 0
  },
  "artifacts": {
    "input_cache_policy": "ephemeral",
    "output_uri": "s3://bucket/output/job-0001/",
    "intermediate_uri": null,
    "log_uri": "s3://bucket/logs/job-0001.log"
  },
  "metadata": {
    "project": "mother-video-lab",
    "shot_id": "shot-014",
    "tags": ["cinematic", "manhattan", "i2v"],
    "notes": "Preview pass for shot timing and mood only."
  }
}
```

---

## Top-level fields

### `job_id`
A unique identifier for the job.

### `job_type`
Defines the kind of job.

Common values:
- `text_to_video`
- `image_to_video`
- `video_to_video`
- `frame_interpolation`
- `upscale_video`
- `restore_video`
- `style_transfer_video`
- `consistency_pass`
- `preview_render`

### `priority`
Defines scheduling importance.
Suggested values:
- `low`
- `normal`
- `high`
- `urgent`

### `created_at`
ISO 8601 timestamp.

### `requested_by`
Who or what created the job.

---

## `workflow` object

This describes the logical workflow, not the full execution environment.

```json
"workflow": {
  "workflow_id": "cinematic-i2v-v1",
  "workflow_mode": "headless",
  "workflow_version": "1.0.0"
}
```

### `workflow_id`
The named workflow template to use.

### `workflow_mode`
How the workflow is expected to run.
Suggested values:
- `comfyui`
- `headless`
- `hybrid`

### `workflow_version`
The version of the workflow template.

---

## `model` object

This identifies the primary model or model package.

```json
"model": {
  "model_id": "example/model-name",
  "model_version": "main",
  "model_source": "huggingface",
  "local_path_hint": "models/video/example-model"
}
```

### `model_id`
The canonical model identifier.

### `model_version`
Branch, commit, tag, release, or internal version.

### `model_source`
Suggested values:
- `huggingface`
- `local`
- `cloud_registry`
- `internal_registry`

### `local_path_hint`
Optional hint for workers that maintain mirrored model directories.

---

## `inputs` object

This contains logical inputs.

```json
"inputs": {
  "prompt": "A moody cinematic shot...",
  "negative_prompt": "warped face, flicker...",
  "image_uri": "s3://bucket/input/frame001.png",
  "mask_uri": null,
  "control_inputs": []
}
```

### Supported common input fields
- `prompt`
- `negative_prompt`
- `image_uri`
- `video_uri`
- `mask_uri`
- `control_inputs`
- `reference_images`

Example control inputs:

```json
"control_inputs": [
  {
    "type": "depth",
    "uri": "s3://bucket/controls/depth001.png"
  },
  {
    "type": "pose",
    "uri": "s3://bucket/controls/pose001.json"
  }
]
```

---

## `settings` object

This contains workflow parameters that may vary by run.

```json
"settings": {
  "resolution": {
    "width": 704,
    "height": 416
  },
  "fps": 24,
  "num_frames": 81,
  "guidance": 7.5,
  "seed": 123456,
  "sampler": "default",
  "scheduler": "default"
}
```

Common fields include:
- `resolution.width`
- `resolution.height`
- `fps`
- `num_frames`
- `guidance`
- `seed`
- `sampler`
- `scheduler`
- `steps`
- `motion_strength`
- `stabilization_strength`
- `upscale_factor`
- `denoise_strength`

---

## `execution` object

This describes execution constraints and routing hints.

```json
"execution": {
  "target_worker_type": "persistent_remote",
  "gpu_class_hint": "24GB+",
  "max_runtime_minutes": 45,
  "requires_comfyui": false,
  "supports_retry": true,
  "retry_count": 0
}
```

Suggested fields:
- `target_worker_type`
- `gpu_class_hint`
- `max_runtime_minutes`
- `requires_comfyui`
- `supports_retry`
- `retry_count`
- `affinity`

---

## `artifacts` object

Describes where outputs and logs should go.

```json
"artifacts": {
  "input_cache_policy": "ephemeral",
  "output_uri": "s3://bucket/output/job-0001/",
  "intermediate_uri": null,
  "log_uri": "s3://bucket/logs/job-0001.log"
}
```

Suggested fields:
- `input_cache_policy`
- `output_uri`
- `intermediate_uri`
- `log_uri`
- `report_uri`

---

## `metadata` object

Non-execution business context.

```json
"metadata": {
  "project": "mother-video-lab",
  "shot_id": "shot-014",
  "tags": ["cinematic", "manhattan", "i2v"],
  "notes": "Preview pass for shot timing and mood only."
}
```

Rule:
This field is for organization and traceability, not routing logic.

---

## Optional advanced sections

### `comfyui` object
Use only when the workflow depends on ComfyUI-specific execution.

```json
"comfyui": {
  "workflow_json_uri": "s3://bucket/workflows/cinematic-i2v-v1.json",
  "node_overrides": {
    "seed_node": 123456,
    "prompt_node": "A moody cinematic shot..."
  },
  "custom_nodes_profile": "baseline-video-pack-v3"
}
```

### `headless` object
Use only for scripted inference pipelines.

```json
"headless": {
  "runner_id": "wan-i2v-runner-v2",
  "runner_version": "2.1.0",
  "script_entrypoint": "run_i2v.py"
}
```

### `notifications` object
For future orchestration or productization.

### `lineage` object
Tracks derivation from previous jobs.

---

## Worker-specific guidance

### Local workers
Typically ignore many routing hints.
Can use direct local paths where appropriate.

### Persistent remote workers
Should respect workflow version, model version, output URI, and retry semantics.

### Cloud VM workers
Should prefer pre-baked models when possible, startup validation, and explicit artifact export.

### Kaggle workers
Must be treated specially.
Rules:
- prefer stateless jobs
- prefer URI-based inputs and outputs
- avoid local path assumptions
- respect max runtime
- do not assume persistent storage
- do not assume inbound connectivity
- export outputs immediately

---

## Validation rules

A job spec should be considered valid only if:
1. `job_id` exists
2. `job_type` exists
3. `workflow.workflow_id` exists
4. either `model.model_id` or a workflow-defined default model exists
5. required inputs for the job type exist
6. `artifacts.output_uri` exists
7. execution constraints are sensible for the target worker

---

## Recommended job type requirements

### `text_to_video`
Required:
- `inputs.prompt`

### `image_to_video`
Required:
- `inputs.image_uri`

Optional:
- `inputs.prompt`

### `video_to_video`
Required:
- `inputs.video_uri`

### `frame_interpolation`
Required:
- `inputs.video_uri` or frame sequence input

### `upscale_video`
Required:
- `inputs.video_uri`

### `consistency_pass`
Required:
- source frames or source video
- consistency-related settings

---

## Retry and failure philosophy

A retryable job must:
- have stable identifiers
- have stable input references
- write to predictable output locations
- not depend on undocumented local state

Do not blindly retry jobs that failed because of:
- invalid input
- missing model
- broken workflow definition
- version incompatibility

Retries are most appropriate for:
- transient worker failure
- export failure
- network timeout
- ephemeral environment reset

---

## Reproducibility guidance

For stronger reproducibility, include:
- explicit model version
- workflow version
- seed
- sampler
- scheduler
- steps
- output settings
- custom node profile where applicable

Perfect reproducibility may still be impossible across different GPUs, drivers, low-level libraries, and worker types.

---

## Minimal job spec examples

### Minimal image-to-video job

```json
{
  "job_id": "job-1001",
  "job_type": "image_to_video",
  "workflow": {
    "workflow_id": "fast-preview-v1",
    "workflow_mode": "headless",
    "workflow_version": "1.0.0"
  },
  "model": {
    "model_id": "example/image-to-video-model",
    "model_version": "main",
    "model_source": "huggingface"
  },
  "inputs": {
    "image_uri": "s3://bucket/input/start.png",
    "prompt": "Wind moves through the subject's hair as she looks up."
  },
  "settings": {
    "resolution": {
      "width": 640,
      "height": 384
    },
    "fps": 16,
    "num_frames": 49,
    "seed": 42
  },
  "execution": {
    "target_worker_type": "local",
    "requires_comfyui": false,
    "supports_retry": true,
    "retry_count": 0
  },
  "artifacts": {
    "output_uri": "s3://bucket/output/job-1001/"
  }
}
```

### ComfyUI-driven job

```json
{
  "job_id": "job-2001",
  "job_type": "image_to_video",
  "workflow": {
    "workflow_id": "cinematic-i2v-v2",
    "workflow_mode": "comfyui",
    "workflow_version": "2.0.0"
  },
  "model": {
    "model_id": "example/comfy-compatible-model",
    "model_version": "v2",
    "model_source": "local",
    "local_path_hint": "models/checkpoints/example-v2.safetensors"
  },
  "inputs": {
    "image_uri": "s3://bucket/input/keyframe.png",
    "prompt": "A cinematic gray morning in Manhattan, subtle wind, grounded realism."
  },
  "settings": {
    "resolution": {
      "width": 704,
      "height": 416
    },
    "fps": 24,
    "num_frames": 81,
    "seed": 12345
  },
  "execution": {
    "target_worker_type": "persistent_remote",
    "requires_comfyui": true,
    "supports_retry": true,
    "retry_count": 0
  },
  "comfyui": {
    "workflow_json_uri": "s3://bucket/workflows/cinematic-i2v-v2.json",
    "custom_nodes_profile": "video-pack-v4"
  },
  "artifacts": {
    "output_uri": "s3://bucket/output/job-2001/",
    "log_uri": "s3://bucket/logs/job-2001.log"
  }
}
```

### Kaggle-friendly job

```json
{
  "job_id": "job-3001",
  "job_type": "image_to_video",
  "workflow": {
    "workflow_id": "kaggle-burst-i2v-v1",
    "workflow_mode": "headless",
    "workflow_version": "1.0.0"
  },
  "model": {
    "model_id": "example/lightweight-i2v-model",
    "model_version": "main",
    "model_source": "huggingface"
  },
  "inputs": {
    "image_uri": "s3://bucket/input/start-frame.png",
    "prompt": "A quiet beach morning, child pauses and looks up as the wind shifts."
  },
  "settings": {
    "resolution": {
      "width": 576,
      "height": 320
    },
    "fps": 16,
    "num_frames": 49,
    "seed": 9876
  },
  "execution": {
    "target_worker_type": "kaggle_ephemeral",
    "gpu_class_hint": "12GB+",
    "max_runtime_minutes": 30,
    "requires_comfyui": false,
    "supports_retry": true,
    "retry_count": 0
  },
  "artifacts": {
    "input_cache_policy": "ephemeral",
    "output_uri": "s3://bucket/output/job-3001/",
    "log_uri": "s3://bucket/logs/job-3001.log"
  },
  "metadata": {
    "project": "burst-tests",
    "tags": ["kaggle", "i2v", "overflow"]
  }
}
```

---

## Recommended file naming conventions

Job spec files should use predictable names.
Examples:
- `job-0001.json`
- `shot-014-preview-pass-01.json`
- `render-2026-03-30-001.json`

---

## Relationship to the rest of the system

This standard should connect directly to:
- `WORKFLOW_LIBRARY.md`
- `AUTO_ARCHITECTURE_GENERATOR.md`
- `KAGGLE_BOOTSTRAP_TEMPLATE.md`
- `INSTALLATION_PLAYBOOKS.md`
- `PROMPT_TEMPLATES.md`

### How they relate
- workflow library chooses the right workflow family
- architecture generator decides where jobs should run
- installation playbooks define how workers are brought up
- Kaggle bootstrap template defines ephemeral execution
- job spec standard defines the payload everyone consumes

---

## Final principle

A serious system does not pass around vague intentions.
A serious system passes around explicit jobs.
