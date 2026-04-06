<h1 align="center">
  <br>
  <img src="https://raw.githubusercontent.com/achronyme/achronyme-web/main/public/og.png" alt="Achronyme" width="600">
  <br>
</h1>

<p align="center">
  <strong>A programming language for zero-knowledge circuits.</strong>
  <br>
  Write readable code. Decide what gets proven. Same language for general execution and ZK circuit compilation.
</p>

<p align="center">
  <a href="https://achrony.me">Website</a> &middot;
  <a href="https://achrony.me/docs">Docs</a> &middot;
  <a href="https://achrony.me/playground">Playground</a> &middot;
  <a href="https://github.com/achronyme/achronyme">GitHub</a>
</p>

---

### What is Achronyme?

Achronyme is a Rust-powered language with **dual execution**: a full-featured VM for general programming and an optimized circuit compiler for ZK proofs. One syntax, two backends.

```javascript
// Prove a Poseidon commitment — inline, no ceremony
let secret = 0p12345
let blinding = 0p98765
let commitment = poseidon(secret, blinding)

let proof = prove(commitment: Public) {
    assert_eq(poseidon(secret, blinding), commitment)
}

assert(verify_proof(proof)) // Groth16, verifiable on-chain
```

### Highlights

- **Dual execution** &mdash; VM mode for development, circuit mode for proofs
- **Native provers** &mdash; Groth16 (ark-bn254) + PlonK (halo2 KZG), zero JS dependencies
- **Multi-prime** &mdash; BN254, BLS12-381, Goldilocks backends with compile-time generics
- **Developer tooling** &mdash; VS Code extension with LSP, circuit inspector, constraint profiler
- **WASM-ready** &mdash; Compiler + VM run in the browser via the [Playground](https://achrony.me/playground)

### Repositories

| Repo | Description |
|------|-------------|
| [`achronyme`](https://github.com/achronyme/achronyme) | Core compiler, VM, IR, constraint system, CLI, provers |
| [`achronyme-web`](https://github.com/achronyme/achronyme-web) | Website, docs (Starlight), playground, backend server |
| [`achronyme-editor`](https://github.com/achronyme/achronyme-editor) | VS Code extension + Language Server (diagnostics, hover, completions, go-to-def) |

### Install

```bash
curl -fsSL https://achrony.me/install.sh | bash
```

### License

All projects are licensed under [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html).
