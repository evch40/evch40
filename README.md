![Evyavan Choudhary · Electrical Engineering · Georgia Institute of Technology. An alternating nine-cycle with the exceptional vertex in gold.](nine-cycle.svg)

I’m an electrical engineering undergraduate at Georgia Tech. I study how much information can be transmitted, reconstructed, or inferred when a system has limited bandwidth, precision, or access to measurements. My work combines mathematical proofs, computer-assisted verification, and circuit models.

**[Math-Research](https://github.com/evch40/Math-Research)** · [Selected papers](#selected-papers) · [Circuits and devices](#circuits-and-devices) · [Mathematical results](#mathematical-results) · [Formal proofs](#formal-proofs-and-collaborative-work)

## Selected papers

### When Does Sperner Capacity Exceed Two?

*Submitted to IEEE Transactions on Information Theory*

I proved that a finite nonempty loopless directed graph has nonlogarithmic Sperner capacity greater than two **if and only if it contains an alternating odd cycle**. This answers a question of Csonka and Simonyi for every odd length and gives a linear-time decision algorithm.

The nine-cycle in the banner illustrates the construction. Every vertex except the gold one is a source or a sink. On this graph, eight coordinates suffice for **257 ordered codewords**, one more than the binary count of 256.

[Proof and construction](https://github.com/evch40/Math-Research/tree/main/alternating-cycles) · [Lean formalization](https://github.com/evch40/Math-Research/tree/main/alternating-cycles/Lean) · [Certificate checker](https://github.com/evch40/Math-Research/blob/main/alternating-cycles/verify.py) · [Original nine-cycle result](https://github.com/evch40/Math-Research/tree/main/sperner-nine)

### Real Zeros of Rotated Wave Functions Characterize Non-Gaussian Pure States

*Submitted to Physical Review Letters*

For a pure state of one optical mode with finite mean photon number, I proved that **non-Gaussianity is equivalent to a zero in some quadrature probability density**. I also showed why counting real-axis crossings can misidentify stellar rank. States of ranks two and four can each produce eight crossings per rotation, even with widely separated roots. At sufficiently large quadrature outcomes, phase winding recovers the finite rank exactly.

[Manuscript](https://github.com/evch40/real-zeros-rotated-wave-functions/blob/main/paper/RealZerosPRL.pdf) · [Supplement](https://github.com/evch40/real-zeros-rotated-wave-functions/blob/main/paper/Supplement.pdf) · [Verification](https://github.com/evch40/real-zeros-rotated-wave-functions) · [Original analysis](https://github.com/evch40/Math-Research/tree/main/real-zeros)

### Fundamental Limits of Input Dithering in First-Order Sigma–Delta Modulation

*Research manuscript*

Two dither sources with identical voltage distributions can produce different error rates. For a fixed linear reconstruction filter and exact subtraction, I derived matching worst-case bounds for every interval between independent draws. Holding each draw for a number of samples proportional to the reciprocal of the normalized voltage swing attains the optimal error rate. With uncertain gain, refreshing the dither also relaxes the calibration precision needed to retain that rate.

[Reproduce the experiments](https://github.com/evch40/sigma-delta-dithering) · [Numerical results](https://github.com/evch40/sigma-delta-dithering/tree/main/reference) · [Earlier periodic-input analysis](https://github.com/evch40/Math-Research/tree/main/periodic-sigma-delta)

## Circuits and devices

These studies give design bounds under explicit mathematical models. The numerical examples use simulations or published benchmarks.

| Research problem | Main finding |
| :--- | :--- |
| [Chiplet interconnect repair](https://github.com/evch40/Math-Research/blob/main/chiplet-repair/ChipletRepair.pdf) | To tolerate t square failures of side k in a rectangular pad array, an interleaved design needs only t × k² spares and t alternatives per signal. Both counts are optimal for known faults and one-hop switching when t disjoint squares fit. |
| [Repeated wafer probing](https://github.com/evch40/Math-Research/tree/main/repeated-wafer-probing) | On a 31 × 31 wafer model, alternating two optimal probe charts reduces the worst two-pass contact count from four to three without additional touchdowns. |
| [Fault localization in resistive meshes](https://github.com/evch40/Math-Research/tree/main/resistive-mesh) | One perimeter current pattern and three weighted voltage measurements locate a single damaged bond of unknown severity in an ideal square grid. |
| [Thermal sensing in stacked chips](https://github.com/evch40/Math-Research/tree/main/stacked-chip-thermal) | In a three-tier diffusion model, embedded thermometers avoid a logarithmic error penalty that persists with regional power meters as sensor pitch shrinks. |
| [Power distribution networks](https://github.com/evch40/Math-Research/tree/main/pdn-impedance-qualification) | In a PCB simulation, I found a violation of a 50 mΩ impedance limit between sampled frequencies and developed a procedure to certify the entire band. |
| [Robust Bode–Fano matching](https://github.com/evch40/Math-Research/blob/main/robust-bode-fano/RobustFano.pdf) | For uncertain parallel RC loads, I derived the first-order reduction in achievable return loss from using one fixed matching network across the entire tolerance set. |

## Mathematical results

### Information theory and networks

- **[Kneser graphs and symmetric shifts](https://github.com/evch40/Math-Research/tree/main/kneser-shifts).** I proved that KG(n, k) maps to a symmetric shift graph exactly when n ≤ 2k + 1. In particular, every orientation of a four-chromatic Kneser graph contains an alternating odd cycle.
- **[Network reliability](https://github.com/evch40/Math-Research/tree/main/corank-six-reliability).** Suppose links survive independently with the same probability between zero and one. With six links beyond a spanning tree, every optimal network is a balanced weak subdivision of the Petersen graph. With [seven redundant links](https://github.com/evch40/Math-Research/tree/main/corank-seven-reliability), exactly 100 edge budgets admit a design that is optimal for every common edge-survival probability.
- **[Greedy resistance minimization](https://github.com/evch40/Math-Research/tree/main/kirchhoff).** For minimizing total effective resistance, the worst-case ratio of greedy to optimal cost grows as the fourth root of the number of vertices for two links and as the square root for every fixed budget of at least three.
- **[Multichannel conflict-avoiding codes](https://github.com/evch40/Math-Research/tree/main/multichannel-codes).** I proved the upper bound in Wong et al.’s asymptotic capacity conjecture for every fixed channel count from two through the code weight. Matching constructions cover, in particular, weights up to twice the channel count in this range.

### Signal reconstruction and quantum measurement

- **[One-bit quantization](https://github.com/evch40/Math-Research/tree/main/periodic-sigma-delta).** In an ideal first-order sigma–delta loop, a fixed biased sinusoid gives a mean-square error exponent of 8/3, contradicting a proposed near-cubic rate for every periodic input.
- **[Spectrogram inversion](https://github.com/evch40/Math-Research/tree/main/spectrogram).** One fixed window and increasingly fine intensity measurements recover every square-integrable complex signal up to global phase in the limit, in any dimension.
- **[Hermite windows and Landau levels](https://github.com/evch40/Math-Research/tree/main/hermite-windows).** Every nonzero square-integrable signal on the line has a short-time Fourier zero for each positive-index Hermite window. Equivalently, every square-integrable eigenfunction in a higher planar Landau level has a zero.
- **[Limits of homodyne tomography](https://github.com/evch40/Math-Research/tree/main/finite-energy-pauli).** For any finite set of angles, I constructed orthogonal pure states with smooth, rapidly decaying wave functions that give identical distributions at every selected angle.
- **[Binary witnesses of non-Gaussianity](https://github.com/evch40/Math-Research/tree/main/two-bins).** Two conjugate settings chosen for the target state, each returning one bit per joint outcome, suffice to separate any finite-energy non-Gaussian pure state of finitely many modes from all Gaussian mixtures.

## Formal proofs and collaborative work

**[Universal binary test patterns](https://github.com/evch40/Universal-binary-test-pattern-generation)** · [Lean proof](https://github.com/evch40/Universal-binary-test-pattern-generation/blob/main/Main.lean)  
One infinite stream contains every n-bit word within its first 2<sup>n+1</sup> bits, simultaneously for every positive n. The construction lets a single test sequence exercise registers of different widths.

**[Erdős Problem 949](https://github.com/evch40/erdos-949-rational-traces)** · [Companion Lean theorem](https://github.com/evch40/dyadic-directions-lean)  
In a forcing extension with a singular continuum, I characterized which finite patterns occur in continuum many translates inside a particular sum-free set. The criterion uses the rational convex hull and distinguishes this construction from Neroli’s dyadic example.

**[Carry-free factorial sums · OEIS A279732](https://github.com/evch40/OEIS-A279732)** · [Lean proof](https://github.com/evch40/OEIS-A279732/blob/main/proofs/oeis-a279732.R1.H2.R1.H2.lean)  
I supplied the final forcing argument in a collaborative proof that the greedy carry-free sum in factorial base lands one below a factorial infinitely often.

**[Erdős Problem 609](https://github.com/evch40/Math-Research/tree/main/erdos-609)**  
I gave a structural proof of the previously established four-color value f(4) = 7, avoiding the use of SAT certificates.

<details>
<summary><strong>Further projects and open questions</strong></summary>

- [Self-consistent skylines](https://github.com/evch40/OEIS-A401614-Skyline) — linear growth bounds and a restricted shortening theorem.
- [Prime implicants of Boolean functions](https://github.com/evch40/A109385-Prime-Implicant-Conjecture) — formal reductions of the symmetry conjecture.
- [Fibonacci numbers in Pascal’s triangle](https://github.com/evch40/A399743) — a reduction to 39 free digits for row 189.

</details>

---

[**Explore the full Math-Research archive**](https://github.com/evch40/Math-Research)

*GPT-6.3 Astra, GPT-6.2 Astra, and Codex assisted with research, verification, and writing across these projects.*
