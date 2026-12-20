# Classical Dynamics of Particles and Systems

A LaTeX transcription of Thornton & Marion, *Classical Dynamics of Particles and Systems*, 5th edition. The structure follows [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity).

Compile with:

```
tectonic main.tex
```

## Structure

| File | Contents |
|---|---|
| `main.tex` | Preamble and macros, front cover, title page, dedication, table of contents; inputs the preface, each chapter, the appendixes and the back matter |
| `preface.tex` | Preface (book pp. v–ix; scanned out of order as PDF pp. 5, 12, 6, 13, 7) |
| `chapter1.tex` | Chapter 1: Matrices, Vectors, and Vector Calculus (book pp. 1–47, original PDF pp. 17–63) |
| `chapter2.tex` | Chapter 2: Newtonian Mechanics—Single Particle (book pp. 48–98, original PDF pp. 64–114) |
| `chapter3.tex` | Chapter 3: Oscillations (book pp. 99–143, original PDF pp. 115–159) |
| `chapter4.tex` | Chapter 4: Nonlinear Oscillations and Chaos (book pp. 144–181, original PDF pp. 160–197) |
| `chapter5.tex` | Chapter 5: Gravitation (book pp. 182–206, original PDF pp. 198–222) |
| `chapter6.tex` | Chapter 6: Some Methods in the Calculus of Variations (book pp. 207–227, original PDF pp. 223–243) |
| `chapter7.tex` | Chapter 7: Hamilton's Principle—Lagrangian and Hamiltonian Dynamics (book pp. 228–286, original PDF pp. 244–302) |
| `chapter8.tex` | Chapter 8: Central-Force Motion (book pp. 287–327, original PDF pp. 303–343) |
| `chapter9.tex` | Chapter 9: Dynamics of a System of Particles (book pp. 328–386, original PDF pp. 344–402) |
| `chapter10.tex` | Chapter 10: Motion in a Noninertial Reference Frame (book pp. 387–410, original PDF pp. 403–426) |
| `chapter11.tex` | Chapter 11: Dynamics of Rigid Bodies (book pp. 411–467, original PDF pp. 427–483) |
| `chapter12.tex` | Chapter 12: Coupled Oscillations (book pp. 468–511, original PDF pp. 484–527) |
| `chapter13.tex` | Chapter 13: Continuous Systems; Waves (book pp. 512–545, original PDF pp. 528–561) |
| `chapter14.tex` | Chapter 14: Special Theory of Relativity (book pp. 546–588, original PDF pp. 562–604) |
| `appendixA.tex` to `appendixH.tex` | Appendixes A–H (book pp. 589–625, original PDF pp. 605–641): A Taylor's Theorem, B Elliptic Integrals, C Ordinary Differential Equations of Second Order, D Useful Formulas, E Useful Integrals, F Differential Relations in Different Coordinate Systems, G A "Proof" of the Relation Σx²_μ = Σx′²_μ, H Numerical Solution for Example 2.7 |
| `references.tex` | Selected References (book pp. 626–627, original PDF pp. 642–643) |
| `bibliography.tex` | Bibliography, 93 entries from Ab65 to Wh53 (book pp. 628–632, original PDF pp. 644–648) |
| `answers.tex` | Answers to Even-Numbered Problems, Chapters 1–14 (book pp. 633–642, original PDF pp. 649–658) |
| `index.tex` | Index (book pp. 643–656, original PDF pp. 659–672). Every page number is a link to the start of that page of the text. |
| `biography.tex` | Empty: the book has no author biography |
| `figures/figC-NN.tex` | Every figure redrawn in TikZ. Each file holds only one `tikzpicture`. Figures with letters (2-A, 3-B, …) belong to the end-of-chapter problems. |
| `cover/` | Front and back covers (`front.pdf` / `back.pdf`, included as full pages) |

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the original edition begins. The comment `% Source PDF NNN` beside it gives the page number in the scanned PDF.
- **Equation numbers:** given explicitly with `\tag{1.2a}`, so they match the book exactly, including the letter suffixes. Boxed equations use `\boxed`.
- **Vectors:** `\vect{A}` (bold).
- **Bold Greek:** `\bvec{\lambda}`.
- **Matrices:** `\mat{A}` (bold sans-serif, as in the book).
- **Figures:** `\figcaption{1-2}{…}` gives the book's own number, e.g. "Figure 1-2".
- **Examples:** `\begin{example}{1.4} … \solution … \end{example}`.
- **Problems:** `\problems` opens the list, then `\problem{1-1}` for each problem.
- **Transcription notes:** footnotes marked † (`\ednote`).

## Transcription notes

