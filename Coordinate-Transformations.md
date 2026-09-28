<html><head></head><body><h1>Coordinate transforms in RLV</h1>
<p>This page explains how RLV places each spot in reciprocal space. It covers how that relates to the DIALS model (the $S$, $R$, $F$, $U$, $B$ matrices) and how the crystal-frame option works, in both the original DIALS viewer and RLV. Read it before changing anything in <code>rlv_html/src/io/rlv_io.js</code> or <code>rlv_html/src/io/ExptParser.js</code>.</p>
<p>Code references use function names, which stay stable; line numbers drift.</p>
<p><strong>Contents</strong></p>
<ol>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#1-summary">Summary</a></li>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#2-notation-and-conventions">Notation and conventions</a></li>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#3-the-dials-model-frames-and-the-s-r-f-u-b-matrices">The DIALS model: frames and the S, R, F, U, B matrices</a></li>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#4-the-other-models-in-the-expt-file">The other models in the <code>.expt</code> file</a></li>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#5-forward-from-hkl-to-the-detector">Forward: from hkl to the detector</a></li>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#6-inverse-from-a-spot-on-the-detector-to-a-point-in-the-viewer">Inverse: from a spot on the detector to a point in the viewer</a></li>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#7-crystal-frame">Crystal frame</a></li>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#8-scan-varying-models-and-frameorientations">Scan-varying models and <code>FrameOrientations</code></a></li>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#9-what-the-variables-in-exptparserjs-actually-hold">What the variables in <code>ExptParser.js</code> actually hold</a></li>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#10-known-issues">Known issues</a></li>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#11-how-to-check-the-transforms">How to check the transforms</a></li>
<li><a href="https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#12-file-map">File map</a></li>
</ol>
<hr>
<h2>1. Summary</h2>
<p>DIALS describes where the reciprocal-lattice point of reflection $\mathbf{h}$ is in the laboratory when the goniometer is at angle $\varphi$ with one chain of five matrices:</p>
<p>$$
\boxed{;\mathbf{r}_{\text{lab}}(\varphi) ;=; S;R(\varphi);F;U;B;\mathbf{h};}
$$</p>
<ul>
<li>$B$ and $U$ describe the <strong>crystal</strong>: its cell and its orientation.</li>
<li>$F$, $R(\varphi)$ and $S$ describe the <strong>goniometer</strong>: how the crystal is carried and rotated.</li>
</ul>
<p><strong>Both viewers (DIALS and RLV) do not use $\mathbf{h}$ to place points.</strong> They take each observed spot, compute $\mathbf{r}_{\text{lab}}(\varphi) = \mathbf{s}_1-\mathbf{s}_0$ from its detector position, and then peel matrices off the left of the chain:</p>

Viewer mode | What is removed | Point shown | Equals, for a perfect model
-- | -- | -- | --
Normal (lab frame) | $S$, $R(\varphi)$, $F$ | $\mathbf{r}0 = F^{-1}R(-\varphi)S^{-1},\mathbf{r}{\text{lab}}$ | $U B,\mathbf{h}$
Crystal frame | $S$, $R(\varphi)$, $F$, and $U$ | $\mathbf{r}c = U^{-1}F^{-1}R(-\varphi)S^{-1},\mathbf{r}{\text{lab}}$ | $B,\mathbf{h}$

</body></html># Coordinate transforms in RLV

This page explains how RLV places each spot in reciprocal space. It covers how that relates to the DIALS model (the $S$, $R$, $F$, $U$, $B$ matrices) and how the crystal-frame option works, in both the original DIALS viewer and RLV. Read it before changing anything in `rlv_html/src/io/rlv_io.js` or `rlv_html/src/io/ExptParser.js`.

Code references use function names, which stay stable; line numbers drift.

**Contents**

