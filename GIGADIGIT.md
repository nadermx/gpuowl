# Gigadigit: extending gpuowl/PRPLL beyond exponent 2.84B

Goal: support PRP/LL tests of Mersenne exponents up to ~4.2B — covering the
Operation Billion Digits range (first eligible exponent 3,321,928,171 = one
billion decimal digits, EFF $250,000 award tier) — by adding FFT sizes above
the current 128M-word maximum.

## Current limits (measured at commit 4d0e759)

- FFT size = WIDTH x MIDDLE x HEIGHT x 2 words.
- WIDTH in {256, 512, 1K, 4K}; HEIGHT in {256, 512, 1K}; MIDDLE in 1..16.
- Largest shape 4K:16:1K = 128M words; empirical carry model
  (`FFTShape::maxBpw`) gives max exponent 2,838,700,000.
- MIDDLE is a single radix pass: one kernel per radix, src/cl/fft3.cl..fft16.cl,
  driven by fftmiddlein.cl / fftmiddleout.cl. Radix > 16 has no kernel.
- WIDTH=8K and HEIGHT=2K are excluded (workgroup/LDS structure caps a row
  transform at 1K; width 2048 is explicitly skipped in shape normalization).

## Target shapes (carry model: maxBpw = 18.35 + 0.5*(log2(6.8M) - log2(size)))

| shape     | words  | maxBpw | max exponent | verdict |
|-----------|--------|--------|--------------|---------|
| 4K:20:1K  | 168M   | 16.05  | ~2.69B       | too small |
| 4K:24:1K  | 201M   | 15.91  | ~3.20B       | just short of OBD |
| 4K:26:1K  | 218M   | 15.85  | ~3.46B       | OK (middle 26 = 2x13) |
| 4K:32:1K  | 268M   | 15.70  | ~4.21B       | preferred (middle 32 = 4x8 or 2x16) |

Preferred: 4K:32:1K, with 4K:26:1K as a fallback (odd-radix composite may
have friendlier register pressure). At 3.32B the bpw is 12.4 (4K:32:1K) —
comfortably under the carry model, so precision is NOT the risk; the work is
kernel structure, twiddles, and validation.

## Work plan

1. **Composite middle stage**: restructure fftmiddlein/fftmiddleout to allow
   MIDDLE = A*B executed as two radix passes (A, B <= 16) with an inter-pass
   twiddle multiply. This is the core task; everything else is plumbing.
2. **Config plumbing**: extend FFTShape enumeration to admit composite middles
   {26, 32} for WIDTH=4K; keep the carry model formula (it extrapolates);
   update tune.txt handling and the -fft parser (accepts e.g. 4K:32:1K).
3. **Trig tables**: TrigBufCache for the new middle sizes; verify table
   precision at 2^28-scale angles (double-double where upstream already does).
4. **Validation ladder** (each step gates the next):
   a. Known-answer: run p=136,279,841 (known prime, res: terminal LL zero /
      known PRP res64) on 4K:32:1K at absurdly low bpw; must reproduce the
      known result exactly.
   b. Cross-FFT agreement: same mid-size exponents on 64M/128M vs new tier;
      res64 sequences at every 1M-iteration checkpoint must match.
   c. Gerbicz continuous self-check at target bpw with an OBD-scale exponent
      for >= 100M iterations (statistical ROE monitoring vs model).
   d. Independent implementation: Mlucas CPU run at an overlapping size for a
      residue crosscheck on a prefix.
5. **Proof generation at scale**: power-11 proof tmp at p=3.32B is ~850GB of
   residues; validate power 9/10 paths and disk handling.
6. **Upstream PR** to preda/gpuowl once (a)-(c) pass; (d) can trail.

## Context

The mathematical audit (see nadermx eff workspace: referee + modulus-specific
packages, 2026-08) established that no algebraic shortcut to the LL/PRP
recurrence exists in any known model — the sequential work is irreducible.
This project therefore does not make the 1B test cheap (~230 GPU-days on a
GH200-class part); it makes it POSSIBLE, which no production engine can do
today. Dev hardware: RTX 5080 Laptop (OpenCL); validation hardware: rented
GH200 as needed.

## Route B (added 2026-08-07): aevum-engine PFA21 NTT

A second engine route, substantially pre-specified by the fast-forward audit
bundle (eff workspace `artifacts/fastforward-20260807/`):

- Target: `cherubrock-seb/aevum-engine` (paired M31/M61 exact NTT, PFA3/9
  already implemented). Its fail-closed source gate RECOGNIZES the current
  upstream layout; PFA21/PFA33 not yet present.
- Shape for p=3,321,928,171: `pfa21:1:4K:21:512` = 88,080,384 words at
  37.71 bpw — 34.4% fewer words than the stock 2^27 power-of-two plan.
- Already written, in the bundle: exact host oracle for radix-21/33 roots +
  Good-Thomas permutations in both fields (PASS), a generated correctness-first
  OpenCL odd-axis fragment, 20 exact-answer device vectors for bring-up, and a
  line-anchored patch map (docs/AEVUM_PFA21_PATCH_MAP.md).
- Still required (per the bundle's own warning): layout integration, exact
  carry/coefficient bounds, word-exact differential tests, error injection,
  and real benchmarks. The 38.95 bpw figure is a coarse public screen only.

Route A (gpuowl FP64 composite middle) and Route B are independent; B has more
prior art but a different codebase. Evaluate B first — less new kernel math.
