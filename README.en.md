# Heterogeneous-agent New Keynesian (HANK) macro models: monetary transmission under household income and wealth heterogeneity

- Date: 2026-12-06 17:09 (Asia/Shanghai)
- Field: Economics
- Status: Open — formal statement, NOT proved

## Background

Modern macroeconomics has long analyzed monetary transmission using representative-agent New Keynesian (RANK) models, where interest-rate changes affect aggregate consumption mainly through household intertemporal substitution. Over the past two decades, Heterogeneous Agent New Keynesian (HANK) models — combining the incomplete-markets literature (Bewley, Huggett, Aiyagari tradition) with New Keynesian price rigidity — have become a mainstream direction. Their starting point is the strong dispersion of the wealth distribution and the marginal propensity to consume (MPC) distribution documented in micro data.

Key lineage and milestones:

- Aiyagari (1994), Uninsured Idiosyncratic Risk and Aggregate Saving, Quarterly Journal of Economics 109: 659–684, sets up an incomplete-markets saving model with uninsurable idiosyncratic income risk and borrowing constraints.
- Krusell and Smith (1998), Income and Wealth Heterogeneity in the Macroeconomy, Journal of Political Economy 106(5): 867–896, introduce uninsurable idiosyncratic risk and aggregate productivity shocks into a growth model, and examine how income and wealth heterogeneity affect aggregate dynamics.
- Kaplan, Moll, and Violante (2018), Monetary Policy According to HANK, American Economic Review 108(3): 697–743, DOI 10.1257/aer.20160042. The quantitative HANK model includes uninsurable idiosyncratic income shocks and multiple assets with different degrees of liquidity and returns. Once matched to empirical wealth and MPC distributions, the indirect effects of an unexpected interest-rate cut — operating through a general-equilibrium rise in labor demand, income and employment — far outweigh direct effects such as intertemporal substitution. Because Ricardian equivalence fails, the fiscal reaction to monetary expansion is a key determinant of the overall size of the macroeconomic response.

This direction is viewed as high-impact because it directly links monetary policy, fiscal transfers, inequality and aggregate demand fluctuations, and provides a quantitative framework for assessing redistribution channels and the distributional effects of shocks.

## Proposition

Plain statement: in a HANK economy where households face uninsurable income risk and hold liquidity-tiered assets, characterize the relative contributions of the direct intertemporal-substitution channel and the indirect general-equilibrium channel (income, employment, profits) in the transmission of a monetary interest-rate shock to aggregate consumption; and identify under which fiscal rules and parameterizations the representative-agent (RANK) and HANK impulse responses are approximately equivalent.

The following formal objects are open-goal placeholders only, not proved results:

- Household state space: individual assets (liquid asset b, illiquid asset k) and idiosyncratic income state s.
- Wealth and MPC distribution: generated endogenously by the uninsurable income process and borrowing constraints.
- Decomposition of the aggregate consumption response to an interest-rate shock:

  ΔC(r) ≈ ΔC_direct(r) + ΔC_indirect(ΔY, Δw, Δπ)

  where ΔC_direct is the direct channel such as intertemporal substitution, and ΔC_indirect is the indirect channel working through general-equilibrium changes in income, wages and profits.

Open questions: under calibrations matched to micro wealth and MPC distributions, how large is the indirect channel relative to the direct substitution channel; and over which fiscal rules and parameter ranges does RANK–HANK equivalence hold or break down.

## Expected Contribution

- Theoretically: clarify the channel structure of monetary transmission in an environment with heterogeneous households, and the conditions under which a representative-agent approximation works or distorts.
- Policy: provide quantitative evidence for assessing how interest-rate policy, fiscal transfers and redistribution measures affect consumption across wealth and income groups differently.
- Methodologically: advance the integration of incomplete-markets models with the New Keynesian framework in solving, calibrating and matching micro data.

## Limits and Risks

- Quantitative conclusions depend strongly on model specification, the calibration of income and wealth risk processes, and the modeling of asset liquidity; the relative size of channels can shift across calibrations.
- Identifying monetary shocks and the indirect general-equilibrium channel from observed data is itself difficult, and there remains a gap between models and evidence.
- HANK models are computationally heavy; solving and running robustness checks are more demanding than for representative-agent models.
- Theoretical conclusions on RANK–HANK equivalence are contested: some studies find weak equivalence under specific conditions, while others emphasize structural differences in transmission. This repository does not present either conclusion as settled.
- This is an economics modeling direction; it contains no theorem proof that can be compiled and verified in Lean 4. Topic.lean is a formal-statement placeholder only.

## References

1. Kaplan, Moll, Violante (2018), Monetary Policy According to HANK, American Economic Review 108(3): 697–743, DOI 10.1257/aer.20160042: https://www.aeaweb.org/articles?id=10.1257/aer.20160042
2. Author-manuscript PDF of the same paper (Greg Kaplan homepage): https://gregkaplan.uchicago.edu/s/kaplan_moll_violante_2018_aer.pdf
3. Krusell, Smith (1998), Income and Wealth Heterogeneity in the Macroeconomy, Journal of Political Economy 106(5): 867–896: https://www.journals.uchicago.edu/doi/10.1086/250034
4. MIT OpenCourseWare reading list (includes Aiyagari 1994, Quarterly Journal of Economics 109: 659–684): https://www.ocw.mit.edu/courses/14-462-advanced-macroeconomics-ii-spring-2004/pages/readings/
5. Violante, Microeconomic Heterogeneity and Macroeconomic Shocks (JEP survey): http://violante.mycpanel.princeton.edu/Workingpapers/microhetmacroshocks_jep_rev_GV_v12.pdf

## Repository Structure

- README.md: this Chinese summary.
- README.en.md: English summary aligned section by section with the Chinese one.
- Topic.lean: Lean 4 open-proposition stub in namespace NobelDaily; candidateStatement and the candidate theorem are placeholders, and sorry marks an open goal.
- lakefile.toml: Lake project configuration; defaultTargets and lean_lib are named NobelDaily.
- lean-toolchain: toolchain leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores /.lake, *.olean, *.ilean, lake-manifest.json, /.lakebuild.
- CHANGELOG.md: version changelog (0.1.0 initial entry, bilingual).

## License

The code and documentation in this repository are released under the Apache-2.0 license.

## Honesty Boundary

- Candidate selection is a judgment based on public research heat, influence and existing milestone literature. It does not predict a Nobel Prize outcome, and this repository does not claim original research results.
- The cloud runtime does not have the Lean toolchain or Mathlib cache installed; lake build is not guaranteed to pass. The sorry in Topic.lean does not represent a completed proof.
- This repository does not store, upload or commit any credentials, tokens or passwords.
