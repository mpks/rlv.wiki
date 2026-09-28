<html><head></head><body><h1>Coordinate transforms in RLV</h1>
<p>This page explains how RLV turns a spot on the detector into a point in reciprocal space, and how that compares with DIALS. It is meant to be read before changing anything in <code>rlv_html/src/io/rlv_io.js</code> or <code>rlv_html/src/io/ExptParser.js</code>.</p>
<p>Line numbers refer to the code as of September 2026 and will drift. The function names are the stable reference.</p>
<hr>
<h2>1. Summary</h2>
<p>RLV does <strong>not</strong> compute point positions from Miller indices. Every point comes from where the spot was observed on the detector:</p>
<p>$$
\mathbf{r}_0 ;=; F^{-1},R(-\varphi),S^{-1},\big(\mathbf{s}_1-\mathbf{s}_0\big)
$$</p>
<p>For an indexed spot with a perfect model, this is the same point as</p>
<p>$$
\mathbf{r}_0 ;=; U,B,\mathbf{h} ;=; A,\mathbf{h}.
$$</p>
<p>The first formula is what the code evaluates. The second is what the result should equal, and it is the best way to test the code (section 9).</p>
<p>The original DIALS viewer (<code>dials.reciprocal_lattice_viewer</code>) does exactly the same thing. RLV follows it except for the differences listed in section 8.</p>
<hr>
<h2>2. Notation and conventions</h2>

Symbol | Meaning | Where it comes from
-- | -- | --
$\mathbf{h}=(h,k,l)^T$ | Miller index, column vector | miller_index in .refl
$\lambda$ | wavelength (Å) | beam.wavelength in .expt
$\mathbf{s}_0$ | incident beam wavevector, length $1/\lambda$ | $-\hat{\mathbf{d}}/\lambda$, see 3.1
$\mathbf{s}_1$ | diffracted beam wavevector, length $1/\lambda$ | from the spot position, see 5
$\varphi$ | rotation angle of the spot (radians) | 3rd component of xyzobs.mm.value
$S$ | goniometer setting rotation | goniometer.setting_rotation
$F$ | goniometer fixed rotation | goniometer.fixed_rotation
$R(\varphi)$ | rotation by $\varphi$ about the rotation axis datum $\hat{\mathbf{e}}$ | goniometer.rotation_axis
$U$ | crystal orientation (rotation matrix) | derived from real_space_a/b/c
$B$ | reciprocal-cell matrix, depends only on the unit cell | derived from real_space_a/b/c
$A=UB$ | setting matrix; its columns are $\mathbf{a}^,\mathbf{b}^,\mathbf{c}^*$ | derived from real_space_a/b/c
$D$ | detector panel matrix, see 3.2 | detector.panels[i]

</body></html>
