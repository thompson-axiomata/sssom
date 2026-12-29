# SSSOM at a glance

![SSSOM overview: Containers; Mapping; Controlled values](overview.svg)

Drawn from SSSOM 1.0.0. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Containers | Mapping registry (1), Mapping set (1), Mapping set reference (1) |
| Mapping | Mapping (1), Entity reference (1) |
| Controlled values | Entity type (1), Mapping cardinality (1), Predicate modifier (1) |

## Relationships on the map

- Mapping → `author id` → Entity reference
- Mapping set → `creator id` → Entity reference
- Mapping set → `object type` → Entity type
- Mapping → `object type` → Entity type
- Mapping registry → `mapping set references` → Mapping set reference
- Mapping registry → `mapping registry id` → Entity reference
- Mapping set → `mappings` → Mapping

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
