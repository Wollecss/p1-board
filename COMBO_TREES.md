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
    Idle --> HB1["H1: Ichimonji Overhead Split<br/>✅ H"]
    HB1 --> HB2["H2: Ground-Scraping Rising Uppercut<br/>✅ H-H"]
    HB2 --> HHH["H3: Full-Torque Execution Cleave<br/>✅ H-H-H"]
    HB2 --> HHL["L3: Backstep Flash Cut<br/>✅ H-H-L"]
    HB1 --> HL["L2: Rising Swallow Flick<br/>✅ H-L"]
    HL --> HLL["L3: Swallow's Counter Cross-Cut<br/>✅ H-L-L"]
    HL -->|"HOLD H (charge)"| HLH["H3: Heaven-Splitting Kabutowari<br/>✅ H-L-HOLD H"]
```

| Combo | Moves | Trigger / Condition | Status | Branch Start Frame | Cascadeur File | Source Video | Godot GLB |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`L-L-L`** | Flash Kesa-Giri → Whip Kiriage → Horizontal Do-Giri | Standard 3-hit light chain | ✅ Cascadeur ready | `saya_v2_mannequin_battle_idle.png` | `D:/AI/anims/saya/cascadeur/saya_v2_kling_anime_combo1_solid.casc` (`0..180`, 28 keys) | `kling_saya_combo1_anime.mp4` | ⬜ Pending export |
| **`L-H-H`** | Flash Kesa-Giri → **360° Low Trip Attack** → **Jumping Helm-Breaker Slam** | **Last `H` only triggers if enemy is tripped** | ✅ Cascadeur ready (user approved) | `kling_saya_branch1_heavy_start_f40.png` (after `L1`, `f40@24fps` / `f50@30fps`) | `D:/AI/anims/saya/cascadeur/saya_v2_kling_branch1_heavy.casc` (`0..120`, 24 keys) | `kling_saya_branch1_heavy.mp4` | ⬜ Pending export |
| **`L-L-H`** | Flash Kesa-Giri → Whip Kiriage → **Piercing Tsuki Lunge Thrust** | Branches after `L2` (`f60@24fps` / `f75@30fps`) · Guard-breaker | ✅ Cascadeur ready | `kling_saya_branch2_llh_start_f60.png` | `D:/AI/anims/saya/cascadeur/saya_v2_kling_branch2_llh_tsuki.casc` (`0..90`, 20 keys) | `kling_saya_branch2_llh_tsuki.mp4` | ⬜ Pending export |
| **`H-H-H`** | **Ichimonji Overhead Split** → **Ground-Scraping Rising Uppercut** → **Full-Torque Execution Cleave** | Heavy 3-hit Posture-Breaker chain directly from Combat Idle (`7s`, Kling 4.5 Preview `480p`) | ✅ Cascadeur ready (user polished) | `saya_v2_mannequin_battle_idle.png` | `D:/AI/anims/saya/cascadeur/saya_v2_kling_hhh_heavy_clean.casc` (`0..210`, 32 keys) | `kling_saya_hhh_heavy_v2.mp4` | ⬜ Pending export |
| **`H-H-L`** | Ichimonji Overhead Split → Ground-Scraping Rising Uppercut → **Backstep Flash Cut** | Branches after `H2` (`f80@24fps` / `f100@30fps`) · Fast `0.80s` dodge-slash retreat (`3s` source trimmed to `0..24`) | ✅ Cascadeur ready (Video-vs-Casc verified) | `kling_saya_branch5_hhl_start_f80.png` | `D:/AI/anims/saya/cascadeur/saya_v2_kling_branch5_hhl_backstep.casc` (`0..24`, 9 keys) | `kling_saya_branch5_hhl_backstep.mp4` | ⬜ Pending export |
| **`H-L-L`** | Ichimonji Overhead Split → **Rising Swallow Flick** → **Razor Cross-Cut (Swallow's Counter)** | Branches after `H1` (`f52@24fps` / `f65@30fps`) · Fast poise-break punish (`4s`, Kling 4.5 Preview `480p`) | ✅ Cascadeur ready | `kling_saya_branch3_hll_start_f52.png` | `D:/AI/anims/saya/cascadeur/saya_v2_kling_branch3_hll_swallow.casc` (`0..80`, 19 keys) | `kling_saya_branch3_hll_swallow.mp4` | ⬜ Pending export |
| **`H-L-HOLD H`** | Ichimonji Overhead Split → Rising Swallow Flick → **Heaven-Splitting Kabutowari (Charged)** | **HOLD `H` charge** after `H-L` (`f24@24fps` / `f30@30fps`) · Saya's heaviest leaping guillotine finisher (`5s`, Kling 4.5 Preview `480p`) | ✅ Cascadeur ready | `kling_saya_branch4_hlh_start_f24.png` | `D:/AI/anims/saya/cascadeur/saya_v2_kling_branch4_hlh_kabutowari.casc` (`0..150`, 26 keys) | `kling_saya_branch4_hlh_kabutowari.mp4` | ⬜ Pending export |

### Intermediate Hit → Combat Idle Transitions (Auto-Reset When Combo Stops)
Every mid-combo hit has its own Cascadeur recovery clip back to canonical battle idle (`saya_v2_kling_hhh_heavy_clean.casc` `f0`) if the player stops pressing buttons:

| Hit | Start Source Frame | Duration | Transition Cascadeur File | Verified |
| :--- | :--- | :--- | :--- | :--- |
| **`L1 → Idle`** | `saya_v2_kling_anime_combo1_solid.casc` `f50` | `0..20` (`0.67s`) | `D:/AI/anims/saya/cascadeur/transitions/saya_v2_L1_to_idle.casc` | ✅ `min_head=16.2cm`, `0.00cm` knee err |
| **`L2 → Idle`** | `saya_v2_kling_anime_combo1_solid.casc` `f75` | `0..20` (`0.67s`) | `D:/AI/anims/saya/cascadeur/transitions/saya_v2_L2_to_idle.casc` | ✅ upright front-chest arc, `0.00cm` knee err |
| **`L-H (Trip) → Idle`** | `saya_v2_kling_branch1_heavy.casc` `f35` | `0..22` (`0.73s`) | `D:/AI/anims/saya/cascadeur/transitions/saya_v2_LH_trip_to_idle.casc` | ✅ `min_head=26.5cm` (also used if enemy not tripped) |
| **`H1 → Idle`** | `saya_v2_kling_hhh_heavy_clean.casc` `f65` | `0..24` (`0.80s`) | `D:/AI/anims/saya/cascadeur/transitions/saya_v2_H1_to_idle.casc` | ✅ `min_head=24.2cm`, `0.00cm` knee err |
| **`H2 → Idle`** | `saya_v2_kling_hhh_heavy_clean.casc` `f100` | `0..24` (`0.80s`) | `D:/AI/anims/saya/cascadeur/transitions/saya_v2_H2_to_idle.casc` | ✅ `min_head=22.8cm`, `0.00cm` knee err |
| **`H-L → Idle`** | `saya_v2_kling_branch3_hll_swallow.casc` `f30` | `0..20` (`0.67s`) | `D:/AI/anims/saya/cascadeur/transitions/saya_v2_HL_swallow_to_idle.casc` | ✅ `min_head=29.3cm`, `0.00cm` knee err |

### Magic / Spell Casting Animations (From Combat Idle)
| Spell Type | Description | Duration | Status | Cascadeur File | Source Video |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Short Spell Cast (*Kuji-in* Seal)** | Lowers katana slightly in right hand, raises left hand in two-finger *Kuji-in* spell seal (index + middle parallel straight up, ring + pinky curled, thumb tucked on ring), returns to combat idle | `0..36` (`1.20s` @ 30fps, 10 `LINEAR` keys) | ✅ Cascadeur ready (3-angle hand + Video-vs-Casc verified) | `D:/AI/anims/saya/cascadeur/saya_v2_kling_spell_short_kujiin_v2.casc` | `kling_saya_spell_short_kujiin.mp4` |
| **Spell-Charge Loop (*Kuji-in* Chant)** | Seamless infinite charging loop (`f0 == f48`) built directly from `f16` *Kuji-in* hold — rhythmic breathing/hips gather, subtle resonant mana pulse on raised seal hand, grounded planted feet | `0..48` (`1.60s` @ 30fps, 9 `LINEAR` keys, `0.000cm` loop seam) | ✅ Cascadeur ready (4-angle + 5 body-part close-up verified) | `D:/AI/anims/saya/cascadeur/saya_v2_spell_charge_loop.casc` | Built from `saya_v2_kling_spell_short_kujiin_v2.casc` `f16` |

### Planned / Future Saya Branches
- **All 7 main Saya 3-hit combo branches + all 6 intermediate hit-to-idle transitions complete in Cascadeur!** *(Next: split & export GLBs to Godot CombatDirector, or start next character.)*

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
