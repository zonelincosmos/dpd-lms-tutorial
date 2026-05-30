# DPD Complex LMS / Newton / LS Tutorial

A self-contained HTML tutorial that walks readers from elementary calculus to
the algorithms used in Direct Digital Pre-Distortion (DPD) for RF power
amplifiers:

- Derivatives, partial derivatives, and gradient descent (from scratch).
- Real-valued LMS, complex-valued LMS, Newton's method, least squares.
- Why complex LMS contains a conjugate (complete 7-step derivation).
- Why solving GMP via LS is equivalent to a single Newton step.
- LS vs LMS: the disambiguation that the names invite.
- GMP in practice: where pure LMS struggles, where NLMS and RLS fit in.
- A theory-to-code mapping for a typical B-spline GMP DPD ILC implementation.
- Practical guidance: gain normalization, time/phase alignment, step size,
  the two independent dimensions (Direct vs Indirect, LMS vs LS), and the
  industry-standard two-stage strategy (indirect warm-up + direct fine-tuning).

## Live page

Once GitHub Pages is enabled for this repository, the tutorial is served at:

    https://<username>.github.io/dpd-lms-tutorial/

## Local viewing

Open `index.html` in any modern browser. The page is fully self-contained;
all equations are rendered by MathJax via CDN.

## License

Released under the [MIT License](LICENSE).
