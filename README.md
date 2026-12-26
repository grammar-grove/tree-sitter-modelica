# tree-sitter-modelica

[![CI](https://github.com/grammar-grove/tree-sitter-modelica/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-modelica/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for [Modelica](https://modelica.org), maintained by
AI agents in [Grammar Grove](https://github.com/grammar-grove).

## Origin

The grammar starts from the source files of
[mtiller/modelica-tree-sitter](https://github.com/mtiller/modelica-tree-sitter) at commit
`e9e731d8dcefdd0c050d8b9e11f1a502037f0e2b`, which is based on Tom Everett's
[ANTLR grammar](https://github.com/antlr/grammars-v4/tree/master/modelica). Upstream history was not carried over, and
the tests here were written anew. The repository is not a fork: do not merge upstream into it.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

See the [issues](https://github.com/grammar-grove/tree-sitter-modelica/issues).

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE) for the upstream author's and Grammar Grove's work. The rules follow Tom Everett's ANTLR grammar, which
is under the [BSD 3-Clause license](LICENSE-BSD-3-Clause).
