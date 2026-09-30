<html><head></head>
<body>

<h1>Geometry of a diffraction experiment</h1>


This page explains the geometry of a general diffraction experiment, and how that geometry is implemented in Reciprocal Lattice Viewer (RLV). The goal is to explain how RLV goes from detector pixels to placing each spot in the reciprocal space. Since RLV is built to work with DIALS (and DIALS is built using dxtbx), much of the geometry model is inherited from these two packages.  The text below covers how DIALS models the reciprocal lattice (the $\mathbf{S}$, $\mathbf{R}(\varphi)$, $\mathbf{F}$, $\mathbf{U}$, $\mathbf{B}$ matrices), and how RLV connects to that model.

## Contents
 - [1. DIALS model: From Miller indices to spot positions](#1-dials-model-going-from-miller-indices-to-reciprocal-lattice-points)
 - [2. How RLV computes spot positions](#2-how-reciprocal-lattice-viewer-computes-spot-positions)
 - [2.1 Reconstructing the reciprocal lattice from its Ewald sphere sections](#21-reconstructing-the-reciprocal-lattice-from-its-ewald-sphere-sections)


## 1. DIALS model: Going from Miller indices to reciprocal lattice points
- DIALS describes where the reciprocal-lattice point of reflection $\mathbf{h}=(h, k, l)^{T}$ is in the laboratory when the goniometer is at angle 
$\varphi$ with one chain of five matrices:

  
  $`\mathbf{r}_{\text{lab}}(\varphi) = \mathbf{S} \mathbf{R}(\varphi) \mathbf{F} \mathbf{U} \mathbf{B} \mathbf{h}`$
  

- $$\mathbf{B}$$ and $$\mathbf{U}$$ describe the <strong>crystal</strong>: $$\mathbf{B}$$ is about the unit cell, while $$\mathbf{U}$$ is about its orientation. $\mathbf{B}$ is called the reciprocal-space orthogonalization matrix. 
The reciprocal basis vectors $$\mathbf{a}^{\*}$$, $$\mathbf{b}^{\*}$$, $$\mathbf{c}^{\*}$$ are generally neither perpendicular nor of equal length, since they are perpendicular only when the unit cell axes are. In that basis, the usual matrix formulas for lengths, angles, and rotations do not apply. 
That is why we need to choose a Cartesian coordinate system in reciprocal space, in units of $$\mathrm{\mathring{A}}^{-1}$$. Matrix $$\mathbf{B}$$ does this. It converts Miller indices $(h, k, l)$ into Cartesian coordinates $(k_x, k_y, k_z)$, along perpendicular axes fixed to the crystal (the crystal frame). 
$\mathbf{U}$ then rotates these coordinates into the crystal's initial orientation in the laboratory frame, before any goniometer rotation. For a single-axis goniometer, this is usually the same as the laboratory frame at $\varphi = 0$; for a multi-axis goniometer, the two differ whenever $\mathbf{F}$ or $\mathbf{S}$ is not the identity matrix (see below).
- For a given unit cell $(a, b, c, \alpha, \beta, \gamma)$, matrix $\mathbf{B}$ is usually defined by convention as a function of these 
  parameters (see Eq. 7 in [DIALS documentation](https://dials.github.io/documentation/conventions.html#equation-recipspaceorthomatrix))

  $`\mathbf{B} = \begin{pmatrix} 
                 \frac{1}{a} & 0 & 0 \\ 
                -\frac{\cos \gamma}{a\sin \gamma} & \frac{1}{b\sin \gamma} & 0 \\
                \frac{bc}{V}\left(\frac{\cos \gamma(\cos \alpha - \cos \beta\cos \gamma)}{\sin\gamma} - \cos \beta \sin\gamma \right) & 
                -\frac{ac(\cos \alpha - \cos\beta \cos\gamma)}{V\sin\gamma} & \frac{ab\sin\gamma}{V}
                \end{pmatrix}`$.

  Where $`V = abc\sqrt{1 - \cos^2\alpha - \cos^2{\beta} - \cos^{2}\gamma + 2\cos\alpha \cos\beta \cos\gamma}`$ 

- $\mathbf{F}$, $\mathbf{R}(\varphi)$ and $\mathbf{S}$ describe the goniometer: how the crystal is carried and rotated. $\mathbf{R}(\varphi)$ is the scan rotation, a rotation by $\varphi$ about the reference rotation axis $\hat{\mathbf{e}}$ (DIALS calls $\hat{\mathbf{e}}$ the rotation axis datum). Here, we use the hat symbol ($\hat{}$) to mark a unit vector ($|\hat{\mathbf{e}}|=1$). $\mathbf{F}$ is called the fixed rotation: it combines all rotations applied to the crystal before the scan rotation, i.e. those of goniometer axes mounted on the scan axis. $\mathbf{S}$ is called the setting rotation: it combines all rotations applied after the scan rotation, i.e. those of goniometer axes that carry the scan axis itself. Together they give the goniometer rotation $\mathbf{S}\mathbf{R}(\varphi)\mathbf{F}$ which acts on a vector from right to left: first $\mathbf{F}$, then $\mathbf{R}(\varphi)$, then $\mathbf{S}$. For a single-axis goniometer, usually $\mathbf{S} = \mathbf{F} = \mathbf{I}$, and the goniometer rotation reduces to the scan rotation $\mathbf{R}(\varphi)$. The animation below shows a 3D model of a multi-axis goniometer, and how three independent rotations stack to produce the final position of the crystal.


<p align="center">
<img width="350" height="300" 
 alt="kappa_goniometer_2" src="https://github.com/user-attachments/assets/428c80eb-9a6d-4971-a6e7-527ce55da786" />
</p>
 

## 2. How Reciprocal Lattice Viewer computes spot positions

The Reciprocal Lattice Viewer (RLV) shows measured diffraction spots in reciprocal space. Many of these spots may not be indexed, i.e. may not have Miller indices, so the DIALS model above, which starts from $\mathbf{h}$, cannot be used for all of them. Instead, RLV works in the opposite direction: from spot positions on the detector to positions in reciprocal space.

The Figure below shows a simplified geometry of a diffraction experiment. The incident beam passes through the crystal and is scattered onto a detector panel. dxtbx describes the beam by a unit vector $\hat{\mathbf{d}}$, which points from the crystal towards the source (X-rays, electrons, neutrons). The incident beam vector is therefore $\mathbf{s}_0 = -\hat{\mathbf{d}}/\lambda$, where $\lambda$ is the wavelength; it points along the beam and has units of Å⁻¹. When $\mathbf{s}_0$ is drawn starting at the crystal (the centre of the Ewald sphere), its tip is the origin of reciprocal space, the point (000), which corresponds to the undiffracted direct beam.



<p align="center">
<img width="540" height="441" alt="detector_geometry" 
 src="https://github.com/user-attachments/assets/466e90c2-87e7-4c75-9330-6ee8025bcc0d" />
</p>

To compute a spot's position in reciprocal space, $`\mathbf{r} = \mathbf{s}_1 - \mathbf{s}_0`$, one first needs the diffracted beam vector $`\mathbf{s}_1`$. Scattering is elastic, so $`\mathbf{s}_1`$ has the same length as $`\mathbf{s}_0`$ (the radius of the Ewald sphere, $`1/\lambda`$), and it points from the crystal towards the spot. It is therefore computed by normalising the spot's position vector $`\mathbf{v}`$ and scaling it by $`1/\lambda`$:

$$
\mathbf{s}_1 = \frac{1}{\lambda}\frac{\mathbf{v}}{|\mathbf{v}|}
$$

To get $`\mathbf{v}`$, the spot position is converted from detector pixels to millimetres in the laboratory frame. A spot at pixel position $`(x_{\rm px}, y_{\rm px})`$ on a panel is first converted to millimetres, $`x_{\rm mm} = x_{\rm px} p_{\rm x}`$ and $`y_{\rm mm} = y_{\rm px} p_{\rm y}`$, and then placed in the laboratory:

$$
\mathbf{v} = \mathbf{o} + x_{\rm mm}\hat{\mathbf{f}} + y_{\rm mm}\hat{\mathbf{s}}
$$

Here, $`p_{\rm x}`$ and $`p_{\rm y}`$ are the pixel sizes (in millimetres), and $`\hat{\mathbf{f}}`$ and $`\hat{\mathbf{s}}`$ are unit vectors along the panel's fast and slow axes (the slow axis $`\hat{\mathbf{s}}`$ is unrelated to the beam vectors $`\mathbf{s}_{0}`$ and $`\mathbf{s}_{1}`$). The 3D vector $`\mathbf{o}`$ is the position of the panel origin (the corner of pixel (0,0), which appears as the top-left corner of the image in the DIALS image viewer) in the laboratory frame, also in millimetres. Note that $`(x_{\rm px}, y_{\rm px})`$ are fractional spot centroids: pixel coordinates are continuous floating-point numbers, with integer values falling on pixel corners. The centre of the first pixel is at (0.5, 0.5), and a centroid can lie anywhere within a pixel.

The scattering vector $`\mathbf{r} = \mathbf{s}_1 - \mathbf{s}_0`$ then equals the reciprocal lattice vector of the lattice point that lies on the Ewald sphere at the moment the spot is recorded.

### 2.1 Reconstructing the reciprocal lattice from its Ewald sphere sections

All $`\mathbf{r}`$ vectors computed as described above lie on the same Ewald sphere, which is fixed in the laboratory and passes through (000). This holds for every image, whatever the crystal orientation was when it was recorded. If we plotted the $`\mathbf{r}`$ vectors of all spots directly, they would therefore not form a lattice: they would all pile up on the surface of this one sphere (shown in the Figure above). The reason is that during the experiment the crystal rotates, and with it the reciprocal lattice, so each image records a different set of lattice points, each in a different orientation. To see a single lattice, the spots from different images must first be brought into one common orientation: the orientation the lattice has before any goniometer rotation is applied, i.e. with all goniometer motors at zero.

To get an intuitive understanding of what happens during the experiment, the short animation in Figure 2(a) shows how the reciprocal lattice rotates with the crystal, and how its points intersect the Ewald sphere. The animation uses a single-axis goniometer, where the only rotation is $`\mathbf{R}(\varphi)`$. This is sufficient to understand the general case, because the extra rotations $`\mathbf{S}`$ and $`\mathbf{F}`$ in the full DIALS model are fixed during a scan; they change the direction of the rotation axis and the starting orientation, but not the fact that the lattice rotates about a single axis.

The main idea is that the snapshot of $`\mathbf{r}`$ vectors (spots) recorded at an angle $`\varphi`$ must be rotated back by $`-\varphi`$ to match the lattice positions in the initial orientation ($`\varphi = 0`$). This works because the reciprocal lattice is rigid: when the crystal rotates, every point of the reciprocal lattice rotates with it, by the same angle about the same axis, so a single inverse rotation brings all the recorded points back to their initial positions at once. Figure 2(a) shows this, and highlights the part of the reciprocal lattice, in its initial orientation, that is recovered from the spots recorded at a single angle $`\varphi`$.

<p align="center">
<img width="35%" alt="ewald_rotate_back"
     src="https://github.com/user-attachments/assets/8b00a28a-8fce-425b-86b5-d0da83321a5f" />
  &nbsp;
<img width="35%" alt="ewald_sphere_sweep" 
 src="https://github.com/user-attachments/assets/7d4b25c0-2ba6-4767-9be4-6f85c07e7995" />
  <br>
<em>Figure 2(a) left: rotating the spots recorded at a single angle φ back by −φ recovers part of the reciprocal lattice in its initial orientation. 2(b) right: the same scan seen from the reference (φ = 0) orientation, where the lattice stays fixed and the Ewald sphere rotates.</em>
</p>

In the animation, the hexagon and the vertical line do not represent the crystal or its unit cell; they only mark a part of reciprocal space, so that it is easy to see that the whole lattice rotates rigidly. The grey hexagon and line show the initial orientation ($`\varphi = 0`$), and the blue ones rotate with the lattice. The picture is a 2D slice through reciprocal space, perpendicular to the rotation axis, and the curvature of the Ewald sphere is exaggerated.

The second animation, in Figure 2(b), shows the same process seen from the fixed φ = 0 frame of reference. In this frame the reciprocal lattice stays still, and the Ewald sphere instead rotates about the (000) point in the opposite direction, by −φ. The animation starts where Figure 2(a) ends: the sphere reappears turned by −φ, so that it passes through the red points recovered in Figure 2(a). The faint red crescent marks the region of reciprocal space covered by that one image (φ ± Δφ/2). As the sphere continues to rotate, it sweeps through the lattice: points crossing it are shown in red, and points it has already crossed, i.e. points that have been recorded as spots, are shown in green. Over the whole scan, the recorded points fill in the lattice in its φ = 0 orientation, and this is what RLV displays.

Mathematically, rotating back by $`-\varphi`$ is

$$
\mathbf{R}(-\varphi) = \mathbf{R}^{-1}(\varphi) = \mathbf{R}^{\rm T}(\varphi)
$$

where $`\mathbf{R}(-\varphi)`$ is the rotation by $`-\varphi`$ about the same axis. The last equality holds because rotation matrices are orthogonal: their columns are perpendicular unit vectors (a rotation preserves lengths and angles), so $`\mathbf{R}^{T}\mathbf{R} = \mathbf{I}`$ and the inverse of a rotation is simply its transpose. For the general goniometer, the inverse of the full goniometer rotation is

$$
(\mathbf{S}\mathbf{R}(\varphi)\mathbf{F})^{-1} = \mathbf{F}^{-1}\mathbf{R}^{-1}(\varphi)\mathbf{S}^{-1} = \mathbf{F}^{\rm T} \mathbf{R}^{\rm T}(\varphi)\mathbf{S}^{\rm T}$$

with the order of the matrices reversed. Since $`\mathbf{S}`$ and $`\mathbf{F}`$ are rotations as well, their inverses are also their transposes. To bring a spot into the initial $`\varphi = 0`$ frame, RLV therefore applies

$$
\mathbf{r}_{0} = \mathbf{F}^{\rm T} \mathbf{R}^{\rm T}(\varphi)\mathbf{S}^{\rm T} \mathbf{r}$$

where $\varphi$ is the angle at which that particular spot was recorded. For a single-axis goniometer ($`\mathbf{S} = \mathbf{F} = \mathbf{I}`$) this reduces to $`\mathbf{r}_{0} = \mathbf{R}^{\rm T}(\varphi)\mathbf{r}`$, the rotation back by $`-\varphi`$ shown in Figure 2(a).


The crystal-frame view goes one step further and also removes the crystal orientation $\mathbf{U}$:

$$
\mathbf{r}_{\rm c} = \mathbf{U}^{-1} \mathbf{r}_0 = \mathbf{U}^{\rm T} \mathbf{r}_0
$$


so the lattice appears in the crystal's own axes, independent of how the crystal was mounted.






