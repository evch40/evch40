![Waveforms, circuit and alternating nine-cycle](./signals-chip-9559ecb8.png)

Hi, I'm Evyavan Choudhary. I study Electrical Engineering at the Georgia Institute of Technology.

[**Math-Research**](https://github.com/evch40/Math-Research)　·　[Networks](#networks-and-information-theory)　·　[Signal processing](#signal-processing)　·　[Microelectronics](#microelectronics-and-circuits)　·　[Quantum optics](#quantum-optics)　·　[Discrete mathematics](#discrete-mathematics)

## Networks and information theory

**[Optimal network reliability](https://github.com/evch40/Math-Research/tree/main/corank-six-reliability)**  
When links fail independently with a common probability strictly between zero and one, every optimal network with six links beyond a spanning tree is a balanced weak subdivision of the Petersen graph. With [seven extra links](https://github.com/evch40/Math-Research/tree/main/corank-seven-reliability), exactly 100 edge budgets admit a multigraph that is optimal at every such probability.

**[The cost of greedy network design](https://github.com/evch40/Math-Research/tree/main/kirchhoff)**  
For an *n*-vertex graph, the worst-case ratio of greedy to optimal total effective resistance grows as *n*<sup>1/4</sup> when adding two links. For every fixed budget of three or more links, it grows as √*n*.

**[Alternating odd cycles and Sperner capacity](https://github.com/evch40/Math-Research/tree/main/alternating-cycles)**  
A finite nonempty loopless digraph has nonlogarithmic Sperner capacity greater than two exactly when it contains an alternating odd cycle. The criterion gives a linear-time decision algorithm. The [nine-cycle construction](https://github.com/evch40/Math-Research/tree/main/alternating-cycles/Lean) yields 257 ordered codewords in eight coordinates.

**[Kneser graphs and symmetric shifts](https://github.com/evch40/Math-Research/tree/main/kneser-shifts)**  
The Kneser graph KG(*n*, *k*) admits a homomorphism to a symmetric shift graph exactly when *n* ≤ 2*k* + 1. Consequently, every orientation of a four-chromatic Kneser graph contains an alternating odd cycle.

**[Multichannel conflict-avoiding codes](https://github.com/evch40/Math-Research/tree/main/multichannel-codes)**  
I proved the upper bound in Wong et al.’s asymptotic capacity conjecture for every fixed channel count *M* and weight *w* ≥ *M* ≥ 2. Matching constructions cover the full range *M* ≤ *w* ≤ 2*M*.

## Signal processing

**[Spectrogram inversion in arbitrary dimension](https://github.com/evch40/Math-Research/tree/main/spectrogram)**  
A single fixed window suffices to recover every square-integrable complex signal up to global phase in the limit of increasingly fine measurement grids. Reconstruction from *K* intensity samples takes O(*K* log *K*) arithmetic operations in fixed dimension.

**[Zeros of Hermite spectrograms](https://github.com/evch40/Math-Research/tree/main/hermite-windows)**  
Every nonzero square-integrable signal on the line has a short-time Fourier transform zero for each Hermite window of positive index. Equivalently, every square-integrable eigenfunction in a higher planar Landau level vanishes somewhere.

**[Sampling at the quarter-grid jitter limit](https://github.com/evch40/Math-Research/blob/main/quarter-grid-oversampling/QuarterJitter.pdf)**  
For *d* consecutive Fourier modes and *m* samples displaced by at most a quarter interval, the worst inverse gain grows as 1 + log(*m*/(*m* − *d* + 1)). A fixed fraction of extra samples keeps the gain bounded.

**[Error rates in one-bit quantization](https://github.com/evch40/Math-Research/tree/main/periodic-sigma-delta)**  
A fixed biased sinusoid gives a mean-square error exponent of 8/3 in an ideal first-order sigma–delta loop, disproving a proposed near-cubic rate for all periodic inputs. Averaging over a range of constant offsets restores cubic decay under the stated hypotheses.

**[Optimal refresh intervals for input dither](https://github.com/evch40/sigma-delta-dithering)**  
For fixed linear reconstruction and exact subtraction, holding each independent draw for a number of samples proportional to the reciprocal of the normalized swing achieves the optimal worst-case error rate. With uncertain gain, regular refreshes also reduce the required calibration precision.

## Microelectronics and circuits

**[Chiplet interconnect repair](https://github.com/evch40/Math-Research/blob/main/chiplet-repair/ChipletRepair.pdf)**  
An interleaved design tolerates *t* square clusters of open connections of side *k* using *t* × *k*² spare pads and *t* alternatives per signal. Both counts are optimal for known faults and one-hop switching when the array accommodates *t* disjoint clusters.

**[Repeated wafer probing](https://github.com/evch40/Math-Research/tree/main/repeated-wafer-probing)**  
On a 31 × 31 wafer model, alternating two optimal probe charts reduces the maximum two-pass contact count from four to three without additional touchdowns. The exact minimum over *r* passes is ⌈3*r*/2⌉.

**[Boundary diagnosis of resistive meshes](https://github.com/evch40/Math-Research/tree/main/resistive-mesh)**  
One perimeter current pattern and three weighted voltage readings locate a single damaged bond of unknown severity in an ideal square mesh. Two patterns and twelve readings locate up to two faults that leave the mesh connected.

**[Thermal sensing in stacked chips](https://github.com/evch40/Math-Research/tree/main/stacked-chip-thermal)**  
In a three-tier heat-diffusion model, estimates of buried logic temperatures from regional power measurements incur a logarithmic error penalty at fine sensor pitch. Embedded thermometers avoid this penalty.

**[Robust Bode–Fano matching](https://github.com/evch40/Math-Research/blob/main/robust-bode-fano/RobustFano.pdf)**  
For a parallel RC load with uncertain conductance and capacitance, the tightest bound obtained by matching each load separately overestimates the return loss achievable with a single passive lossless network. I derived the first-order gap for small tolerances.

## Quantum optics

**[Indistinguishable states in homodyne tomography](https://github.com/evch40/Math-Research/tree/main/finite-energy-pauli)**  
For every finite collection of quadrature angles, there exist orthogonal pure states with identical probability distributions at every chosen angle. Both wave functions and all their derivatives decay faster than any inverse power.

**[Moment thresholds for quantum tomography](https://github.com/evch40/Math-Research/tree/main/rank-moments)**  
For a nondense set of directions whose closure has positive measure, the sharp moment order for distinguishing two states of rank at most *r* is 2*r* − 2. It rises to 2*r* − 1 when the competing state has unrestricted rank.

**[Real zeros of rotated wave functions](https://github.com/evch40/real-zeros-rotated-wave-functions)**  
A pure state of one optical mode with finite mean photon number is non-Gaussian exactly when some quadrature density has a real zero. For finite stellar rank, phase winding at sufficiently large quadrature outcomes determines the rank uniquely.

**[Two binary measurements of non-Gaussianity](https://github.com/evch40/Math-Research/tree/main/two-bins)**  
Two conjugate settings chosen for the target state, with one bit per joint outcome, suffice to distinguish any finite-energy non-Gaussian pure state of finitely many modes from all Gaussian mixtures. No fixed conjugate pair works for every target.

## Discrete mathematics

**[Universal binary test patterns](https://github.com/evch40/Universal-binary-test-pattern-generation)** · [Lean proof](https://github.com/evch40/Universal-binary-test-pattern-generation/blob/main/Main.lean)  
A single infinite binary sequence contains every *n*-bit word within its first 2<sup>n+1</sup> bits, simultaneously for all positive integers *n*.

**[Rational traces of sum-free sets · Erdős 949](https://github.com/evch40/erdos-949-rational-traces)** · [Companion theorem in Lean](https://github.com/evch40/dyadic-directions-lean)  
In a forcing extension with a singular continuum, I characterized the finite patterns that have continuum many translates in a particular sum-free set. The criterion uses the rational convex hull and distinguishes this construction from Neroli’s dyadic example.

**[Odd cycles in four-colorings · Erdős 609](https://github.com/evch40/Math-Research/tree/main/erdos-609)**  
I gave a structural proof of the known value *f*(4) = 7 using graph homomorphisms and local contractions in place of SAT certificates.

**[Carry-free factorial sums · OEIS A279732](https://github.com/evch40/OEIS-A279732)** · [Lean proof](https://github.com/evch40/OEIS-A279732/blob/main/proofs/oeis-a279732.R1.H2.R1.H2.lean)  
I contributed the final step in a collaborative proof that the greedy carry-free sum in factorial base falls one below a factorial infinitely often.

---

[Full research archive](https://github.com/evch40/Math-Research)　·　[Self-consistent skylines](https://github.com/evch40/OEIS-A401614-Skyline)　·　[Prime implicants](https://github.com/evch40/A109385-Prime-Implicant-Conjecture)　·　[Pascal’s triangle](https://github.com/evch40/A399743)

<sub>GPT-6.3 Astra, GPT-6.2 Astra, and Codex assisted with this research.</sub>
