# Barcelona Heat Relief

A map of the places in Barcelona that help people cope with heat: climate shelters, drinking fountains and street trees.
It joins three public datasets into one connected database and lets you explore it in a web app.

## The problem

The city of Barcelona publishes three separate files:

- **climate shelters**: places where people can cool down, such as libraries, civic centres and parks;
- **drinking fountains**;
- **street trees**, with their species.

Each file has its own format and its own identifiers, and none of them refers to the others. A simple question such as "what is near me when it is hot?" needs all three.

We cleaned the files and connected them through the neighbourhood, the one thing they have in common. Now you can:

- see shelters, fountains and trees on the same map;
- ask one question that covers all three;
- compare neighbourhoods, also by number of inhabitants;
- read more about a tree species or a place, because the data is linked to Wikidata, the free database behind Wikipedia.

## The web app

![Map of el Raval with shelters, fountains and trees](docs/images/map.png)

*Map: the shelters (orange), fountains (blue) and trees (green) of the el Raval neighbourhood.*

![Summary page of el Raval](docs/images/neighbourhood.png)

*Neighbourhood page: totals, types of shelter and the list of shelters. The description, population and photo come from Wikidata.*

![Table that compares neighbourhoods](docs/images/comparison.png)

*Comparison: neighbourhoods ordered by number of shelters per 10,000 inhabitants.*

![A question and its table of results](docs/images/queries.png)

*Questions: the climate shelters of la Dreta de l'Eixample with their category and address, one of eight ready-made questions.*

## An example

**Question:** I am in the el Raval neighbourhood. What is there to help me with the heat?

**Answer from the data:**

- 18 climate shelters, including 6 civic centres, 3 museums and 1 library (Biblioteca Sant Pau - Santa Creu);
- 31 drinking fountains;
- 1,671 street trees. The most common species is the plane tree *Platanus × acerifolia*, with 479 trees.

## How it works

The connected database is a **knowledge graph**: it stores facts as links between things, for example "this library *is in* el Raval" and "el Raval *is part of* Ciutat Vella".

```mermaid
flowchart LR
    A[Three city files] --> B[Clean]
    B --> C[Link to Wikidata]
    C --> D[Knowledge graph]
    D --> E[Web app]
```

1. **Clean** the three files: fix names, fill in missing neighbourhoods, remove placeholders.
2. **Link** neighbourhoods, districts, tree species and known places to their Wikidata pages.
3. **Convert** the tables into the knowledge graph, using one shared vocabulary.
4. **Check** the result with automatic rules, for example "every fountain is in exactly one neighbourhood".
5. **Explore** it in the web app, which asks the graph for everything it shows.

## Main numbers

| | |
|---|---|
| Places on the map | 147,344 (550 shelters, 1,760 fountains, 145,034 trees) |
| Areas covered | 73 neighbourhoods in 10 districts |
| Facts in the graph | 1,567,799 |
| Links to Wikidata | 584 |

## Team and context

Project for the course Open Data and Knowledge Graphs at the Universidad Politécnica de Madrid (UPM), 2026-2027. This repository holds the work of Group 08, extracted with its history from the [course repository](https://github.com/FacultadInformatica-LinkedData/Curso2026-2027-ODKG).

Team: Bilal Soussane, Livia Scoppola, Arianna Balducci, Valentin Blin.

The web app was developed with AI assistance.

## Data sources

- [Open Data BCN](https://opendata-ajuntament.barcelona.cat/), Ajuntament de Barcelona, licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): [climate shelters](https://opendata-ajuntament.barcelona.cat/data/ca/dataset/xarxa-refugis-climatics), [drinking fountains](https://opendata-ajuntament.barcelona.cat/data/en/dataset/fonts) and [street trees](https://opendata-ajuntament.barcelona.cat/data/en/dataset/arbrat-viari), as published on 1 October 2026. We cleaned the data and converted it to a graph.
- [Wikidata](https://www.wikidata.org/) (CC0): links, images, descriptions and population.
- [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors: background map.

## Licence

The code is released under the [MIT licence](LICENSE). It does not cover the data, which remains under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (Open Data BCN, Ajuntament de Barcelona).

## Read more

[docs/TECHNICAL.md](docs/TECHNICAL.md) explains how the parts fit together and how to run the project.
