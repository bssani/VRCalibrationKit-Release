# VRCalibrationKit

Precompiled Unreal Engine 5.8 plugin for aligning a virtual vehicle (or any rig) to a physical mock-up in VR. It measures printed ArUco markers with the Quest 3 headset camera, and can restore the alignment later from a spatial anchor.

## Download

Get `VRCalibrationKit_<version>_UE5.8.zip` from [Releases](../../releases). The "Source code" files listed there contain only this page and the guide, not the plugin.

## Requirements

- Unreal Engine 5.8, Windows (PCVR over Meta Horizon Link)
- Meta Quest 3
- Meta XR plugin **1.209.0** for UE 5.8, from Meta (not included)
- To package a project: Visual Studio C++ tools, MSVC toolchain 14.44.35230 or newer

## Install

1. Close Unreal Editor.
2. Copy the `VRCalibrationKit` folder from the zip to `<YourProject>/Plugins/VRCalibrationKit`.
3. Copy Meta XR to `<YourProject>/Plugins/MetaXR` (the folder must contain `OculusXR.uplugin`).
4. Enable VRCalibrationKit, OpenXR and XRBase in the project, then open it.
5. Follow the [Integration Guide](Docs/Integration-Guide.md) for settings, vehicle setup and calibration.

Markers to print at 100% scale: [120 mm](Docs/Markers/markers_aruco4x4_ID1-4_120mm.pdf) (recommended) or [60 mm](Docs/Markers/markers_aruco4x4_ID1-4.pdf).

## Status of 0.1.0

- Checked: opens, packages (Development, Shipping) and starts in an empty Win64 project.
- Not tested yet: headset use with this build, and C++ projects that call the plugin directly.

## License

Not yet decided.