The text keeps the book's printed readings. The following apparent misprints are kept as printed, each with a † note on its page:

| Location | As printed | Note |
|---|---|---|
| Eq. 1.39 | (μλ^t) = (μλ)^{-1} | The derivation implies (μλ)^t |
| Example 1.8 | ė_r = −φ̇ e_φ | The components give +φ̇ e_φ |
| Figure 1-18 caption | ω = v × r | Eq. 1.105 has v = ω × r |
| Eq. 2.35 | g²t²/4 | Should be g²t⁴/4 |
| Example 2.6 numerical line | g in m/s | Should be m/s² |
| Eq. 2.67 | m₂ẍ | Missing the subscript 2 on ẍ |
| Eq. 2.95 | p = ∂U/∂t | The "p" is a stray character |
| Example 2.12 | x² = … | x₂ is meant |
| Problem 2-41 | "throwing he ball" | For "the ball" |
| Example 3.5 | V_R = LI = L dq/dt | The voltage across the resistor is RI |
| Example 4.2 | "a few values of α_n" | δ_n is presumably meant |
| Example 5.2 | GMm/r² = mv²/R | R² is evidently meant |
| Section 5.4 | "using Equation 4.2" | The law used is Equation 5.1 |
| Section 7.10 | "Equations 7.173 and 1.174" | 1.174 should be 7.174 |
| Eq. 7.212 | r·∇U = dU/dr | The middle term should be r dU/dr |
| Problem 7-30 | ∂g/dt; q̇_j = [q_i, H] | ∂g/∂t; subscripts do not match |
| Example 8.3 | θ̇ = 1/μr² | The numerator should be l (Eq. 8.10) |
| Figure 8-16 caption | "Example 8.7" | The figure illustrates Example 8.6 |
| Eq. 8.99 | l² sin α/m²ρ³ | The preceding line gives sin²α |
| Section 9.11 | "total mass of the space ship in m" | "in" should be "is" |
| Example 10.4 | (1/2)r² dθ/dt = 1/2m | The numerator should be l |
| p. 440 (before Eq. 11.89) | I_m − I*_m | I_m = I*_m is meant |
| Section 12.2 (p. 470) | −κx₁—κ₁₂(x₁ − x₂) | The dash is a minus sign |
| Section 12.2 (p. 471) | w = ω₁, w = ω₂ | w is printed for ω |
| Example 12.7 | "the v_r vanish" | ν_r is meant |
| Problem 12-27 | "osillations" | Sic |
| Eqs. 13.50, 13.52 | first term under the root not squared | (s²π²τ/ρb² − ω²)² is meant |
| Section 13.7 | "time-dependent form" (of Eq. 13.74) | Time-independent is presumably meant |
| Example A.3 | (1 − t² + t³ − …) | The −t term is missing |
| Eq. A.18 | −(x − 1) | Term-by-term integration gives +(x − 1) |
| Example B.1 | √(1 − k sin²θ) | k² is meant |
| Appendix C | "direction substitution" | "direct substitution" |
| Eq. C.6 | yⁿ = r²e^{rx} | y″ is meant |
| Eq. D.43 | Im z = −½(z − z*) | The factor should be −i/2 |
| Eq. F.18 | bold r in ∂/∂r; "+" between factors | Plain r; the factors multiply |
| Appendix H worksheet | side comments one line low | Kept where printed |

## Not reproduced

- The printed table of contents (LaTeX generates its own from the headings) and the copyright page.

## Verification

