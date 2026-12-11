# Stereo Camera Geometry, Parallax Budget, and Rigging Mathematics

This reference document details the geometric principles, interpupillary distance (IPD) calculations, parallax budget formulas, and camera rigging configurations used in stereoscopic 3D capture.

---

## 1. Geometric Optics of Binocular Disparity

Stereoscopic depth perception relies on horizontal disparity between the images captured by two offset lenses or cameras.

```
                         P (Target Object in 3D Space)
                        / \
                       /   \
                      /     \
                     /       \
                    /         \
                   /           \
                  /             \
                 /               \
                /                 \
        L1 (Left Lens)      L2 (Right Lens)
           |                       |
           +<-------- B ---------->+ (Baseline: the distance between the lenses)
           |                       |
     Left Image Plane        Right Image Plane
      [--- x_L ---]           [--- x_R ---]
```

```mermaid
graph TD
    P((Target Object P)) --> L1[Left Lens L1]
    P --> L2[Right Lens L2]

    L1 --> ImgL[Left Image Plane x_L]
    L2 --> ImgR[Right Image Plane x_R]

    subgraph Disparity & Convergence
        L1 <-->|Baseline B| L2
        ImgL --> Disp[Screen Disparity d = x_L - x_R]
        ImgR --> Disp
    end
```

---

## 2. Parallax Types and Screen Convergence

Parallax ($p$) is the distance between corresponding points of the left and right eye images on the display screen.

The positive/negative naming below is the common cinema convention.
Some computer-vision texts reverse the signs, so equations and interchange formats should define their convention rather than relying on the words alone.

```
1. ZERO PARALLAX (Screen Plane)
   Left Eye Ray  \
                  +---> Point on Screen Surface (P_screen)
   Right Eye Ray /

2. NEGATIVE PARALLAX (In Front of Screen / Pop-Out)
   Left Eye Ray  ----\ /----
                      X  Point Appears in Space (P_popout)
   Right Eye Ray ----/ \----

3. POSITIVE PARALLAX (Behind Screen / Into Depth)
   Left Eye Ray  -----\
                       \  Point Appears Behind Screen (P_depth)
   Right Eye Ray ------/
```

```mermaid
block-beta
    columns 1
    block:popout
        P1["Negative Parallax (Pop-out): Left/Right rays cross in front of screen"]
    end
    block:zero
        P2["Zero Parallax Plane: Points converge exactly on display screen surface"]
    end
    block:depth
        P3["Positive Parallax (In-depth): Left/Right rays converge behind screen"]
    end

    style P1 fill:#f9d,stroke:#333
    style P2 fill:#dfd,stroke:#333
    style P3 fill:#ddf,stroke:#333
```

### 2.1 The display's limit, the scene's cameras, and the frame

[![Seen from above: the limit at the display with its front and back limits; the two cameras of a 3D scene meeting at the plane of zero parallax; an element in front of a framed screen cut at the edge for one eye; the same element whole in a headset](images/depth-limit-and-scene-cameras.png)](images/depth-limit-and-scene-cameras.svg)

Two quantities are easily taken for one.

- **The limit at the display** is how much negative and positive parallax the screen may show: how far in front of it and behind it content may appear. It is measured at the screen, and it belongs to the display and to the person looking at it.
- **The camera separation inside a 3D scene** is measured in the scene's own units. It is chosen so that the scene's nearest and farthest points land inside the display's limit, with the plane of zero parallax where the scene meets the screen; section 3.2 works that from a depth range to a baseline. So it is a result of the limit, not the limit itself.

**The frame.**
An element with negative parallax near the edge of a framed screen is cut by a frame that lies behind it: one eye loses a part that the other still sees, and the two eyes no longer receive the same picture of it.
This is the stereo window violation, and it is why content for a 3D TV, monitor or cinema screen is kept at or behind the screen plane where it meets the edge.

**A headset.**
A window or an object floating in a headset has no frame at its depth: the display's own edge lies far out in the field of view.
The same element reaches both eyes whole, so there is more room in front than a framed screen allows.

---

## 3. Mathematical Calculations for Camera Baseline

### 3.1 The 1/30th Rule (Rule of Thumb)

A traditional practical rule for natural depth:

$$ B = \frac{D_{\text{near}}}{30} $$

