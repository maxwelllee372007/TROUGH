# TROUGH

A third-person rock-climbing game built in **Unreal Engine 5.6**, Blueprint-only.

![TROUGH test map](Docs/trough.jpg)

The character moves across a desert test map and onto a set of climbable
structures. A Blueprint **climbing-state detector** tracks when the body is
gripping a surface versus grounded or airborne. The default map is the test
scene used to tune that state machine.

## Builds

- Windows: [TROUGH-Windows-Shipping.zip](https://github.com/maxtlee/TROUGH/releases/download/trough-v0.1.0/TROUGH-Windows-Shipping.zip)
- Linux: [TROUGH-Linux-Shipping.tar.gz](https://github.com/maxtlee/TROUGH/releases/download/trough-v0.1.0/TROUGH-Linux-Shipping.tar.gz)

Both need a Vulkan-capable GPU and current drivers.

## Repository layout

| Path | Purpose |
|---|---|
| `Content/` | maps, meshes, materials, character assets |
| `Config/` | project and input configuration |
| `TROUGH.uproject` | Unreal Engine 5.6 project file |

Open `TROUGH.uproject` in UE 5.6 to edit the project. Build artifacts
(`Binaries/`, `Build/`, `DerivedDataCache/`, `Intermediate/`, `Saved/`,
`MyProject/`) are ignored.

## Screenshots

![Climbing structure](Docs/trough-structure.jpg)

![Character at a climbable pillar](Docs/trough-climb.jpg)

![Moving across the test map](Docs/trough-action.jpg)
