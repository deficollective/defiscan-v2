# DeFiScan v2: Counterparty Risk, Formal Verification and Privacy

**Draft v2.0 for public review, 22 December 2026.** Licensed under [CC BY 4.0](LICENSE).

📄 **[Read the paper (PDF)](defiscan-v2.pdf)**

The paper defines how DeFiScan v2 scores a protocol: seven axes from 0 to 100, three risk bands, an optional stage derived from the scores, and the events that keep scores current. It defines the method and grades no protocol.

| Condition | Axes |
| --- | --- |
| Nobody can quietly change the rules | Admin Control, Dependencies, Access, Verifiability, Governance |
| The rules do what they claim | Formal Verification |
| Using the protocol reveals no more than it says | Privacy, and the frontend privacy multiplier of Access |

**Authors:** [Catalin George Tisca](https://tiscacatalin.com), [Stengarl](https://stengarl.eth.limo), Marc Vlad

## Give feedback

This is a public draft and the constants are provisional. Open an issue or a pull request against this directory; quote the section number (for example §5.3) so we can find the passage. Comments on the open questions below are especially welcome.

## Open questions

1. **Constants.** The weights and thresholds were chosen by reasoning about cases, not fitted to data (§10). Which of them look wrong once applied to protocols you know?
2. **Access and Verifiability ahead of the engine.** The Access base (20/50/80, plus 20 for self-hosting instructions) and the bug-bounty steps ($15k/$35k/$75k) in this draft change the rules the scoring engine (`v2-radar-6`) currently uses. The engine will follow once the draft settles.
3. **Formal Verification and Stage 1.** Formal Verification is required for Stage 2 only (§8), while AI changes how proofs are written and checked. When, and at what level, should it become a Stage 1 requirement?
4. **Signatures on proofs.** A Formal Verification score needs a signature from a person, firm or pseudonym with prior public work (§6). Is this the right gate, and what should count as prior public work?
5. **Anonymity-set size.** It is displayed from ETHBEAT but does not enter the score (§10). We intend it to gate Stage 2 once there is a threshold or an ETHBEAT rating to gate on. What threshold would you use?
6. **Undocumented defaults.** Unknown source coverage counts as 80 %, unknown codebase size as 5 points, and undocumented governance as the worst case (§10). Are these the right defaults?
7. **Length.** The body currently runs about half a page past 9 pages. Suggestions for cuts are welcome.

## How to cite

> Tisca, C. G., Stengarl, & Vlad, M. (2026). *DeFiScan v2: Counterparty Risk, Formal Verification and Privacy.* Draft v2.0 for public review, 22 December 2026. https://defiscan.info

```bibtex
@techreport{defiscan2026v2,
  title       = {DeFiScan v2: Counterparty Risk, Formal Verification and Privacy},
  author      = {Tisca, Catalin George and Stengarl and Vlad, Marc},
  year        = {2026},
  month       = dec,
  institution = {DeFi Collective},
  type        = {Draft v2.0 for public review},
  url         = {https://defiscan.info}
}
```

## Building

The paper builds with [Tectonic](https://tectonic-typesetting.github.io) (or `pdflatex` as a fallback):

```sh
make        # writes defiscan-v2.pdf
make clean  # removes auxiliary files
```

## Layout

- `main.tex`: entry point
- `preamble.tex` and `preamble/`: packages, title and metadata, table spacing, macros
- `sections/`: one file per section, plus `references.tex`, the numbered reference list
- `tables/`: one file per table, loaded from the section that uses it
