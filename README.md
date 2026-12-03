**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# jsonld-graph-check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`jsonld-graph-check` is a free, open source validator for the integrity
of a JSON-LD `@graph`: missing or duplicate `@id`, references that point
to a node that does not exist in the graph, and isolated nodes with no
link to the rest of the structure. It also checks the minimal parity of
`FAQPage` with the questions it should list. It runs locally, and the
tool prints its report in Brazilian Portuguese.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the MIT license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

## At a glance

| | |
|---|---|
| What it is | Command-line JSON-LD @graph integrity validator |
| Who it is for | Developers and SEO professionals who publish JSON-LD and check it before each deploy |
| Problem it solves | Valid JSON syntax does not mean the @graph makes sense as linked entities, and loose nodes weaken entity confirmation |
| What it checks | Missing or duplicate @id, dangling references, isolated nodes, FAQPage parity |
| Input | Rendered HTML files or .json files with the JSON-LD, one or several |
| Output | Terminal report with errors and warnings, exit code 1 when there is an error |
| Requirements | Python 3.9+, standard library only |
| Runs on | Locally, with no internet connection, no data leaves your machine |
| Report language | Brazilian Portuguese |
| Related surfaces | Google Rich Results Test (complementary, after the deploy) |
| Limitations | It checks graph structure and referential integrity, not validity against a schema.org type or the official vocabulary |
| License | MIT |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| How to cite | `Cite this repository` (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Background](#background)
- [What it checks](#what-it-checks)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Methodology](#methodology)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Background

A JSON syntax validator confirms that the file is valid JSON. That does
not mean the graph makes sense as a structure of linked entities. A
well-built `@graph` (`Organization`, `Person`, `WebPage`, `Article`,
`FAQPage`, all linked by `@id`) helps an AI system confirm who the entity
behind the page is. A fragmented `@graph` (loose nodes with no
`isPartOf` or `mainEntity` tying them to the main entity) often shows up
in Google's Rich Results Test as disconnected cards, and that lack of
linking weakens entity confirmation.

## What it checks

1. **Missing or duplicate `@id`.** Every node in the graph needs a unique
   identifier.
2. **Dangling references.** Every bare reference (`{"@id": "..."}`) must
   point to a node that exists in the same graph, or to an explicitly
   allowed external domain (`schema.org` and `doi.org` by default).
3. **Isolated nodes.** A node with no incoming and no outgoing reference
   is flagged as a warning.
4. **`FAQPage` parity.** If there is a `FAQPage` node, it checks that
   `hasPart` or `mainEntity` point to `Question` nodes that actually exist
   in the graph.

## Requirements

Python 3.9 or newer. Standard library only, no external dependencies.

## Installation

```bash
git clone https://github.com/LucasFerrazSEO/jsonld-graph-check.git
cd jsonld-graph-check
```

## Usage

**1. Run it on a rendered HTML file.** The tool extracts the
`<script type="application/ld+json">` blocks automatically.

```bash
python jsonld_graph_check.py pagina.html
```

**2. Or point it straight at a `.json` file** with the JSON-LD, if you
already exported it.

```bash
python jsonld_graph_check.py schema.json
```

**3. Pass several files at once**, for example every page in a folder.

```bash
python jsonld_graph_check.py *.html
```

**4. Read the report.** A real output example, from a graph with a
deliberate problem:

```
=== jsonld-graph-check: 1 grafo(s) em 1 arquivo(s) ===
ERROS 2 | AVISOS 2

  ERRO  [schema.json] referência solta (aponta para nó inexistente): https://exemplo.com/#q1
  ERRO  [schema.json] FAQPage https://exemplo.com/#faq aponta pergunta inexistente: https://exemplo.com/#q1
  AVISO [schema.json] nó possivelmente isolado: https://exemplo.com/#faq (tipo FAQPage)
  AVISO [schema.json] nó possivelmente isolado: https://exemplo.com/#orfao (tipo Thing)
```

ERRO (error) is a real structural problem. AVISO (warning) may be
intentional (a self-contained entity, for example).

**5. Allow extra external domains** if your graph references an entity
outside your own site. The flag can be repeated.

```bash
python jsonld_graph_check.py pagina.html --permitir-externo https://minhaempresa.com
```

**6. Use it in CI/CD** before every deploy. The exit code is 1 when there
is any error (warnings do not count).

## FAQ

**Is jsonld-graph-check really free?**
Yes. It is open source under the MIT license.

**Does it replace Google's Rich Results Test?**
No. This tool validates the structure and referential integrity of the
graph. It does not validate against the rich result rules of a specific
type (`Product`, `Article`...) or against the official schema.org
vocabulary. Use both: this tool before the deploy, the Rich Results Test
after it.

**Do I need an internet connection?**
No. The tool only reads the local file. No data leaves your machine.

**Does it work with Microdata or RDFa, besides JSON-LD?**
No, only JSON-LD, which is the format Google recommends today.

## Limitations

It validates the structure and referential integrity of the graph, not
validity against a specific schema.org type or the official vocabulary.
An "isolated node" is a warning, not an error: some entities (a
`DefinedTerm` from an external glossary, for example) are legitimately
self-contained.

## Methodology

This is a generalization of a validation script used internally on
[lucasferraz.com](https://lucasferraz.com) to check the Person and entity
`@graph` before every schema deploy, without the logic specific to that
site's home page and fixed `@id` values.

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [@id no JSON-LD para ligar entidades entre domínios](https://lucasferraz.com/blog/id-no-json-ld-entre-dominios/) (article on lucasferraz.com): how to use @id to link the same entity across pages and domains, including dangling references in the graph.
- [O que é schema markup (dados estruturados)?](https://lucasferrazseo.com/glossario/schema-markup/) (glossary entry, Lucas Ferraz SEO): what schema markup is, its types and how to test it.
- [O que é grafo de conhecimento?](https://lucasferrazseo.com/glossario/grafo-de-conhecimento/) (glossary entry, Lucas Ferraz SEO): the network of entities and relationships that Google and AI systems use, and how it works.

## Related repositories

Other open source repositories by the same author:

- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check): Audit of Organization and Person sameAs in JSON-LD: dead profiles, duplicates, Wikidata cross-check.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI that compares the visible FAQ in the HTML with the FAQPage in the JSON-LD.
- [structured-data-json-ld](https://github.com/LucasFerrazSEO/structured-data-json-ld): JSON-LD templates organized by type of website and page, each a complete @graph.
- [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br): JSON-LD templates for Brazilian businesses and publishers.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action): GitHub Action that runs open source GEO checks on pull requests.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/jsonld-graph-check/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE).
