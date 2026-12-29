<!-- Thompson Axiomata LLC — Brent Alexander Thompson -->
# Brick Schema: map and starter kit

![Architecture map](ontology-map.svg)

Arrows come from the ontology's own axioms, so the map shows what the files say. Source: Brick 1.5.0.

## Load it

[Oxigraph](https://github.com/oxigraph/oxigraph) is a small, fast graph database. Run these from the repository root.

```bash
curl -LO https://github.com/BrickSchema/Brick/releases/download/v1.5.0/Brick.ttl
pip install pyoxigraph
python axiomata/explore.py Brick.ttl
```

The same in Rust, with the store built in:

```bash
cargo run --release --manifest-path axiomata/rust/Cargo.toml -- Brick.ttl
```

And in Go, with an Oxigraph server:

```bash
docker run --rm -d -p 7878:7878 ghcr.io/oxigraph/oxigraph serve --bind 0.0.0.0:7878
go run axiomata/go/main.go Brick.ttl
```

`branches.rq` lists the largest class families. `relations.rq` lists the relations used most to connect classes. Edit them or write your own.

Made by Brent Alexander Thompson, [Thompson Axiomata LLC](https://thompsonaxiomata.com/). The ontology belongs to its authors and keeps its own license.
