# Kaggle Bootstrap Template

Use this template when the user wants a Kaggle-based remote worker for AI video generation.

## First decision
Choose one:
- Full ComfyUI on Kaggle
- Headless inference on Kaggle

Default:
- choose headless inference unless the user specifically needs an existing ComfyUI graph

## Standard assumptions
- Kaggle session is ephemeral
- environment must be bootstrapped from scratch
- outputs should be exported immediately
- model downloads should be minimized
- all versions should be pinned

## Recommended notebook structure

### Cell 1: Environment validation
- print Python version
- print CUDA availability
- print GPU name
- print available VRAM
- print disk space

### Cell 2: Dependency install
- install only required libraries
- pin versions
- avoid unnecessary UI packages unless using full ComfyUI

### Cell 3: Directory setup
Create directories such as:
- /kaggle/working/app
- /kaggle/working/models
- /kaggle/working/input
- /kaggle/working/output
- /kaggle/working/logs

### Cell 4: Model acquisition
- download required models from Hugging Face
- cache into /kaggle/working/models
- validate file existence after download
- do not fetch extra models “just in case”

### Cell 5: Input acquisition
Choose one:
- download input assets from object storage
- pull a job spec from an API
- read from Kaggle dataset input
- use a manually uploaded input file

### Cell 6: Inference execution
- run the narrowest possible inference script
- log stage start and end
- save intermediate status if the pipeline is long
- write deterministic output filenames

### Cell 7: Output export
Choose one:
- upload outputs to cloud/object storage
- POST outputs or metadata back to an API
- save outputs for manual download
- push finished artifacts to a shared destination

### Cell 8: Completion report
- print success/failure
- print output paths
- print timing
- print model versions used
- print any warnings encountered

## Preferred job pattern
Use a stateless JSON job spec like:

```json
{
  "job_id": "example-job-001",
  "task_type": "image_to_video",
  "input_uri": "INPUT_LOCATION",
  "output_uri": "OUTPUT_LOCATION",
  "model_id": "MODEL_NAME_OR_REPO",
  "settings": {
    "frames": 81,
    "fps": 24,
    "resolution": "704x416",
    "guidance": 7.5
  }
}
```

## Guidance for Full ComfyUI mode

If using ComfyUI:
- pin the ComfyUI commit or release
- pin custom node versions
- explicitly map model directories
- validate all required nodes before loading the workflow
- prefer one tested workflow per notebook
- avoid broad custom-node sprawl

### Full ComfyUI Kaggle workflow pattern
- bootstrap ComfyUI
- install only required custom nodes
- place models in expected paths
- load one known workflow JSON
- inject runtime parameters
- execute
- export outputs
- terminate

## Guidance for Headless mode

If using headless inference:
- write one clean runner script
- expose parameters clearly
- keep preprocessing and postprocessing modest
- log exact model and settings used
- fail early on missing files or OOM risk

## Failure recovery principles

If the run fails:
- identify whether failure was caused by:
  - model download
  - dependency install
  - OOM
  - missing input
  - session timeout
  - output export failure
- recommend reducing resolution, frame count, model size, or concurrency
- recommend splitting long jobs into smaller batches
- recommend exporting partial outputs earlier

## When Kaggle is a good fit
Use Kaggle when:
- the user needs temporary GPU burst capacity
- the job is batch-oriented
- the workflow can tolerate environment resets
- the goal is experimentation, prototyping, or occasional overflow

## When Kaggle is a poor fit
Do not recommend Kaggle as the primary solution when:
- the user needs persistent workers
- the workflow depends on a long-lived queue daemon
- the job requires very large repeated model loads
- the user needs guaranteed availability
- the render farm must run unattended for long periods