Where:
- $B$ = Camera baseline (distance between lens centers)
- $D_{\text{near}}$ = Distance from camera to nearest subject in scene

This is a starting heuristic, not a comfort or safety test.
Screen size, viewing distance, focal length and the far limit of the scene all affect the displayed parallax; the budget calculation below is the stronger check.

### 3.2 Parallax Budget: From the Scene's Depth Range to a Baseline

For parallel cameras (convergence set afterwards by horizontal image translation), a point at distance $D$ lands $f B / D$ apart on the two sensors.
Between the nearest and farthest subjects the disparity therefore spans

$$ \Delta d = f \, B \left( \frac{1}{D_{\text{near}}} - \frac{1}{D_{\text{far}}} \right) $$

on the sensor, and that span is magnified on the display by $W_{\text{screen}} / W_{\text{sensor}}$:

$$ \Delta p = \Delta d \cdot \frac{W_{\text{screen}}}{W_{\text{sensor}}} $$

Horizontal image translation moves the whole span forward or back but does not change its size, so the span is what the baseline controls.
Solving for the largest baseline that keeps $\Delta p$ inside a chosen budget $p_{\text{budget}}$:

$$ B_{\text{max}} = \frac{p_{\text{budget}} \, W_{\text{sensor}}}{W_{\text{screen}} \, f \left( \frac{1}{D_{\text{near}}} - \frac{1}{D_{\text{far}}} \right)} $$

Where:
- $f$ = Lens focal length
- $B$ = Baseline between the lenses
- $D_{\text{near}}$, $D_{\text{far}}$ = Distances to the nearest and farthest subjects
- $W_{\text{sensor}}$, $W_{\text{screen}}$ = Sensor width and displayed image width

The budget is a comfort choice, commonly expressed as a small percentage of screen width.
One limit is physical rather than a matter of taste: positive parallax wider than the viewer's own eye separation (about 65 mm) makes the eyes diverge, so the far end of the span must stay below it on the largest screen the picture will be shown on.

---

## 4. Camera Rigging Configurations

```
1. PARALLEL RIG WITH HIT (Horizontal Image Translation)
   L1 [ || ] <--- B ---> [ || ] L2
   - Optical axes are strictly parallel (no keystone distortion).
   - Convergence plane is set digitally in post via horizontal offset.

2. CONVERGED / TOE-IN RIG
   L1 [ // ] <--- B ---> [ \\ ] L2
   - Optical axes angle inward towards a focal point.
   - Causes vertical parallax at corners (keystone distortion) requiring correction.

3. BEAM-SPLITTER / MIRROR RIG
   Camera 1 (Shooting through 45-degree semi-silvered mirror)
      |
      V  [Mirror] ---> Camera 2 (Shooting reflection at 90 degrees)
   - Allows baseline B to be reduced below physical camera body width (B < 65mm).
```

```mermaid
graph TD
    A[Camera Rig Types] --> B[Parallel Rig + HIT]
    A --> C[Toe-in / Converged Rig]
    A --> D[Beam-Splitter / Mirror Rig]

    B --> B_Note[Zero Keystone distortion; convergence adjusted in post]
    C --> C_Note[Causes Keystone distortion; requires optical rectification]
    D --> D_Note[Allows sub-65mm baseline for close-up macro work]
```

---

## Summary Parameters Table

| Rig Type | Baseline Range | Distortions | Typical Usage |
| :--- | :--- | :--- | :--- |
| Side-by-Side Bar | Limited by camera/lens body width; may be below, near or above 65 mm | Hyperstereo only when the chosen baseline is large for the scene | General work; larger baselines for distant subjects |
| Beam-Splitter | $0 - 65\text{ mm}$ | Reflection polarization mismatch | Close-ups, Close dialogue |
| Toe-In Rig | Variable | Keystone (Vertical Parallax) | Needs keystone correction; a parallel rig with HIT avoids it |

---

## References

- Lipton, Lenny. *Foundations of the Stereoscopic Cinema*, Van Nostrand Reinhold, 1982.
- Mendiburu, Bernard. *3D Movie Making: Stereoscopic Digital Cinema from Script to Screen*, Focal Press, 2009.
- Woods, Andrew J., Docherty, Tom, and Koch, Rolf. *"Image distortions in stereoscopic video systems."* Proceedings of SPIE 1915, Stereoscopic Displays and Applications IV, 1993.
