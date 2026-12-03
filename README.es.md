[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# jsonld-graph-check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`jsonld-graph-check` es un validador gratuito y de código abierto de la
integridad de un `@graph` de JSON-LD: `@id` ausente o duplicado, referencias
que apuntan a un nodo que no existe en el grafo y nodos aislados sin enlace
con el resto de la estructura. También comprueba la paridad mínima de
`FAQPage` con las preguntas que debería listar. Se ejecuta localmente, y la
herramienta imprime su informe en portugués de Brasil.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Validador de línea de comandos de la integridad del @graph en JSON-LD |
| Para quién es | Desarrolladores y profesionales de SEO que publican JSON-LD y lo revisan antes de cada despliegue |
| Problema que resuelve | Un JSON con sintaxis válida no garantiza que el @graph tenga sentido como entidades enlazadas, y los nodos sueltos debilitan la confirmación de la entidad |
| Qué verifica | @id ausente o duplicado, referencias sueltas, nodos aislados, paridad del FAQPage |
| Entrada | Archivos HTML renderizados o archivos .json con el JSON-LD, uno o varios |
| Salida | Informe en la terminal con errores y advertencias, código de salida 1 cuando hay un error |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente, sin conexión a internet, ningún dato sale de tu equipo |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | Prueba de resultados enriquecidos de Google (complementaria, después del despliegue) |
| Limitaciones | Valida la estructura y la integridad referencial del grafo, no la validez frente a un tipo de schema.org ni el vocabulario oficial |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

Un validador de sintaxis JSON confirma que el archivo es JSON válido. Eso no
significa que el grafo tenga sentido como estructura de entidades enlazadas.
Un `@graph` bien construido (`Organization`, `Person`, `WebPage`, `Article`,
`FAQPage`, todos enlazados por `@id`) ayuda a un sistema de IA a confirmar
quién es la entidad detrás de la página. Un `@graph` fragmentado (nodos
sueltos sin `isPartOf` ni `mainEntity` que los unan a la entidad principal)
suele aparecer en la prueba de resultados enriquecidos de Google como
tarjetas desconectadas, y esa falta de enlace debilita la confirmación de la
entidad.

## Qué verifica

1. **`@id` ausente o duplicado.** Cada nodo del grafo necesita un
   identificador único.
2. **Referencias sueltas.** Cada referencia simple (`{"@id": "..."}`) debe
   apuntar a un nodo que exista en el mismo grafo, o a un dominio externo
   permitido explícitamente (`schema.org` y `doi.org` por defecto).
3. **Nodos aislados.** Un nodo sin ninguna referencia entrante ni saliente se
   señala como advertencia.
4. **Paridad de `FAQPage`.** Si hay un nodo `FAQPage`, comprueba que
   `hasPart` o `mainEntity` apunten a nodos `Question` que existan realmente
   en el grafo.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar, sin dependencias externas.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/jsonld-graph-check.git
cd jsonld-graph-check
```

## Uso

**1. Ejecútala sobre un archivo HTML renderizado.** La herramienta extrae
automáticamente los bloques `<script type="application/ld+json">`.

```bash
python jsonld_graph_check.py pagina.html
```

**2. O apúntala directamente a un archivo `.json`** con el JSON-LD, si ya lo
exportaste.

```bash
python jsonld_graph_check.py schema.json
```

**3. Pasa varios archivos a la vez**, por ejemplo todas las páginas de una
carpeta.

```bash
python jsonld_graph_check.py *.html
```

**4. Lee el informe.** Un ejemplo de salida real, de un grafo con un
problema deliberado:

```
=== jsonld-graph-check: 1 grafo(s) em 1 arquivo(s) ===
ERROS 2 | AVISOS 2

  ERRO  [schema.json] referência solta (aponta para nó inexistente): https://exemplo.com/#q1
  ERRO  [schema.json] FAQPage https://exemplo.com/#faq aponta pergunta inexistente: https://exemplo.com/#q1
  AVISO [schema.json] nó possivelmente isolado: https://exemplo.com/#faq (tipo FAQPage)
  AVISO [schema.json] nó possivelmente isolado: https://exemplo.com/#orfao (tipo Thing)
```

ERRO (error) es un problema estructural real. AVISO (advertencia) puede ser
intencional (una entidad autocontenida, por ejemplo).

**5. Permite dominios externos adicionales** si tu grafo referencia una
entidad fuera de tu propio sitio. La opción se puede repetir.

```bash
python jsonld_graph_check.py pagina.html --permitir-externo https://minhaempresa.com
```

**6. Úsala en CI/CD** antes de cada despliegue. El código de salida es 1
cuando hay algún error (las advertencias no cuentan).

## Preguntas frecuentes

**¿jsonld-graph-check es realmente gratuito?**
Sí. Es de código abierto con licencia MIT.

**¿Sustituye a la prueba de resultados enriquecidos de Google?**
No. Esta herramienta valida la estructura y la integridad referencial del
grafo. No valida contra las reglas de resultados enriquecidos de un tipo
específico (`Product`, `Article`...) ni contra el vocabulario oficial de
schema.org. Usa ambas: esta herramienta antes del despliegue, la prueba de
resultados enriquecidos después.

**¿Necesito conexión a internet?**
No. La herramienta solo lee el archivo local. Ningún dato sale de tu equipo.

**¿Funciona con Microdata o RDFa, además de JSON-LD?**
No, solo con JSON-LD, que es el formato que Google recomienda hoy.

## Limitaciones

Valida la estructura y la integridad referencial del grafo, no la validez
frente a un tipo específico de schema.org ni frente al vocabulario oficial.
Un "nodo aislado" es una advertencia, no un error: algunas entidades (un
`DefinedTerm` de un glosario externo, por ejemplo) son legítimamente
autocontenidas.

## Metodología

Es una generalización de un script de validación usado internamente en
[lucasferraz.com](https://lucasferraz.com) para comprobar el `@graph` de
Person y de entidad antes de cada despliegue de schema, sin la lógica
específica de la página de inicio de ese sitio ni de sus valores fijos de
`@id`.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [@id no JSON-LD para ligar entidades entre domínios](https://lucasferraz.com/blog/id-no-json-ld-entre-dominios/) (artículo en lucasferraz.com): cómo usar @id para enlazar la misma entidad entre páginas y dominios, incluida la referencia suelta en el grafo.
- [O que é schema markup (dados estruturados)?](https://lucasferrazseo.com/glossario/schema-markup/) (entrada del glosario de Lucas Ferraz SEO): qué es el schema markup, sus tipos y cómo probarlo.
- [O que é grafo de conhecimento?](https://lucasferrazseo.com/glossario/grafo-de-conhecimento/) (entrada del glosario de Lucas Ferraz SEO): la red de entidades y relaciones que usan Google y las IA, y cómo funciona.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check): Auditoría del sameAs de Organization y Person en JSON-LD: perfiles caídos, duplicados, verificación en Wikidata.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI que compara las preguntas frecuentes visibles en el HTML con el FAQPage del JSON-LD.
- [structured-data-json-ld](https://github.com/LucasFerrazSEO/structured-data-json-ld): Plantillas de JSON-LD organizadas por tipo de sitio y de página, cada una con un @graph completo.
- [schema-org-templates-br](https://github.com/LucasFerrazSEO/schema-org-templates-br): Plantillas de JSON-LD para negocios y publishers brasileños.
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action): GitHub Action que ejecuta verificaciones de GEO de código abierto en los pull requests.

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/jsonld-graph-check/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).
