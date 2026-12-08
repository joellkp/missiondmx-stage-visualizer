# missionDMX 3D Stage Visualizer

For my bachelor's thesis, I built a 3D preview for the missionDMX Project-Editor. A lighting operator can lay out a stage, assign fixtures to DMX channels and use a lighting controller to see where the beams will fall before setting up the rig.

![Full missionDMX editor showing overlapping coloured beams, a lit truss and the fixture inspector](media/stage-visualizer.png)

## From the lighting desk to the stage

I designed the stage model, editor and renderer and integrated them with the existing Project-Editor and Fish backend. The stage editor stores layouts in YAML. A DMX adapter reads the configured universes and updates each fixture from its assigned channels. The Qt viewport redraws on its own timer, so the operator can move the camera between incoming updates. [missionDMX Project-Editor](https://github.com/Mission-DMX/Project-Editor) · [Merged visualizer PR #401](https://github.com/Mission-DMX/Project-Editor/pull/401)

```mermaid
flowchart TD
    Fish["Fish via editor broadcaster"] -->|Universe reply| DMX["DmxVisualizer"]
    DMX -->|Write channel values| Stage["Fixtures in StageConfig"]
    DMX -->|fixtures_updated| Handler["StageVisualizerWidget"]
    Handler -->|Refresh live fields, at most 10 Hz| Panel["Fixture inspector"]
    Stage --> View["OpenGL viewport"]
    Timer["Camera timer requests repaint every 16 ms"] --> View
```

A moving head has two joints. The yoke pans and the head tilts. I mapped the DMX values to the corresponding nodes in the glTF model and attached the light source to the lens. The spotlight and its visible beam follow the same pose. The editor supports fixtures with separate movement and colour controls.

![Animated moving-head beams changing direction and colour on the virtual stage](media/beams.gif)

![Movement and colour channel assignments in the stage editor](media/device-mapping.png)

I adapted *Low Poly Wash Moving Head* by stanyslavDB in Blender to set the model scale and beam origin. [Model](https://sketchfab.com/3d-models/low-poly-wash-moving-head-0c87b5fe159f42be8af7c0f0a5b714dd) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
