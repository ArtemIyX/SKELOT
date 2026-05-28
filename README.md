# Skelot

![UE](https://img.shields.io/badge/Unreal%20Engine-5.5%20%7C%205.6%20%7C%205.7-0E1128?logo=unrealengine)
![Platform](https://img.shields.io/badge/Platform-Win64-blue)
![License](https://img.shields.io/badge/License-Free-green)
![Status](https://img.shields.io/badge/Status-Community%20Maintained-orange)
![Known Issues](https://img.shields.io/badge/Stability-Known%20Bugs%20%26%20Crashes-red)

Instanced skeletal mesh rendering plugin for Unreal Engine.

Render tens of thousands of skeletal meshes directly in Editor/Game with very low CPU usage.
No custom material is required.
Set up SkeletalMesh LODs, create a `SkelotAnimCollection`, `SkelotRenderParams`, then use ``ASkelotWorld``

Skelot is optimized to be as light as `InstancedSleletalMeshComponent` and is highly suitable for TopDown and RTS games.

## Features

- Supports Modular Mesh. Attach/detach skeletal meshes to instances.
- Supports Dynamic Transition. Smooth blend from sequence A to B. Transitions are generated and cached at runtime on demand.
- Supports Dynamic Pose. Mark instances as dynamic and drive them with custom logic. Physics simulation and `AnimInstance` are supported.
- Everything is done inside Unreal Editor.
- Frustum culling + spatial grid + LOD.
- No anti-aliasing and motion blur artifacts (writes accurate velocity).
- Uses skinning instead of vertex animation (lower VRAM usage + animations can be shared between skeletal meshes using the same skeleton).
- Fully dynamic StructOfArray design (spawn/destroy thousands of instances per frame).
- Supports sockets and attachments.
- Simple line cast via customized `PhysicsBody`.
- Supports `PerInstanceCustomDataFloat` (available in materials).
- Blueprint support.

## Quick Start

1. Enable plugin `Skelot`.
2. Prepare SkeletalMesh LODs.
3. Create a `SkelotAnimCollection` DataAsset.
4. Create a `SkelotRenderParams` DataAsset.
5. Spawn/register instances and drive animation states.

## Engine Support

- UE 5.5: supported.
- UE 5.6: supported.
- UE 5.7: supported (`SKELOT_UE_VERSION 5.7` in source).
- UE 5.8: likely unsupported.

## Links

- Quick start (UE 5.5): [5.5 QuickStart](https://docs.google.com/document/d/1LnxMjQwv1GfKlyzScTGzK73228_L4ZopjruCJ4sG600/edit?tab=t.0#heading=h.qgh1ttdmsmsn)
- Quick start (UE 5.6): [5.6 QuickStart](https://docs.google.com/document/d/1GEybB8BGjn_XXVvdwMbPY7a-zcEd4T6Ezb-FmnsumwM/edit?tab=t.0#heading=h.qgh1ttdmsmsn)
- Win64 demo: [Win64 Demo](https://drive.google.com/file/d/1bAjXvX0qnrkr9kxp0gvTLnj5Yj_ear2s/view)
- Sample project (UE 5.6): [Fab](https://drive.google.com/file/d/1ylU7kaI67z7vnFRLm7_HLJnQnbCQf-Je/view)
- Fab: [Marketplace Page](https://www.fab.com/listings/95495ad4-98b1-4299-a59f-a7b6ab24a2f0)

## Known Issues

This plugin has known bugs and can crash.

Known examples:

- Toggling custom depth can freeze.
- Shadow can disappear for one frame.

Use in production only after testing your exact project and engine build.

## Maintenance Note

Original author is deceased.
This community-maintained release is published for free.

## Source Layout

- Runtime module: `Source/Skelot`
- Editor module: `Source/SkelotEd`
- Plugin descriptor: `Skelot.uplugin`

## Credits

- Original author: [UPO33](https://www.fab.com/sellers/Lazy%20Marmot%20Games)

## License 

[GNU](LICENSE)
