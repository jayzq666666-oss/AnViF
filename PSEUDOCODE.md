# AnViF pseudocode

**Input** — One unannotated cerebral DSA sequence I, with darker contrast-filled vessels.  
**Output** — A native-resolution binary vessel mask for the sequence and framewise opacity estimates.

All fitted quantities belong to the current sequence. Reference masks are reserved for evaluation. Products, bounds and temporal maxima below operate pixelwise.

### 1. Estimate shared anatomy and framewise visibility

~~~text
M, T ← automatic field of view and framewise vessel priors from I
B, A, r ← estimate background, attenuation amplitude and reliability
S₀ ← max over frames of T
V₀ ← clip(T / S₀, 0, 1) with zero visibility where S₀ is zero
X ← fixed noise and sequence summary maps
anchors ← identify reliable positive and negative regions from priors and image evidence
G ← initialize residual generator with zero output
V ← V₀

repeat for the coarse fitting budget:
    S ← sigmoid(safe_logit(S₀) + G(X))
    q ← S × V
    predicted ← B − A × q
    loss ← robust reconstruction error weighted by M × r
          + regional penalties on q relative to T and S relative to S₀
          + spatial and temporal smoothness of V − V₀
          + region-dependent damping of G(X)
    update G and V to minimize loss, holding B and A fixed
    V ← clip(V, 0, 1)

q ← sigmoid(safe_logit(S₀) + G(X)) × V
~~~

The envelope constrains opacity across frames. A low visibility value in a single frame can coexist with strong anatomical support.

### 2. Refine at native resolution

~~~text
main ← primary background
supp ← primary background with robust quadratic correction on reliable background pixels
for b in {main, supp}:
    q′[b] ← refine upsampled q with evidence-gated patch residuals under background b
    Q[b] ← max over frames of q′[b]
    A[b], C[b] ← estimate amplitude and peak attenuation for this branch
    a[b] ← median amplitude on high-confidence trunks
    E[b] ← temporal persistence gated by ridge and signal evidence
    F[b] ← C[b] + max(a[b] − A[b], 0) × Q[b] × E[b]

Fbase ← F[main] + max(a[main] × Q[supp] − F[main], 0) × E[supp] × M
Qpeak ← max(Q[main], Q[supp])
~~~

### 3. Calibrate and verify the tree

~~~text
seeds ← balance foreground and persistent-background seeds agreed on by both branches
p ← fit a histogram gradient boosting model on seed descriptors and score all pixels
Z ← weighted sum of Fbase and p × Qpeak
τ ← nominal cutoff
if sufficient field-boundary artifact samples exist:
    τ ← bounded blend of nominal cutoff and upper quantile of artifact scores

candidates ← pixels inside M with Z ≥ τ
graph ← link candidate components across short gaps using tangent and bolus agreement
tree ← retain the largest linked cluster without filling gaps
mask ← bridge validated gaps and recover nearby segments consistent with
       Qpeak, p and the lagged bolus profiles of the tree
return mask, q′
~~~

The viewer shows saved scores restricted to a final tree. Its example threshold sweep is separate from the sequence-specific calibration above. This outline omits numerical settings, architecture details and implementation-specific checks.
