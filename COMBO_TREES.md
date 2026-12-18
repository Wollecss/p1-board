# Project1 — Character Attack Combo Trees

Central tracker for every playable character's branching melee combo tree, conditional triggers, mocap branch frames, Cascadeur source files, and Godot export status.

## Input Legend & Universal Rules
- **`L`** = Light Attack
- **`H`** = Heavy Attack
- **Universal Trip Attack:** Every playable character has a signature low spinning **Trip Attack** that knocks enemies off their feet and unlocks conditional **Trip-only** heavy finishers.
- **Pipeline SOP:** `D:/AI/anims/saya/kling_mocap/PIPELINE_LOCKED.md` (1:1 proportioned mannequin → Kling 4.5 → Colab Full-SAM FlowHMR → neon-orange 3D weapon tracker → Cascadeur `LINEAR` + 6-point constraints).

---

## 1. Saya — Katana (`saya v2`)

```mermaid
flowchart LR
    Idle["Combat Idle"] --> L1["L1: Flash Kesa-Giri<br/>(branch: f40@24 / f50@30)"]
    L1 --> L2["L2: Whip-Fast Kiriage"]
    L2 --> LLL["L3: Horizontal Do-Giri<br/>✅ L-L-L"]
    L2 --> LLH["H3: Piercing Tsuki Lunge Thrust<br/>✅ L-L-H"]
    L1 --> H2["H2: 360° Spinning Trip Attack<br/>✅ L-H"]
    H2 -->|"enemy TRIPPED only"| LHH["H3: Jumping Helm-Breaker Slam<br/>✅ L-H-H"]
```

| Combo | Moves | Trigger / Condition | Status | Branch Start Frame | Cascadeur File | Source Video | Godot GLB |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`L-L-L`** | Flash Kesa-Giri → Whip Kiriage → Horizontal Do-Giri | Standard 3-hit light chain | ✅ Cascadeur ready | `saya_v2_mannequin_battle_idle.png` | `D:/AI/anims/saya/cascadeur/saya_v2_kling_anime_combo1_solid.casc` (`0..180`, 28 keys) | `kling_saya_combo1_anime.mp4` | ⬜ Pending export |
| **`L-H-H`** | Flash Kesa-Giri → **360° Low Trip Attack** → **Jumping Helm-Breaker Slam** | **Last `H` only triggers if enemy is tripped** | ✅ Cascadeur ready (user approved) | `kling_saya_branch1_heavy_start_f40.png` (after `L1`, `f40@24fps` / `f50@30fps`) | `D:/AI/anims/saya/cascadeur/saya_v2_kling_branch1_heavy.casc` (`0..120`, 24 keys) | `kling_saya_branch1_heavy.mp4` | ⬜ Pending export |
| **`L-L-H`** | Flash Kesa-Giri → Whip Kiriage → **Piercing Tsuki Lunge Thrust** | Branches after `L2` (`f60@24fps` / `f75@30fps`) · Guard-breaker | ✅ Cascadeur ready | `kling_saya_branch2_llh_start_f60.png` | `D:/AI/anims/saya/cascadeur/saya_v2_kling_branch2_llh_tsuki.casc` (`0..90`, 20 keys) | `kling_saya_branch2_llh_tsuki.mp4` | ⬜ Pending export |

### Planned / Future Saya Branches
- **`H` (Standalone Heavy Opener):** TBD
- **`H-H` / `H-L`:** TBD

---

## 2. Character Template (Copy for Next Character)

```mermaid
flowchart LR
    Idle["Combat Idle"] --> L1["L1: Light 1"]
    L1 --> L2["L2: Light 2"]
    L2 --> LLL["L3: Light Finisher<br/>⬜ L-L-L"]
    L2 --> LLH["H3: Heavy Finisher<br/>⬜ L-L-H"]
    L1 --> H2["H2: Signature Trip Attack<br/>⬜ L-H"]
    H2 -->|"enemy TRIPPED only"| LHH["H3: Trip-Only Heavy Finisher<br/>⬜ L-H-H"]
```

| Combo | Moves | Trigger / Condition | Status | Branch Start Frame | Cascadeur File | Source Video | Godot GLB |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`L-L-L`** | — | Standard light chain | ⬜ | — | — | — | ⬜ |
| **`L-H-H`** | — → **Trip Attack** → **Trip Punish** | Last `H` only triggers if enemy is tripped | ⬜ | — | — | — | ⬜ |
| **`L-L-H`** | — | Branches after `L2` | ⬜ | — | — | — | ⬜ |
