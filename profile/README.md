<p align="center">
  <img src="../assets/banner.svg" alt="Aether Team Banner" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Minecraft-1.21.4+-E5B95C?style=for-the-badge&logo=minecraft&logoColor=111" alt="Minecraft 1.21.4+" />
  <img src="https://img.shields.io/badge/Fabric-0.20+-DBD0B4?style=for-the-badge&logo=fabric&logoColor=111" alt="Fabric" />
  <img src="https://img.shields.io/badge/Paper_%26_Velocity-1.21.4-4B9EFF?style=for-the-badge&logo=papermc&logoColor=fff" alt="Paper & Velocity" />
  <img src="https://img.shields.io/badge/Java_21_%2F_Kotlin-Modern_Stack-7F52FF?style=for-the-badge&logo=kotlin&logoColor=fff" alt="Java 21 & Kotlin" />
  <img src="https://img.shields.io/badge/Model-Open_Core_%2B_Ecosystem-2EA043?style=for-the-badge" alt="Open Core" />
</p>

<p align="center">
  <b>Building the modern, open-core RPG UI, 3D Model, Over-the-Shoulder Camera &amp; Skeletal Animation ecosystem for Minecraft 1.21.4+.</b><br/>
  <sub>打造面向 Minecraft 1.21.4+ 的次世代开源 RPG 引擎、骨骼动作基础库与创作者生态</sub>
</p>

---

## ⚔️ Core Ecosystem / 核心项目矩阵

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🏛️ <a href="https://github.com/AtherTeam-s/AtherEngine">AtherEngine</a></h3>
      <p><b>Full-Stack RPG Engine (Paper 1.21.4 + Velocity + Fabric)</b></p>
      <ul>
        <li>🎨 <b>Modern UI &amp; HUD</b>: Dark-Gold RPG HUD, 46-slot inventory, Merkle-verified IR UI protocol</li>
        <li>🐉 <b>Direct <code>.bbmodel</code> Renderer</b>: Native Blockbench entity models with Catmull-Rom interpolation &amp; 120ms crossfade</li>
        <li>🎥 <b>Over-the-Shoulder Camera</b>: Decoupled 360° free-look, omnidirectional locomotion (万向跑), 8-ray anti-clipping &amp; AimFix</li>
        <li>🛡️ <b>Server-Authoritative Combat</b>: <code>sequenceId</code> ACK/REJECT sync, <code>ATTACK_SPEED</code> scaling &amp; swept hitbox validation</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🗡️ <a href="https://github.com/AtherTeam-s/AetherAnimLib">AetherAnimLib</a></h3>
      <p><b>Standalone Player Animation Library &amp; Server API</b></p>
      <ul>
        <li>🦴 <b>Hierarchical Waist-Root Rig</b>: JOML Quaternion <code>Pelvis × Torso</code> cascade with dynamic Steve/Alex shoulder alignment</li>
        <li>🖐️ <b>7-Layer Forearm &amp; Wrist Chain</b>: True palm-locked weapon rotation &amp; 4-space coordinate sampling</li>
        <li>📦 <b>Zero-Code AnimPacks</b>: Bedrock <code>1.8.0</code> + <code>aether_easing</code> loader with <code>F3+T</code> hot reload from any resource pack</li>
        <li>🔬 <b>Built-in Studio Tools</b>: <code>F8</code> 3D RGB Gizmo + 5-phase timeline HUD &amp; <code>F9</code> Matrix Calibration Lab</li>
      </ul>
    </td>
  </tr>
</table>

---

## ✨ Why Aether? / 为什么选择 Aether？

| Dimension | Legacy 1.12.2 Engines | Aether Ecosystem (1.21.4+) |
| :--- | :--- | :--- |
| **Minecraft Version** | Stuck on 1.12.2 legacy rendering | Native **MC 1.21.4+** (Java 21, Sodium &amp; Iris friendly) |
| **Animation Workflow** | Hardcoded math or closed proprietary formats | **Blockbench / Bedrock `1.8.0`** standard + `F3+T` instant hot reload |
| **Modularity** | Monolithic closed plugins | **Open-Core** (`AetherAnimLib` standalone API callable by any plugin/mod via ID) |
| **Combat Sync** | Desynced client swings &amp; static hitboxes | `sequenceId` ACK/REJECT + configurable `Contact Marker` + multi-substep swept hitboxes |

---

## 🚀 Quick Integration / 快速集成示例

Triggering any namespaced animation from Paper 1.21.4 takes **one line of code** or a single command:

```kotlin
// Server-side Kotlin / Java API (Paper 1.21.4)
AetherAnimApi.playAction(player, "aether:sword_basic_slash")
```

```text
# In-game testing command
/aetheranim play <player> aether:sword_basic_slash
```

---

## 🗺️ Roadmap & Ecosystem Model / 开源与生态规划

- **Open-Source Core (Free Forever)**
  - `AetherAnimLib` (Client Fabric Mod + Server Sync API + `F8`/`F9` Studio Calibration Tools)
  - `AtherEngine Core` (Base UI/HUD engine, `.bbmodel` renderer, over-the-shoulder camera &amp; base combat examples)
- **Creator &amp; Pro Add-on Ecosystem**
  - Plug-and-play **AnimPacks / Weapon Movesets** (Wuxia, Souls-like, Fantasy Boss packs)
  - Commercial **UI Theme Packs** &amp; **Visual Studio Pro** authoring tools

---

<p align="center">
  <sub>Crafted with precision by <b>AtherTeam-s</b> · Built for the next generation of Minecraft RPG servers.</sub>
</p>
