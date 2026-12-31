# Technical guide

How the project is built, how to run it and how to check it. For a general introduction, see the [README](../README.md).

Terms used below:

- **RDF**: a data format where every fact is a triple: subject, property, value. Turtle (`.ttl`) and N-Triples (`.nt`) are two ways to write it.
- **Ontology**: the vocabulary of the graph, that is, its classes and properties.
- **RML**: a language for rules that turn tables into RDF.
- **SPARQL**: the query language for RDF.
- **SHACL**: a language for rules that RDF data must respect.

## 1. How the parts connect

| Step | Input | Tool | Output |
|---|---|---|---|
| Clean | `csv/<dataset>.csv` | OpenRefine, operations in `openrefine/*.json` | `csv/<dataset>-updated.csv` |
| Link to Wikidata | `csv/<dataset>-updated.csv` | OpenRefine reconciliation, operations in `openrefine/lodrefine/*.json` | `csv/<dataset>-with-links.csv` |
| Map to RDF | `csv/<dataset>-with-links.csv`, `mappings/*-with-links.rml` | Morph-KGC | `rdf/<dataset>-with-links.nt` (not kept in the repository) |
| Convert to Turtle | `rdf/<dataset>-with-links.nt` | `scripts/nt2ttl.py` | `rdf/<dataset>-with-links.ttl` |
| Check | `ontology/HeatRelief.ttl`, `rdf/*-with-links.ttl` | `scripts/`, `shacl/shapes.ttl` | printed results, `shacl/report.ttl` |
| Publish | `ontology/HeatRelief.ttl`, `rdf/*-with-links.ttl` | GraphDB | local SPARQL endpoint |
| Explore | SPARQL endpoint | `app/` | web app |

The datasets are `xarxa-refugis-climatics` (shelters), `fonts-beure-2026` (fountains) and `arbrat-viari` (trees).

Files without `-with-links` in `rdf/` and `mappings/` are the previous version of the graph, before the Wikidata links. The app does not use them.

## 2. Folders

| Folder | Content |
|---|---|
| `app/` | Web app and its local server |
| `csv/` | Original, cleaned and linked tables |
| `docs/` | This guide |
| `docs/course/` | Course deliverables: requirements, analysis, self-assessments, evaluation, results of the eight application questions |
| `mappings/` | RML rules and Morph-KGC configuration files |
| `ontology/` | Ontology, its diagram and an example |
| `openrefine/` | Cleaning operations, and linking operations in `lodrefine/` |
| `rdf/` | The graph in Turtle and the verification queries |
| `scripts/` | Conversion and checks |
| `shacl/` | SHACL rules and validation reports |

## 3. Run the web app

You need GraphDB Desktop, Python 3 and Internet access. [app/README.md](../app/README.md) lists the GraphDB settings and the five files to import. Then, with GraphDB running:

```
cd app
python serve.py
```

The app opens at http://localhost:8080/.

## 4. Generate the RDF again

The Turtle files are already in the repository, so this is optional. Run the commands from the root of the repository. Tested with Morph-KGC 2.10.0.

```
pip install morph-kgc
python -m morph_kgc mappings/config-shelters-with-links.ini
python -m morph_kgc mappings/config-fountains-with-links.ini
python -m morph_kgc mappings/config-trees-with-links.ini
python scripts/nt2ttl.py rdf/xarxa-refugis-climatics-with-links.nt rdf/xarxa-refugis-climatics-with-links.ttl
python scripts/nt2ttl.py rdf/fonts-beure-2026-with-links.nt rdf/fonts-beure-2026-with-links.ttl
python scripts/nt2ttl.py rdf/arbrat-viari-with-links.nt rdf/arbrat-viari-with-links.ttl
```

- Morph-KGC appends to its output. Delete the `.nt` files before running it again.
- The result is identical to the committed files.
- `rdf/areas-with-links.ttl` has no configuration file of its own. Its 322 triples are also in the fountains file, because that configuration includes the areas mapping.

## 5. Checks

`check_rdf.py` and `run_queries.py` need `pyoxigraph`, which is installed with Morph-KGC. The SHACL scripts need `pip install pyshacl`.

```
python scripts/check_rdf.py ontology/HeatRelief.ttl "rdf/*-with-links.ttl"
python scripts/run_queries.py rdf/queries.sparql "rdf/*-with-links.ttl"
python scripts/run_queries.py rdf/queries-with-links.sparql "rdf/*-with-links.ttl"
python scripts/validate_shacl.py
```

| Check | Expected result |
|---|---|
| `check_rdf.py` | 0 for every problem. The last line reports 22 telephone numbers, which are kept as text on purpose |
| `queries.sparql` (14 queries) | The values in the comments of the file |
| `queries-with-links.sparql` (16 queries) | The values in the comments of the file |
| `validate_shacl.py` | `conforms: True`, 0 results. It takes several minutes and writes `shacl/report.ttl` |

`check_rdf.py` prints 1,567,952 triples and the graph has 1,567,799. The script adds up the files, so it counts the 322 area triples twice, and it leaves out the 169 triples of the ontology.

[shacl/README.md](../shacl/README.md) describes the rules, the problems found and how they were fixed.

## 6. Main decisions

- **Join on the neighbourhood.** It is the only key shared by the three files. The district is derived from it, because 5 fountains had a district that contradicted their neighbourhood.
- **SQL inside the mappings.** Some values depend on several columns or rows. The cost is that these mappings only run with Morph-KGC.
- **Readable identifiers.** Each resource is named after its label, not after a numeric code, for example `Neighbourhood/el-raval`.
- **Two kinds of link for species.** 203 species use `owl:sameAs`. 85 names are cultivars or only a genus, so they use `skos:broadMatch` to the broader species or genus.
- **Link the place, not the shelter.** A shelter can be only a part of a building, so the link goes from the facility that hosts it.

## 7. Known limits

- The data is a single snapshot of 1 October 2026. There is no automatic update.
- Everything runs locally. The `w3id.org` addresses of the resources are not registered, so they do not open in a browser.
- The shelter category is derived from the name. 69 of the 550 shelters are in the category "Other".
- 235 of the 550 shelters are linked to Wikidata. The precision of the links was not measured on a labelled sample.