- Original page anchors run continuously from book page 1 to 656, plus v–ix for the preface; all 1,891 index links resolve to one of them. The scan binds two pages of Appendix A in reverse order (PDF p. 607 is book p. 592, PDF p. 608 is book p. 591); the transcription follows the book's order.
- **Chapter 1:** equations 1.1–1.131 (156 numbered displays, with no gaps or duplicates); Examples 1.1–1.8; Figures 1-1 to 1-24; Problems 1-1 to 1-41.
- **Chapter 2:** equations 2.1–2.110 (114 numbered displays); Examples 2.1–2.13; Figures 2-1 to 2-16 and 2-A to 2-C; Problems 2-1 to 2-55.
- **Chapter 3:** equations 3.1–3.122 (the book prints 3.43 a second time in Example 3.3; kept as printed); Examples 3.1–3.7; Figures 3-1 to 3-26 and 3-A to 3-C; Table 3-1; Problems 3-1 to 3-45.
- **Chapter 4:** equations 4.1–4.52 (with 4.40a–e); Examples 4.1–4.3; Figures 4-1 to 4-26; Problems 4-1 to 4-26.
- **Chapter 5:** equations 5.1–5.55 (with 5.54a, b); Examples 5.1–5.5; Figures 5-1 to 5-13; Problems 5-1 to 5-21. Figures 5-11 and 5-13 are photographs in the book and are drawn here as shaded globes.
- **Chapter 6:** equations 6.1–6.93 (6.69 and 6.70 share one frame, as printed); Examples 6.1–6.6; Figures 6-1 to 6-9 and 6-A; Problems 6-1 to 6-18.
- **Chapter 7:** equations 7.1–7.213; Examples 7.1–7.14; Figures 7-1 to 7-12 and 7-A to 7-D; Table 7-1; Problems 7-1 to 7-41.
- **Chapter 8:** equations 8.1–8.101; Examples 8.1–8.7; Figures 8-1 to 8-16; Tables 8-1 and 8-2; Problems 8-1 to 8-47. The orbit figures (8-8 to 8-10, 8-12) are drawn from the conic equations; the ICE trajectory in Figure 8-15 is a simplified sketch.
- **Chapter 9:** equations 9.1–9.168 (the book prints 9.1 a second time on p. 332; kept as printed); Examples 9.1–9.13; Figures 9-1 to 9-25 and 9-A to 9-H; Problems 9-1 to 9-67.
- **Chapter 10:** equations 10.1–10.50; Examples 10.1–10.5; Figures 10-1 to 10-11; Problems 10-1 to 10-22. The hockey-puck paths in Figure 10-4 are computed from Example 10.2's own setup.
- **Chapter 11:** equations 11.1–11.185 (11.6a and 11.6b share one frame, as printed); Examples 11.1–11.12; Figures 11-1 to 11-17; Problems 11-1 to 11-34. The inertia tensor is set in bold sans-serif as `\{\mat{I}\}`, matching the book.
- **Chapter 12:** equations 12.1–12.167 (12.122, 12.123 and 12.125–12.127 carry the book's asterisk); Examples 12.1–12.7; Figures 12-1 to 12-11 and 12-A to 12-E; Tables 12-1 and 12-2; Problems 12-1 to 12-28.
- **Chapter 13:** equations 13.1–13.117 (13.82a and 13.82b share one frame); Examples 13.1–13.3; Figures 13-1 to 13-6; Problems 13-1 to 13-22.
- **Chapter 14:** equations 14.1–14.131; Examples 14.1–14.11; Figures 14-1 to 14-10; Problems 14-1 to 14-42. Four-vectors are set in openface capitals (`\mathbb{X}`), as in the book. Figure 14-3 (a computer-rendered photograph in the book) is a schematic.
- **Appendixes:** A (A.1–A.18, Examples A.1–A.5, Problems A-1 to A-6), B (B.1–B.11, Examples B.1–B.3, Problems B-1 to B-3), C (C.1–C.58, Examples C.1–C.5, Figure C-1, Table C-1, Problems C-1 to C-3), D (D.1–D.62, Problems D-1 to D-7), E (E.1–E.27b), F (F.1–F.20, Figures F-1 to F-4), G (G.1a–G.5), H (MathCad worksheet with Figures 2-8 and 2-9 recomputed from its formulas; the k₄ and k₅ peaks come out somewhat higher than in the printed plot).
- **Figures:** all 253 figures were compiled one by one at the book's text width and compared with the scan on a measured coordinate grid. Points that lie on lines, grid nodes or curves in the book were placed at exact computed coordinates (e.g. the rotated masses in Figure 1-1b), proportions and angles were re-measured, and overlapping labels were moved. Every figure fits within the text width without Overfull boxes. Where the book's own drawing is not geometrically consistent (e.g. Figures 2-9, 3-26, 8-8, 10-10, 11-16, F-4) the drawing was followed and a comment in the figure file says so. A few remain schematic: the photographs and halftone images (Figures 5-11, 5-13, 14-3), the person in Figure 9-7, and the densest numerical plots (Figures 4-19, 4-23, 8-15).
- Some curves are computed from the book's own equations rather than traced, e.g. the van der Pol limit cycles (Figs. 4-7, 4-8), the driven-pendulum runs and Poincaré sections (Fig. 4-19), and the logistic-map figures (Figs. 4-21 to 4-25). These match the printed figures in shape but not point for point. Figures 4-26 and 3-25 are hand-fitted sketches.
- The book compiles to 561 pages (about 3 minutes with tectonic) with no errors or overfull boxes; the only warning is one slightly loose line in Problem 2-46 (underfull, badness 1184).
- The text has been checked page by page against the scan, but it has not been fully proofread line by line. Small subscripts and primes may still contain misreadings.