1. [[Summary](https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#1-summary)](#1-summary)
2. [[Notation and conventions](https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#2-notation-and-conventions)](#2-notation-and-conventions)
3. [[The DIALS model: frames and the S, R, F, U, B matrices](https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#3-the-dials-model-frames-and-the-s-r-f-u-b-matrices)](#3-the-dials-model-frames-and-the-s-r-f-u-b-matrices)
4. [The other models in the `.expt` file](#4-the-other-models-in-the-expt-file)
5. [[Forward: from hkl to the detector](https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#5-forward-from-hkl-to-the-detector)](#5-forward-from-hkl-to-the-detector)
6. [[Inverse: from a spot on the detector to a point in the viewer](https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#6-inverse-from-a-spot-on-the-detector-to-a-point-in-the-viewer)](#6-inverse-from-a-spot-on-the-detector-to-a-point-in-the-viewer)
7. [[Crystal frame](https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#7-crystal-frame)](#7-crystal-frame)
8. [Scan-varying models and `FrameOrientations`](#8-scan-varying-models-and-frameorientations)
9. [What the variables in `ExptParser.js` actually hold](#9-what-the-variables-in-exptparserjs-actually-hold)
10. [[Known issues](https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#10-known-issues)](#10-known-issues)
11. [[How to check the transforms](https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#11-how-to-check-the-transforms)](#11-how-to-check-the-transforms)
12. [[File map](https://claude.ai/cowork/cse_01JmuV1THCDupenkcZNZrey8#12-file-map)](#12-file-map)

---

## 1. Summary

DIALS describes where the reciprocal-lattice point of reflection $\mathbf{h}$ is in the laboratory when the goniometer is at angle $\varphi$ with one chain of five matrices:

$$
\boxed{\;\mathbf{r}_{\text{lab}}(\varphi) \;=\; S\;R(\varphi)\;F\;U\;B\;\mathbf{h}\;}
$$

- $B$ and $U$ describe the **crystal**: its cell and its orientation.
- $F$, $R(\varphi)$ and $S$ describe the **goniometer**: how the crystal is carried and rotated.

**Both viewers (DIALS and RLV) do not use $\mathbf{h}$ to place points.** They take each observed spot, compute $\mathbf{r}_{\text{lab}}(\varphi) = \mathbf{s}_1-\mathbf{s}_0$ from its detector position, and then peel matrices off the left of the chain:

| Viewer mode | What is removed | Point shown | Equals, for a perfect model |
|---|---|---|---|
| Normal (lab frame) | $S$, $R(\varphi)$, $F$ | $\mathbf{r}_0 = F^{-1}R(-\varphi)S^{-1}\,\mathbf{r}_{\text{lab}}$ | $U B\,\mathbf{h}$ |
| Crystal frame | $S$, $R(\varphi)$, $F$, **and $U$** | $\mathbf{r}_c = U^{-1}F^{-1}R(-\varphi)S^{-1}\,\mathbf{r}_{\text{lab}}$ | $B\,\mathbf{h}$ |

That's the whole idea. The rest of this page explains each matrix, where it lives in the code, and where RLV and DIALS differ.

---

## 2. Notation and conventions

| Symbol | Meaning | Source |
|---|---|---|
| $\mathbf{h}=(h,k,l)^T$ | Miller index, column vector | `miller_index` in `.refl` |
| $\lambda$ | wavelength (Å) | `beam.wavelength` |
| $\mathbf{s}_0$ | incident wavevector, length $1/\lambda$ | $-\hat{\mathbf{d}}/\lambda$, where $\hat{\mathbf{d}}$ = `beam.direction` |
| $\mathbf{s}_1$ | diffracted wavevector, length $1/\lambda$ | from the spot position (section 6) |
| $\varphi$ | rotation angle of the spot (radians) | 3rd component of `xyzobs.mm.value` |
| $S, R(\varphi), F$ | goniometer matrices | section 3 |
| $U, B, A=UB$ | crystal matrices | section 3 |
| $D$ | detector panel matrix | section 4.2 |

- **Units.** Reciprocal-space vectors are in Å⁻¹, detector coordinates in mm, and angles in the code in radians. The `.expt` file stores angles in degrees.
- **Rotations are right-handed.** A rotation by $+\theta$ about a unit axis follows the right-hand rule. This holds for scitbx `axis_and_angle_as_r3_rotation_matrix`, flex `rotate_around_origin` and three.js `applyAxisAngle`. For a rotation matrix, $M^{-1}=M^T$.
- **Vectors are columns, and matrices act from the left.** Read $S R F U B \mathbf{h}$ **right to left**: $B$ is applied first and $S$ last. In three.js, $M\mathbf{v}$ is `v.applyMatrix3(M)`.

### 2.1 Row-major vs column-major

- dxtbx JSON stores each 3×3 matrix as 9 numbers in **row-major** order.
- `new THREE.Matrix3(9 args)` and `.set(9 args)` are row-major, so passing the JSON list in directly gives the right matrix.
- `THREE.Matrix3.elements` and `.fromArray()` are **column-major**. Using them with a JSON list gives the *transpose*.
- scitbx `matrix.sqr(list)` is row-major.

---

## 3. The DIALS model: frames and the S, R, F, U, B matrices

### 3.1 The frames

Think of the chain $S\,R(\varphi)\,F\,U\,B\,\mathbf{h}$ as a sequence of coordinate frames. Each matrix takes a vector from one frame to the next:

```
  h  ──B──►  crystal frame  ──U──►  φ=0 frame  ──F──►  ──R(φ)──►  ──S──►  lab frame at φ
 (hkl)       (Cartesian,           (lab axes,          (goniometer          (where s0, s1 and
              cell axes)            goniometer          carries the           the detector live)
                                    "at zero")          crystal)
```

| Frame | What it is | A vector of $\mathbf{h}$ here |
|---|---|---|
| **Fractional (hkl)** | integer lattice coordinates | $\mathbf{h}$ |
| **Crystal frame** | Cartesian axes fixed to the crystal, with the DIALS/cctbx choice of axes ($\mathbf{c}^*$ along $z$) | $\mathbf{r}_c = B\mathbf{h}$ |
| **φ=0 frame** | lab axes, crystal orientation as refined (goniometer datum at $\varphi=0$, before $F$) | $\mathbf{r}_0 = UB\mathbf{h}$ |
| **Lab frame at φ** | the real laboratory, at the moment the spot is recorded | $\mathbf{r}_{\text{lab}} = SR(\varphi)FUB\mathbf{h}$ |

The reciprocal lattice viewer shows the **φ=0 frame** by default and the **crystal frame** when "crystal frame" is switched on. It never shows the lab frame at φ, because every spot has a different φ.

When $F = I$ the φ=0 frame and the frame "after $F$" coincide, which is the usual case. The table only distinguishes them to be exact.

### 3.2 The matrices one by one

| Matrix | Describes | dxtbx getter | `.expt` JSON key | Fixed or varies | Typical ED value |
|---|---|---|---|---|---|
| $B$ | unit cell (lengths and angles) | `crystal.get_B()` | derived from `real_space_a/b/c` | fixed (or per scan point if scan-varying) | depends on the cell |
| $U$ | crystal orientation | `crystal.get_U()` | derived from `real_space_a/b/c` | fixed (or per scan point) | any rotation |
| $A=UB$ | both together | `crystal.get_A()` | columns = $\mathbf{a}^*,\mathbf{b}^*,\mathbf{c}^*$; $A^{-1}$ has rows `real_space_a/b/c` | as above | |
| $F$ | **fixed rotation**: rotation of the crystal *on top of* the scan axis, applied before the scan rotation | `gonio.get_fixed_rotation()` | `fixed_rotation` | fixed during the scan | $I$ |
| $R(\varphi)$ | the **scan rotation** by $\varphi$ about the axis datum $\hat{\mathbf{e}}$ | built from `gonio.get_rotation_axis_datum()` and `scan.get_angle_from_array_index()` | `rotation_axis` (this is the datum) | changes with every spot | rotation about e.g. $(1,0,0)$ or a tilted axis |
| $S$ | **setting rotation**: rotation of the whole scan axis, applied after the scan rotation | `gonio.get_setting_rotation()` | `setting_rotation` | fixed (or per scan point) | $I$ |

Some details that cause confusion:

- **Axis datum vs rotation axis.** dxtbx has two getters. `get_rotation_axis_datum()` returns $\hat{\mathbf{e}}$, the axis *before* $S$ is applied. `get_rotation_axis()` returns $S\hat{\mathbf{e}}$, the axis as it actually points in the lab. When you undo the chain you have already removed $S$ before you remove $R$, so the undo step must use the **datum**. The JSON key `rotation_axis` stores the datum. When $S=I$ the two are identical.
- **Why both $S$ and $F$ exist.** On a multi-axis goniometer (e.g. a kappa goniometer), one axis is the scan axis. The axes *between* the scan axis and the crystal move with it; together they give $F$. The axes the scan axis is *mounted on* move the scan axis itself; together they give $S$. A single-axis goniometer, which is the normal case in ED, has $S=F=I$.
- **Reverse φ.** "Invert rotation axis" in both viewers replaces $\hat{\mathbf{e}}$ by $-\hat{\mathbf{e}}$, which is the same as replacing $R(\varphi)$ by $R(-\varphi)$.
- **`FrameOrientations` names things differently.** In `dials/algorithms/spot_prediction/frame_orientations.py` the variable called `U` is the **whole** lab orientation $S\,R(\varphi)\,F\,U$ (the code even calls it `SRFU`), and `UB` is $S\,R(\varphi)\,F\,U\,B$. See section 8.

### 3.3 The special case you usually have

For single-axis ED data, $S = F = I$ and the chain collapses to

$$
\mathbf{r}_{\text{lab}}(\varphi) = R(\varphi)\,U\,B\,\mathbf{h},
\qquad
\mathbf{r}_0 = R(-\varphi)\,(\mathbf{s}_1-\mathbf{s}_0),
\qquad
\mathbf{r}_c = U^T R(-\varphi)\,(\mathbf{s}_1-\mathbf{s}_0).
$$

This is why a wrong $F$ (issue 1 in section 10) has gone unnoticed: with $F=I$ it makes no difference.

---

## 4. The other models in the `.expt` file

### 4.1 Beam

`beam.direction` is a unit vector pointing **from the sample towards the source**, which is opposite to the way the beam travels:

$$
\mathbf{s}_0 = -\hat{\mathbf{d}}/\lambda.
$$

dxtbx `beam.get_s0()` and `beam.get_unit_s0()` already include this minus sign. The raw JSON key does not.

### 4.2 Detector

Each panel has a fast axis $\hat{\mathbf{f}}$, a slow axis $\hat{\mathbf{s}}$ and an origin $\mathbf{o}$ (in mm, lab frame). A point $(x,y)$ in mm on the panel is at

$$
\mathbf{v} = \mathbf{o} + x\hat{\mathbf{f}} + y\hat{\mathbf{s}} = D\,(x,y,1)^T,\qquad D=[\hat{\mathbf{f}}\,|\,\hat{\mathbf{s}}\,|\,\mathbf{o}].
$$

For a detector with a hierarchy, `ExptParser.getDetectorData` combines the panel with one parent level: $D = P\,D_{\text{local}} + [\mathbf{0}|\mathbf{0}|\mathbf{o}_p]$, where $P = [\hat{\mathbf{f}}_p|\hat{\mathbf{s}}_p|\hat{\mathbf{f}}_p\times\hat{\mathbf{s}}_p]$.

Pixels → mm: $x_{mm}=x_{px}p_x$ and $y_{mm}=y_{px}p_y$, where $p_x, p_y$ are the pixel sizes. DIALS may also apply a parallax correction; RLV doesn't.

### 4.3 Scan

`scan.properties.oscillation` in current dxtbx files is a **list of start angles, one per image**, in degrees. The oscillation width is `oscillation[1] − oscillation[0]` (see issue 4). In `.refl`, `xyzobs.px.value` z is the fractional image number and `xyzobs.mm.value` z is $\varphi$ in radians.

---

## 5. Forward: from hkl to the detector

This is how DIALS predicts spots, shown here because it is what the viewer undoes.

| Step | Operation | Frame reached |
|---|---|---|
| 1 | $\mathbf{r}_c = B\,\mathbf{h}$ | crystal frame |
| 2 | $\mathbf{r}_0 = U\,\mathbf{r}_c$ | φ=0 frame |
| 3 | $F\,\mathbf{r}_0$ | crystal carried by the axes on the scan axis |
| 4 | $R(\varphi)\,F\,\mathbf{r}_0$ | rotated by the scan |
| 5 | $\mathbf{r}_{\text{lab}} = S\,R(\varphi)\,F\,\mathbf{r}_0$ | lab frame at φ |
| 6 | find $\varphi$ where $\lvert\mathbf{s}_0+\mathbf{r}_{\text{lab}}\rvert = 1/\lambda$, set $\mathbf{s}_1=\mathbf{s}_0+\mathbf{r}_{\text{lab}}$ | diffraction condition |
| 7 | intersect the ray $\mathbf{s}_1$ with a panel: $\mathbf{s}_1\propto D\,(x,y,1)^T$ | detector (mm) |

---

## 6. Inverse: from a spot on the detector to a point in the viewer

**DIALS code:** `dials/array_family/flex_ext.py`: `centroid_px_to_mm` and `map_centroids_to_reciprocal_space`, called from `Render3d.map_points_to_reciprocal_space` in `dials/util/reciprocal_lattice/__init__.py`.
**RLV code:** `rlv_html/src/io/rlv_io.js`: `buildRLV` (first load), `recomputeExpPoints` (reload with options), `getS1`.

| Step | Maths | DIALS | RLV | Match |
|---|---|---|---|---|
| 1. px → mm, and image → φ | $x_{mm}=x_{px}p_x$; $\varphi$ from the scan | `centroid_px_to_mm` (panel strategy, may include parallax; computes φ from the scan) | inside `getS1` (pixel size only); φ **read** from `xyzobs.mm.value` | close; see issues 2, 6 |
| 2. mm → $\mathbf{s}_1$ | $\mathbf{s}_1 = \dfrac{D(x,y,1)^T}{\lvert\cdot\rvert}\dfrac{1}{\lambda}$ | `panel.get_lab_coord`, normalise, ×1/λ | `getS1` | ✓ |
| 3. scattering vector | $\mathbf{r}_{\text{lab}}=\mathbf{s}_1-\mathbf{s}_0$ | `S = s1 - s0` | `(ŝ1 − ŝ0)/λ` | ✓ |
| 4a. remove $S$ | $S^{-1}\mathbf{r}_{\text{lab}}$ | `setting_rotation.inverse() * S` | `applyMatrix3(sr.clone().invert())` | ✓ |
| 4b. remove $R(\varphi)$ | $R(-\varphi)\,\cdot$ about the **datum** | `rotate_around_origin(rotation_axis_datum, -z)` | `applyAxisAngle(ra, -angle)` | ✓ |
| 4c. remove $F$ | $F^{-1}\,\cdot$ | `sample_rotation.inverse() * rlp` | `applyMatrix3(fr.clone().invert().transpose())`, which is $F$, not $F^{-1}$ | ✗ issue 1 |
| 4d. (crystal frame only) remove $U$ | $U^{-1}\,\cdot$ | folded into 4c: `sample_rotation *= U`, so 4c applies $(FU)^{-1}=U^{-1}F^{-1}$ | separate step: `applyMatrix3(crystal.U)`, where `crystal.U` holds $U^T$ | ✓ (section 7) |
| 5. display scale | ×100 (DIALS), ×1000 (RLV) | `rlp * 100` | `SCALE = 1000` | display only |

The order in step 4 is forced by the chain: $S$ was applied last, so it is removed first.

DIALS does step 4 only if the experiment has a goniometer and the scan has an `oscillation` property. RLV also requires `xyzobs.mm.value` to be in the `.refl` file (issue 2).

---

## 7. Crystal frame

### 7.1 What it is for

In the normal view, each experiment's lattice appears in its own orientation $U$. In the crystal frame, $U$ is removed, so:

- every indexed spot of every crystal should sit on the lattice $B\mathbf{h}$, with $\mathbf{c}^*$ along $z$ and $\mathbf{a}^*,\mathbf{b}^*$ fixed by the DIALS/cctbx convention;
- lattices from **several crystals** with the same cell land on top of each other, which makes it easy to compare them and to spot mis-indexed crystals;
- the view no longer depends on how the crystal happened to sit on the grid.

$$
\mathbf{r}_c \;=\; U^{-1}\,F^{-1}\,R(-\varphi)\,S^{-1}\,(\mathbf{s}_1-\mathbf{s}_0) \;\approx\; B\,\mathbf{h}.
$$

### 7.2 How the original DIALS viewer does it

The UI is `dials/util/reciprocal_lattice/viewer.py`: checkbox "Show in crystal frame", phil setting `crystal_frame`. Toggling it calls `update_settings()`, which recomputes all points:

1. `Render3d.map_points_to_reciprocal_space()` calls `reflections.map_centroids_to_reciprocal_space(experiments, crystal_frame=True)`.
2. In `flex_ext.py`, with `crystal_frame=True`:
   - `sample_rotation = F`, then `sample_rotation *= U` gives $FU$.
   - The final step applies $(FU)^{-1} = U^{-1}F^{-1}$, so the points come out as $\mathbf{r}_c$.
   - It always uses the **static** $U$ (`crystal.get_U()`), even if the model is scan-varying.
   - Reflections are selected per experiment by `id`, not by `imageset_id`, so each spot is rotated by the $U$ of the crystal it was indexed to.
   - **Unindexed spots** (`id = -1`) belong to no experiment, so they are never assigned a value. The `rlp` column starts as zeros, so in crystal-frame mode they all sit at the origin.
3. **Overlays** (`viewer.py`, `DrawGL`):
   - Cell: in crystal-frame mode it draws `recip_crystal_vectors`, which `Render3d.load_models` set from the **columns of $B$** (`(100*B).transpose().as_list_of_lists()`). In normal mode it draws the columns of $A$.
   - Beam vector and rotation axis are **not transformed**. They are drawn in lab directions (`beam.get_unit_s0()` and `gonio.get_rotation_axis()`, i.e. $S\hat{\mathbf{e}}$) even in crystal-frame mode, so in that mode they don't match the points.

### 7.3 How RLV does it

The UI is the "crystal frame" toggle (`tog-crystal-frame`) in `rlv_html/src/ui/sidebar.js`, which calls `_applyCrystalFrame(on)`. For every experiment:

1. **Experiments without a crystal** are added to `store.frozenExpts` and hidden while crystal frame is on. They have no $U$ to remove.
2. **Experiments with a crystal** go through `recomputeExpPoints(ds, li, inverted, crystalFrame=true)` in `rlv_io.js`:
   - steps 1–4c as in section 6, then `rlp.applyMatrix3(U)`;
   - `U` is `crystal.U`, which holds $U^T=U^{-1}$ (section 9), so the result is $\mathbf{r}_c$;
   - if the crystal has `A_at_scan_points`, `_interpolateU` gives each spot its **own** $U(\varphi)^T$ (section 8), which is more exact than DIALS for scan-varying models;
   - only reflections with `id == li` are recomputed. **Unindexed spots (`id = -1`) are left at their normal-frame positions**, so if they are displayed they are in a different frame from the indexed spots (issue 10).
3. **Overlays**: `transformExpOverlayVectors(ds, li, true)` applies the same `crystal.U` ($U^T$) to:
   - the cell vectors (columns of $A$), giving the columns of $B$, the same as DIALS;
   - the beam vector and the rotation axis. DIALS doesn't do this. RLV's choice is more consistent, because then all overlays are in the same frame as the points. These use the static $U$, so they are exact only at the reference orientation.

   Switching off calls `transformExpOverlayVectors(..., false)`, which reloads the lab-frame vectors from the parser.

### 7.4 DIALS vs RLV, crystal frame only

| | DIALS | RLV |
|---|---|---|
| Points | $U^{-1}F^{-1}R(-\varphi)S^{-1}\mathbf{r}_{\text{lab}}$ | $U^{T}\,F\,R(-\varphi)S^{-1}\mathbf{r}_{\text{lab}}$ (the $F$ is issue 1) |
| $U$ for scan-varying models | static $U$ | per-spot $U(\varphi)$ from `A_at_scan_points` |
| Cell overlay | columns of $B$ | columns of $B$ (via $U^T A$) |
| Beam and rotation axis | left in the lab frame | rotated by $U^T$ |
| Unindexed spots | collapse to the origin | stay at normal-frame positions |
| Experiments without a crystal | spots with that experiment's `id` are mapped without $U$, i.e. left in the normal frame | hidden ("frozen") |

`crystalFrameVectors()` in `rlv_io.js` is a second route to the crystal-frame cell, but it returns the **rows** of $B$ (issue 3). It isn't imported by `sidebar.js`, `overlays.js`, `main.js` or `store.js`, so it may be unused; check before deleting.

---

## 8. Scan-varying models and `FrameOrientations`

After scan-varying refinement, the models are given at $N = n_{\text{images}}+1$ **scan points** on the image boundaries, $\varphi_k=\varphi_{\text{start}}+k\,\Delta\varphi$. Any of these can vary:

| Model | Per-scan-point data | Used by `FrameOrientations` | Used by DIALS RLV | Used by RLV |
|---|---|---|---|---|
| Crystal $U, B$ | `get_U_at_scan_point`, `get_B_at_scan_point` (`A_at_scan_points` in JSON) | yes | no | $A(\varphi)$ in crystal frame only |
| Goniometer $S$ | `get_setting_rotation_at_scan_point` | yes | no | no |
| Beam $\mathbf{s}_0$ | `get_s0_at_scan_point` | yes | no | no |

`dials/algorithms/spot_prediction/frame_orientations.py` builds the orientation at the **centre of each image**:

1. At each scan point, it forms the full lab orientation `SRFU` $= S_k\,R(\varphi_k)\,F\,U_k$.
2. For image $k$, it takes the rotation from one boundary to the next, $\Delta = M_{k+1}M_k^T$, converts it to an axis and an angle, and applies **half** of it: $M_{k+\frac12}=\Delta^{1/2}M_k$. The result is still a proper rotation.
3. It averages $B$: $B_{k+\frac12}=\tfrac12(B_k+B_{k+1})$. The source marks this with a FIXME; it is an approximation, but the cell changes very little between scan points.
4. It stores `self.U` $= M_{k+\frac12}$ (the lab orientation, **not** the crystal $U$), `self.B`, and `self.UB` $= M_{k+\frac12}B_{k+\frac12}$. That last one is the lab-frame setting matrix for the image: $\mathbf{s}_1-\mathbf{s}_0 = \texttt{UB}\,\mathbf{h}$ for spots on that image.

`dials.frame_orientations` (`command_line/frame_orientations.py`) uses these to print the beam direction as a zone axis $[uvw]$ for each image: $(UB)^T\hat{\mathbf{s}}_0$ scaled. Neither viewer uses `FrameOrientations`.

**RLV's `_interpolateU`** does something simpler per spot. It interpolates $A$ *linearly, element by element*, between the two scan points on either side of the spot's $\varphi$, then computes $U(\varphi)^T = B_{\text{static}}^{-T}A(\varphi)^T$. This has three problems:

- linear interpolation is not a rotation (a small error when $\Delta\varphi$ is small);
- the static $B$ is used even if $B$ varies;
- it relies on the oscillation width being read correctly (issue 4).

A cleaner formula that avoids extracting $U$ at all is

$$
\mathbf{r}_c = B_{\text{static}}\,A(\varphi)^{-1}\,\mathbf{r}_0.
$$

---

## 9. What the variables in `ExptParser.js` actually hold

`getCrystal()` and `getAllCrystals()` give the right results, but the names don't match what's stored. This was checked numerically with a triclinic cell.

| Variable | Name suggests | Actually holds | Why |
|---|---|---|---|
| `crystal.B` | $B$ | $B^T$ (fractionalisation matrix, upper-triangular) | `getBMatrix` fills the fractionalisation matrix row by row |
| `crystal.UB` | $A$ | $A^T$ | built as the inverse of (rows $\mathbf{a},\mathbf{b},\mathbf{c}$) $= A$, then `.transpose()` in place |
| `crystal.U` | $U$ | $U^T=U^{-1}$ | $(B^T)^{-1}A^T=(AB^{-1})^T=U^T$ |
| `crystal.reciprocalCell` | $\mathbf{a}^*,\mathbf{b}^*,\mathbf{c}^*$ in the φ=0 frame | correct: the columns of $A$ | read from `UBArr`, which aliases `UB.elements` **after** the in-place transpose. Reordering these lines would break it |
| `gonio.rotationAxis` | rotation axis | the datum $\hat{\mathbf{e}}$ | from JSON `rotation_axis` |
| `getBeamDirection()` | beam direction | $\hat{\mathbf{d}}$, pointing **towards the source** $=-\hat{\mathbf{s}}_0$ | raw JSON `direction` |

The last row matters for the overlays (issue 9). `buildExptInfo` uses it for `beam_vector`, so the beam arrow points towards the source, whereas DIALS draws $\hat{\mathbf{s}}_0$. It also sets `s0_scaled` to $\hat{\mathbf{d}}/\lambda = -\mathbf{s}_0$. That is the correct **centre of the Ewald sphere** in reciprocal space, since $\lvert\mathbf{r}+\mathbf{s}_0\rvert=1/\lambda$, but the name says the opposite.

---

## 10. Known issues

| # | Issue | Where | Effect | Suggested fix |
|---|---|---|---|---|
| 1 | $F$ applied instead of $F^{-1}$ | `rlv_io.js` `buildRLV`, `recomputeExpPoints` | none when $F=I$; wrong for multi-axis goniometers | `fr.clone().invert()` |
| 2 | Goniometer step skipped when `xyzobs.mm.value` is missing | same functions (`if (gonio && scan && xyzObsMm)`) | `strong.refl` from `dials.find_spots` is shown un-rotated, so lattice rows smear into arcs | compute φ from `xyzobs.px.value` z and the scan |
| 3 | `crystalFrameVectors()` returns the rows of $B$ | `rlv_io.js` | wrong cell wherever it's used (possibly nowhere) | return the columns `[e0,e3,e6]`, `[e1,e4,e7]`, `[e2,e5,e8]`, or delete it |
| 4 | Oscillation width taken as `oscillation[1]`, which is the start of image 2 | `ExptParser.getScan` and the angle-from-frame helper; `rlv_io.js` `_interpolateU` | correct only if the scan starts at 0°; `buildExptInfo` already uses `y − x` | store the width once in `getScan`. *Check against a real `.expt` first.* |
| 5 | Scan-varying $U$ uses static $B$ and linear interpolation | `_interpolateU` | small errors | $B_{\text{static}}A(\varphi)^{-1}\mathbf{r}_0$ |
| 6 | No parallax correction | `getS1` | usually negligible for ED | optional |
| 7 | Multi-axis goniometer: `axisAngleToMatrix(...).transpose()` gives $R(-\theta)$; product order not checked | `ExptParser.getGoniometer` | unknown | check against dxtbx `MultiAxisGoniometer` |
| 8 | Displayed hkl negated "to match dials.image_viewer" | `rlv.html` tooltip | may hide a sign problem | test in section 11 |
| 9 | Beam arrow is $-\hat{\mathbf{s}}_0$; `s0_scaled` is $-\mathbf{s}_0$ | `buildExptInfo` | arrow opposite to DIALS; misleading name | decide on a convention and rename |
| 10 | Crystal frame leaves unindexed spots in the normal frame | `recomputeExpPoints` (filters `exptID === localExpId`) | mixed frames on screen | hide unindexed spots in crystal-frame mode |
| 11 | Scan-varying $S$ and $\mathbf{s}_0$ ignored (DIALS viewer ignores them too) | `rlv_io.js` | small, only for scan-varying beam/goniometer refinement | follow `FrameOrientations` if needed |
| 12 | `export_to_json.py` broken | `main` | `args.json_file` undefined; output discarded; no `direct_cell_frames` | fix when the Python exporter is needed |

---

## 11. How to check the transforms

For indexed spots, the point in the φ=0 frame should equal $A\mathbf{h}$, so $A^{-1}\mathbf{r}_0$ should be close to integers and match `miller_index`. In crystal-frame mode, $B^{-1}\mathbf{r}_c$ should match in the same way. One test checks the detector, beam, goniometer, rotation order and the sign of φ all at once.

```python
# run with dials.python
from dials.array_family import flex
from dxtbx.model.experiment_list import ExperimentListFactory
from scitbx import matrix

expts = ExperimentListFactory.from_json_file("indexed.expt", check_format=False)
refl = flex.reflection_table.from_file("indexed.refl")
refl.centroid_px_to_mm(expts)

sel = refl.get_flags(refl.flags.indexed)

# normal frame: A^-1 r0 ≈ h
refl.map_centroids_to_reciprocal_space(expts)
A_inv = matrix.sqr(expts[0].crystal.get_A()).inverse()
for r0, h in zip(refl["rlp"].select(sel)[:10], refl["miller_index"].select(sel)[:10]):
    print("lab  ", h, [round(x, 3) for x in (A_inv * matrix.col(r0)).elems])

# crystal frame: B^-1 rc ≈ h
refl.map_centroids_to_reciprocal_space(expts, crystal_frame=True)
B_inv = matrix.sqr(expts[0].crystal.get_B()).inverse()
for rc, h in zip(refl["rlp"].select(sel)[:10], refl["miller_index"].select(sel)[:10]):
    print("cryst", h, [round(x, 3) for x in (B_inv * matrix.col(rc)).elems])
```

Then:

1. Dump RLV's `rawData.points / scale_factor` for the same spots in both modes and compare them with DIALS `rlp`. They should agree to about 1e-4 Å⁻¹. For a scan-varying model in crystal-frame mode, expect small differences, because RLV uses $U(\varphi)$ and DIALS uses the static $U$.
2. If $A^{-1}\mathbf{r}_0$ comes out as $+\mathbf{h}$, the tooltip negation (issue 8) needs explaining or removing.
3. Test data to keep:
   - a single-axis ED dataset ($S=F=I$)
   - a scan that doesn't start at 0° (issue 4)
   - a `strong.refl` without `xyzobs.mm.value` (issue 2)
   - a multi-crystal dataset (crystal frame, issue 10)
   - a multi-axis goniometer dataset, if one is available (issues 1, 7)

---

## 12. File map

| File | Role |
|---|---|
| `rlv_html/src/io/ExptParser.js` | reads `.expt` JSON: beam, detector $D$, goniometer $S,F,\hat{\mathbf{e}}$, scan, crystal $U,B,A$ (stored transposed; section 9) |
| `rlv_html/src/io/ReflParser.js` | reads `.refl` columns |
| `rlv_html/src/io/rlv_io.js` | spot → point (`buildRLV`, `recomputeExpPoints`, `getS1`), scan-varying $U$ (`_interpolateU`), overlay vectors (`transformExpOverlayVectors`, `buildExptInfo`) |
| `rlv_html/src/ui/sidebar.js` | crystal-frame toggle (`_applyCrystalFrame`), invert-axis toggle |
| `rlv_html/src/scene/overlays.js` | draws the rotation axis, beam and cell from `rawData.experiments[...]` |
| `rlv.html` | standalone viewer for pre-exported `.rlv.json` |
| `export_to_json.py` | Python exporter built on DIALS `Render3d`, so it inherits the DIALS transforms exactly |
| DIALS `array_family/flex_ext.py` | reference: `centroid_px_to_mm`, `map_centroids_to_reciprocal_space` (including `crystal_frame`) |
| DIALS `util/reciprocal_lattice/__init__.py` | reference viewer logic: `Render3d` |
| DIALS `util/reciprocal_lattice/viewer.py` | reference viewer UI: crystal-frame checkbox, `DrawGL` overlays |
| DIALS `algorithms/spot_prediction/frame_orientations.py` | reference for scan-varying orientation at image centres |
| DIALS `command_line/frame_orientations.py` | uses the above to print zone axes per image |