# Numerical derived algebra

Consider a complex with two nonzero terms. Its only differential has matrix
$A=\operatorname{diag}(1,10^{-14})$ over the rationals. Both columns are
independent, so the kernel and cokernel are zero. How could a computation
report a class in each degree?

A numerical rank calculation can discard the second direction. In this example
that gives the ranks we would get by replacing $10^{-14}$ with zero. The
second basis vector now spans the kernel, and its counterpart in the target
represents a nonzero class in the cokernel. We can see precisely which
information disappeared.

## Rank and solve decisions

TamerOp computes with rational or prime field coefficients. The matrix entries
determine the field. To compare the exact answer with a numerical one, keep
the rational matrix and pass a floating point copy to Julia's `LinearAlgebra`.

```julia
import TamerOp as OP
import LinearAlgebra

A = OP.QQ[1 0; 0 1//big(10)^14]
@assert OP.FieldLinAlg.rank(A) == 2

M = Float64.(A)
@assert LinearAlgebra.rank(M; atol=1e-12, rtol=0.0) == 1
@assert size(LinearAlgebra.nullspace(M; atol=1e-12, rtol=0.0), 2) == 1
```

The singular values of this matrix measure how much it stretches the two
coordinate directions. They are $1$ and $10^{-14}$. With `rtol=0`, the
numerical rank counts singular values strictly greater than the absolute
cutoff $\tau$. Try the middle choice below. The smaller singular value
equals the cutoff, so only the first direction survives.

```@raw html
<link rel="stylesheet" href="../assets/arithmetic/choices.css">
<figure class="arithmetic-example" id="cutoff-explorer" data-arithmetic-example="cutoff">
<div class="choice-control"><label for="cutoff-choice">Absolute cutoff τ</label>
<select id="cutoff-choice" aria-describedby="cutoff-explanation" disabled>
<option value="fine">τ = 10⁻¹⁶</option>
<option value="equal">τ = 10⁻¹⁴</option>
<option value="coarse" selected>τ = 10⁻¹²</option>
</select></div>
<div class="choice-drawing"><svg viewBox="0 0 250 230" role="img" aria-label="τ = 10⁻¹². The second direction lies below the cutoff. The numerical image keeps the first coordinate, while the second coordinate enters the numerical kernel. The underlying matrix is still invertible."><line x1="22" y1="167" x2="228" y2="167" class="axis"></line><line x1="22" y1="164" x2="22" y2="171" class="axis"></line><text x="22" y="191" text-anchor="middle" class="small">10⁻¹⁶</text><line x1="73.5" y1="164" x2="73.5" y2="171" class="axis"></line><text x="73.5" y="191" text-anchor="middle" class="small">10⁻¹²</text><line x1="125" y1="164" x2="125" y2="171" class="axis"></line><text x="125" y="191" text-anchor="middle" class="small">10⁻⁸</text><line x1="176.5" y1="164" x2="176.5" y2="171" class="axis"></line><text x="176.5" y="191" text-anchor="middle" class="small">10⁻⁴</text><line x1="228" y1="164" x2="228" y2="171" class="axis"></line><text x="228" y="191" text-anchor="middle" class="small">1</text><text x="125" y="218" text-anchor="middle" class="small">Singular value (logarithmic scale)</text><line x1="73.5" y1="40" x2="73.5" y2="163" class="cutoff"></line><text x="73.5" y="25" text-anchor="middle" class="">τ</text><circle cx="228" cy="65" r="5" class="retained"></circle><text x="216" y="70" text-anchor="end" class="">σ₁ = 1</text><circle cx="47.75" cy="118" r="5" class="omitted"></circle><text x="137.5" y="123" text-anchor="start" class="">σ₂ = 10⁻¹⁴</text></svg></div>
<dl class="choice-values">
<dt>Exact rank</dt><dd>2</dd>
<dt>Numerical image dimension</dt><dd data-value="rank">1</dd>
<dt>Numerical kernel dimension</dt><dd data-value="nullity">1</dd>
</dl>
<p class="choice-convention">Filled dots are retained; hollow dots are discarded. The dashed line marks τ. Here rtol = 0, so τ = atol.</p>
<figcaption id="cutoff-explanation" data-choice-explanation aria-live="polite">The second direction lies below the cutoff. The numerical image keeps the first coordinate, while the second coordinate enters the numerical kernel. The underlying matrix is still invertible.</figcaption>
<noscript><p>The displayed case remains available; enable JavaScript to change the selection.</p></noscript>
</figure>
<script src="../assets/arithmetic/choices.js"></script>
```

## Checking numerical results

The kernel calculation gives us a way to check what the cutoff did. Take
$v=(0,1)$. The residual $Av=(0,10^{-14})$ has small norm, yet it is nonzero.
Thus $v$ belongs to the numerical kernel at the selected cutoff $10^{-12}$
and lies outside the exact kernel.

The distinction also matters when solving $Ax=y$. For $y=(0,1)$ the exact
solution is $x=(0,10^{14})$. Discarding the second direction leaves an image
spanned by $(1,0)$, which cannot contain $y$. The
[coordinate calculation](implementation/qq_coordinates.md) shows how to check
membership by substituting a candidate into every equation.

## Near-singular inputs

If the entries are measurements, compare the small singular values with the
precision of the measurements. An absolute cutoff has the units of the
entries. Changing the units rescales the singular values, so keeping that
cutoff fixed can change the reported rank.

When the entries come from an exact presentation, retain them in the intended
field from the start. The [comparison lesson](tutorials/comparisons.ipynb)
keeps the two matrices side by side so we can distinguish changing a
coefficient from changing the accuracy of a numerical calculation.
