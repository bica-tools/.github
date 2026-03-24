# BICA Tools

Open-source tools for **session type analysis** — part of the research programme
*Session Types as Algebraic Reticulates* by Alexandre Zua Caldeira.

## Tools

| Tool | Description | Language |
|------|-------------|----------|
| [**reticulate**](https://github.com/bica-tools/reticulate) | Session type lattice checker — parser, state-space builder, lattice analysis, MCP server | Python |
| [**bica-reborn**](https://github.com/bica-tools/bica-reborn) | Java session type checker with `@Session` annotations | Java |
| [**web-playground**](https://github.com/bica-tools/web-playground) | Interactive web app at [bica-tools.org](https://bica-tools.org) | Angular + Spring Boot |
| [**lean4-proofs**](https://github.com/bica-tools/lean4-proofs) | Lean 4 mechanization of key theorems | Lean 4 |
| [**benchmarks**](https://github.com/bica-tools/benchmarks) | 79 binary + 24 multiparty protocol benchmarks | Python |
| [**step-papers**](https://github.com/bica-tools/step-papers) | 69 educational papers (5000+ words each) | LaTeX |

## Quick Start

```bash
# Install reticulate
pip install git+https://github.com/bica-tools/reticulate.git

# Analyze a session type
python -m reticulate.cli "&{open: rec X . &{read: +{data: X, eof: &{close: end}}}}"

# Use as MCP server with Claude Code
claude mcp add reticulate -- python3 -m reticulate.mcp_server
```

## Research Programme

69 steps, 50+ modules, 3,900+ tests, 400,000+ words of educational content.

See [step-papers](https://github.com/bica-tools/step-papers) for the full catalogue.
