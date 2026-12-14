# AI Fluency in Quality Assurance (2025–2026) — Interactive Synthesis

An interactive, single-page research synthesis exploring how Quality Assurance organizations move beyond shallow AI test generation to engineered verification across **Delegation, Description, Discernment, and Diligence (the 4D QA Operating Model)**.

## Interactive Modules

1. **The Verification Bottleneck Dashboard**
   - Multi-lens empirical chart comparing enterprise adoption vs. scaling gaps (World Quality Report, Qodo), AI vs. human PR defect density (CodeRabbit, Veracode, GitClear), and perception-vs-reality speed gaps (METR RCT, AISA).
   - UI flake root-cause distribution (QA Wolf) paired with an interactive **Statistical "Rule of Three" Flake Verifier** (`n ≈ 3 / p`).
2. **The 4D QA Operating Model & Interaction Modes**
   - Interactive explorer mapping Dakan & Feller's **4D Framework** (*Ask / Say / Check / Sign* and *Discover / Direct / Diagnose / Defend*) alongside ISTQB **CT-GenAI** and **CT-AI v2.0**.
   - Supervision and blast-radius controls across **Automation**, **Augmentation**, and **Bounded Agency**.
3. **Empirical Benchmarks & False-Pass Laboratory**
   - Interactive **SOMPO Digital Lab** benchmark comparing Thin vs. Detailed Specifications and Stryker mutation loops across bug-catch rate, cost, and runtime.
   - Context grounding & execution-loop benchmarks (Qodo, Cornell APITestGenie) and **Meta's ACH → JiTTests** evolution.
   - **QA Golden Rule Simulator**: Inject production bugs to observe how shallow AI assertions produce false passes while outcome-based tests catch regressions.
4. **Hyperscale Production Case Studies & Tool Governance**
   - Filterable architecture explorer covering **Uber** (OpenRewrite, DragonCrawl), **Airbnb** (Enzyme→RTL, `@generateMock`, PII de-identification), **Stripe** (Minions), **Meta** (ACH & JiTTests), **Monzo Bank**, and **Nubank**.
   - Governance and blind-spot matrix for self-healing UI tools (**mabl**, **Testim**, **Tosca/Katalon/Healenium**, **Playwright 1.56 Healer Agent**, and **ZeuZ**).
5. **Governance Failures, Regulated QA & Maturity Roadmap**
   - Post-mortem controls for data leaks, agentic blast radius, and chatbot liability.
   - Executable compliance guides for **ISO 26262**, **FDA CSA (Feb 2026)**, **EU AI Act**, and PR disclosure contracts, plus an interactive **4D Team Readiness Diagnostic**.

## Deploying to GitHub Pages

This project is a zero-build static web application (`index.html`) that loads Tailwind CSS and Chart.js via CDN, so it runs directly from any GitHub repository or subpath (`https://<username>.github.io/<repo-name>/`).

### Option A: Deploy Directly from a Branch (Fastest)
1. Create a new GitHub repository and push `index.html` and `README.md` to the `main` branch.
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **Deploy from a branch**.
4. Choose `main` and `/ (root)`, then click **Save**.
5. Your site will be live at `https://<username>.github.io/<repo-name>/` within ~1 minute.

### Option B: Deploy via GitHub Actions
1. Include the included `.github/workflows/pages.yml` file in your repository.
2. Go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Every push to `main` will automatically build and publish the updated page.