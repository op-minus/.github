# The Op-Minus Initiative — Organization Profile Repository (`.github`)

> [!ABSTRACT]
> This repository (`op-minus/.github`) serves as the administrative and identity root for **The Op-Minus Initiative** on GitHub ([github.com/op-minus](https://github.com/op-minus)).

In accordance with GitHub's organization profile convention, this repository separates two distinct surfaces:

- **`profile/README.md`**: The public organization profile rendered on the homepage of [github.com/op-minus](https://github.com/op-minus).
- **`README.md`** *(this file)*: The technical repository documentation for researchers, engineers, and autonomous agents inspecting the `.github` infrastructure.

---

## 01. Repository Topology

```text
op-minus/.github (local: op-minus-github-profile/)
├── profile/
│   ├── assets/
│   │   └── logo.svg          # Standalone vector brand mark (cold-cyan #38BDF8 accent)
│   └── README.md             # Public organization profile rendered on GitHub
├── .fcg/                     # Fractal Cognitive Governance (ZTAA topology)
│   ├── routing.json          # Domain routing and parent constraints (op-minus)
│   └── contracts/            # Signed agent contracts
├── CHANGELOG.md              # Release and structural change history
├── README.md                 # Technical repository overview (this file)
└── .gitignore
```

## 02. Identity & Design Standards

- **Neutral Spec Tone:** Public surfaces use clear, biophysical and systems-physics terminology without mystical or commercial clutter.
- **Standalone Vector Mark:** `profile/assets/logo.svg` uses pure geometric `<path>` primitives (`OP−MINUS` + exponential damping curve $e^{-t}$) with cold-cyan (`#38BDF8`) accenting and zero external font dependencies.
- **Native Dark/Light Compatibility:** Clean Markdown structure designed for effortless readability across GitHub themes.

## 03. Governance (FCG / ZTAA)

This repository includes an `.fcg/` matrix conforming to **Fractal Cognitive Governance (FCG v1.0)**:

- **Logical Identity:** `domain_id: "op-minus-github-profile"`, `domain_type: "project"`, with `requires_parent: "op-minus"` defined in [`.fcg/routing.json`](./.fcg/routing.json).
- **Zero-Trust Agentic Architecture (ZTAA):** Structural mutations and compliance checks are mediated by scoped subordinate contracts (`fcg_topologist_01` and `fcg_compliance_auditor_01`).

---

*The Op-Minus Initiative — Engineering Consciousness.*
