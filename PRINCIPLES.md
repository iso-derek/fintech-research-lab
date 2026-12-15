# Principles

## Research integrity

- Every calculation has documented assumptions, a validation (a test, a known value or a benchmark) and stated limits.
- Real data comes first, but only where its terms allow. Data without clear redistribution rights is fetched locally into git-ignored folders and never committed. Only aggregate results are published.
- Synthetic data is always labelled as synthetic, in the interface, the exports and the documents.
- Results are kept apart from what they cannot show: in-sample vs out-of-sample, association vs causation, an illustrative parameter vs an estimated one.
- Findings that weaken earlier results get recorded and published too.
- Protected characteristics are never model inputs.
- I must be able to explain every method myself: the mathematics, the financial reasoning and the design choices. If I can't yet, the learning tracker records that as a gap.

## Architecture

- **Shared logic lives once.** Finance and statistics code sits in each repo's `src/` and is called by both the API and Streamlit. Neither interface reimplements a calculation.
- **React is the product interface** and gets every feature in full. **Streamlit is a lean research view:** it keeps its existing pages and shows new results as simple tables or charts.
- **Repositories stay independent.** Links between projects go through small shared definitions, such as scenario files and data loaders, not a monorepo or shared services.
- **Point-in-time correctness.** Data carries the time it became available, and studies use only what was knowable on their date.

## Scope discipline

- Three or four deep projects rather than many shallow ones.
- No feature without a clear purpose: it must answer a question, improve accuracy or make a finding easier to understand.
- ML only where it is the right tool. Most questions here are statistical or financial, not prediction problems.
- No more governance or deployment process before a project is deployed.
