# CLAUDE.md

## What this is

The **Dynamic Human-to-Human Handover Dataset** released with *Learning-based Dynamic
Robot-to-Human Handover* (Kim, Kim, Pan, Lee, Choi, ICRA 2025, arXiv 2502.12602).
1,000 recorded handovers in which the receiver walks towards a standing giver:
900 in-distribution (`motion_normal_*.pkl`, receiver walks straight to the giver) and
100 out-of-distribution (`motion_variation_*.pkl`, receiver wanders or pauses), 30 Hz.
The repository contains only the data, MuJoCo assets and two visualisation notebooks;
the paper's trajectory-generation model (SPGP motion flows), the CoSpar fine-tuning and
the robot controller are **not** released.

## Layout

- `data/whole_motions/*.pkl` — one dict per motion: `pose_giver`, `pose_receiver`
  (L, 34, 3) ZED body-tracking joints (BODY_34; joint 0 = pelvis), `pose_object` (L, 3)
  and `quat_object` (L, 4) from OptiTrack (used as the giver's wrist pose). Metres,
  frame fixed at the giver side, z up.
- `data/assets/` — MuJoCo XMLs and meshes: `ur5e/handover_scene.xml` (UR5e + RG2, R2H),
  `ur5e/floor_isaac_style.xml` (empty floor, H2H).
- `notebooks/demo_h2h_motion_player.ipynb`, `demo_r2h_motion_player.ipynb` — real-time
  viewers (GLFW window). R2H makes the UR5e tool follow the object with `solve_ik`.
- `package/mujoco_usage/mujoco_parser.py` — `MuJoCoParserClass` (MuJoCo wrapper, viewer,
  plotting) and `solve_ik`; `package/helper/` — transformations, utilities, Tk slider.
  The parser resolves XML paths relative to the current directory (run from `notebooks/`).

## Install / run (host)

`pip install -r requirements.txt` (Python >= 3.11; `appnope` is macOS-only), then open
the notebooks. They need a display.

## Docker (replication)

```bash
docker build --progress=plain -t osrr/hyeonseong-kim98__dynamic_handover_dataset:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/hyeonseong-kim98__dynamic_handover_dataset:demo
```

`docker/run_demo.sh` (default CMD) runs, headless and CPU-only:

1. `docker/dataset_stats.py` — checks 1000 = 900 ID + 100 OOD files, shapes, finiteness,
   unit quaternions; prints length/speed statistics.
2. `docker/r2h_replay.py` — the R2H notebook loop without a viewer: loads both scenes and
   tracks the recorded object with the authors' `solve_ik` for a few motions; reports TCP
   error.
3. `docker/trajgen_eval.py` — re-implementation (from the paper's Eqs. 4-6, not authors'
   code) of the nonparametric trajectory generation with FITC sparse GP flows (inducing
   ratio 0.4) and a full-GP (IAAL-like) variant, evaluated with stratified 10-fold CV as in
   Table I; compares with the paper's RMS errors and a uniform-weight baseline.

Ends with `[demo] RESULT: PASS|FAIL`. Outputs (JSON) go to `$DEMO_OUT` or a temp dir.
Hyper-parameters the paper does not state (GP length scale, kappa, K, evaluation frames)
are constants at the top of `trajgen_eval.py`.
