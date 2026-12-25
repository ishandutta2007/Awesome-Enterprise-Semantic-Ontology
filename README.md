# Awesome-Enterprise-Semantic-Ontology

## Top Enterprise Semantic Ontology Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Semantic Layers & Headless Metrics Stores, W3C OWL/RDF/SHACL Ontology Engines, Property Graph & Knowledge Graph Platforms, Business Glossaries & Active Metadata Catalogs, and GraphRAG*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Semantic Ontologies**. These platforms, semantic engines, and knowledge graph stores translate raw, fragmented database schemas and unstructured documents into a unified business language—defining canonical enterprise entities (Customers, Orders, Assets, Employees), relationships, governed KPIs, OWL/RDFS reasoning rules, and closed-loop operational actions for BI tools and AI agents.



**Examples** include Palantir Foundry Ontology, Stardog, Neo4j AuraDB & Graph Data Science, TopBraid EDG (TopQuadrant), PoolParty Semantic Suite, Metaphor Data, Atlan, dbt Semantic Layer, Cube Cloud, and AtScale (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, headless BI & semantic metric layers (Cube, MetricFlow/dbt, Wren AI), W3C OWL/RDF/SPARQL ontology & reasoning engines (Apache Jena, Oxigraph, Protégé, OpenLink Virtuoso, ROBOT), property & versioned knowledge graphs (Neo4j Community, TerminusDB, Memgraph, Apache AGE), and active metadata/business glossaries (OpenMetadata, DataHub, Egeria) — ideal for ontologists, semantic architects, analytics engineers, and AI/GraphRAG builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Foundry Ontology](https://palantir.com)** | Flagship operational semantic layer mapping enterprise datasets, models, and workflows into real-world business Objects, Properties, Links, and Actions powering operational apps and AIP agents. | ~$250,000+/yr (enterprise contracts) | No free-forever tier; limited G-Cloud/sandbox pilot (e.g., £1 trial <3 months) & AIP Bootcamps | ~$370B–$530B Market Cap (~$4.48B FY25 revenue) |
| **[dbt Semantic Layer (powered by MetricFlow)](https://getdbt.com)** | Cloud analytics engineering semantic layer allowing data teams to define canonical dimensions, entities, and metrics once in YAML/SQL and query them consistently across BI tools. | $100/developer/mo (Starter, up to 5 seats) + ~$0.075/queried metric | Free Developer plan: 1 seat, 3,000 builds/mo, 1 project (Semantic Layer excluded; requires Starter+) | $4.2B valuation (dbt Labs, >$100M ARR) |
| **[Neo4j AuraDB & Knowledge Graph](https://neo4j.com)** | Leading cloud native property graph platform combining Cypher declarative querying, Graph Data Science, native vector indexes, and LLM knowledge graph builders. | ~$65/GB/mo (AuraDB Professional) | AuraDB Free: 200K nodes, 400K relationships, 1 instance, auto-pauses after 72h inactivity | ~$2B valuation (>$200M ARR) |
| **[Atlan](https://atlan.com)** | Active metadata platform and collaborative semantic workspace connecting business glossaries, metric definitions, column-level lineage, and automated governance across modern data stacks. | ~$120,000/yr starting (Marketplace baseline; $50K–$150K+/yr typical) | No self-serve free tier; guided PoC / demo upon request | $750M valuation (>$200M raised) |
| **[AtScale](https://atscale.com)** | Enterprise semantic layer platform providing multidimensional OLAP modeling, MDX/DAX/SQL compatibility (Excel, Power BI, Tableau), and autonomous query acceleration over cloud warehouses. | ~$50,000/yr starting (DSO consumption-based enterprise) | No self-serve free tier; scheduled PoC / guided demo upon request | ~$250M–$310M+ valuation (~$25M–$30M ARR) |
| **[Stardog](https://stardog.com)** | Enterprise Knowledge Graph and semantic data fabric uniting W3C RDF/OWL inference reasoning, virtualized SQL/NoSQL graph querying, and Voicebox LLM natural-language access. | Usage-based on AWS Marketplace / quote-based enterprise | Free Cloud/Local: 1-yr renewable license, up to 1M edges / 10 GB storage, no HA/SSO | ~$134M–$188M valuation (~$27M ARR) |
| **[Cube Cloud](https://cube.dev)** | Managed universal semantic layer and headless BI platform offering centralized metric modeling, intelligent pre-aggregations, row-level security, and SQL/REST/GraphQL APIs. | $40/developer/mo + ~$0.10/CCU ($99/mo min spend, Starter) | Free forever: 2 single-instance deployments, 1 API instance/dep, 2 workers/dep, 1,000 queries/day | ~$47M–$49M raised (~$8M–$11.5M ARR) |
| **[PoolParty Semantic Suite](https://poolparty.biz)** | Enterprise taxonomy, ontology, and knowledge graph management platform combining SKOS/OWL modeling with NLP text mining and semantic AI enrichment. | Quote-based enterprise; Semantic AI Starter Kit paid pilot | No self-serve free tier; free pilot software licenses via Starter Kit + public sandboxes/Academy | ~$15M–$20M ARR (merged into Graphwise) |
| **[TopBraid EDG (TopQuadrant)](https://topquadrant.com)** | Enterprise Data Governance and semantic ontology management platform built natively on W3C standards (RDF, OWL, SHACL, SKOS, SPARQL) for taxonomies, reference data, and lineage. | Quote-based enterprise (per user/module) | No free-forever tier; evaluation free trial license upon request | ~$4.1M ARR (private) |
| **[Metaphor Data](https://metaphor.io)** | Modern active metadata and semantic governance platform uniting technical lineage with crowdsourced business glossaries, KPI definitions, and AI-assisted data discovery. | Enterprise custom (folded into KPMG Velocity suite) | No self-serve free tier or trial; demo/consultation via KPMG | ~$880K ARR ($10.3M raised; acquired by KPMG) |



## Open-Source GitHub Projects



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Flagship open-source universal semantic layer and headless BI engine providing centralized entity/metric modeling, pre-aggregations, caching, and SQL/GraphQL/REST APIs for BI tools and AI agents.



- **[MetricFlow (`dbt-labs/metricflow`) & dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Industry-standard open-source semantic metric engine and transformation framework compiling declarative YAML metric and entity definitions into optimized warehouse SQL queries.



- **[Apache Jena (`apache/jena`)](https://github.com)**  

  Premier open-source Java framework for Semantic Web and Linked Data systems—featuring the TDB2 RDF triple store, Fuseki SPARQL 1.1 server, SHACL validation, and OWL/RDFS inference engines.



- **[Oxigraph (`oxigraph/oxigraph`)](https://github.com)**  

  Modern, lightweight open-source RDF triple store and SPARQL graph database written in Rust backed by RocksDB with Python, JavaScript/WebAssembly, and CLI bindings.



- **[Protégé (`protegeproject/protege` & `protegeproject/webprotege`)](https://github.com)**  

  Stanford University's world-renowned open-source ontology editor and collaborative web workbench (`WebProtégé`) for designing W3C OWL 2 ontologies, SKOS taxonomies, and SWRL rules.



- **[TerminusDB (`terminusdb/terminusdb`)](https://github.com)**  

  Open-source, Git-like versioned knowledge graph and document database written in Rust and Prolog supporting branching, merging, time-travel diffs, and strict JSON/OWL schema ontologies.



- **[Neo4j Community Edition (`neo4j/neo4j`)](https://github.com)**  

  Leading open-source native property graph database featuring ACID transactions, the Cypher query language, built-in HNSW vector search, and APOC ontology/graph procedures.



- **[Memgraph (`memgraph/memgraph`) & FalkorDB (`FalkorDB/FalkorDB`)](https://github.com)**  

  High-speed open-source in-memory property graph engines supporting openCypher, streaming ingestion, and ultra-low-latency GraphRAG knowledge traversal.



- **[Apache AGE (`apache/age`)](https://github.com)**  

  Open-source PostgreSQL extension bringing openCypher property graph storage and multi-hop relationship traversal directly into relational PostgreSQL alongside `pgvector`.



- **[OpenLink Virtuoso (`openlink/virtuoso-opensource`)](https://github.com)**  

  High-performance open-source hybrid multi-model database and RDF quad store powering DBpedia and large-scale enterprise Linked Data SPARQL endpoints.



- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com)**  

  Unified open-source metadata repository and governance platform featuring hierarchical Business Glossaries, semantic domain modeling, column-level lineage, and RBAC policies.



- **[DataHub (`datahub-project/datahub`)](https://github.com)**  

  Extensible, stream-based open-source metadata platform originally created at LinkedIn for enterprise data discovery, glossary term association, data contracts, and impact analysis.



- **[Wren AI (`Canner/WrenAI`)](https://github.com)**  

  Open-source Generative BI (GenBI) engine centered on a semantic Modeling Definition Language (MDL) that maps relationships, metrics, and calculations so LLMs generate accurate SQL.



- **[Lightdash (`lightdash/lightdash`)](https://github.com)**  

  Modern open-source Looker alternative built natively on `dbt`—exposing governed `dbt` semantic models, dimensions, and metrics as self-service BI explorations.



- **[Microsoft GraphRAG (`microsoft/graphrag`) & LightRAG (`HKUDS/LightRAG`)](https://github.com)**  

  Leading open-source GraphRAG frameworks extracting entity-relationship ontologies and hierarchical community summaries from unstructured enterprise documents for grounded LLM reasoning.



- **[ROBOT (`ontodev/robot`)](https://github.com)**  

  Command-line open-source ontology engineering tool for automating OWL reasoning (ELK/HermiT), template-driven ontology generation from spreadsheets, diffing, and CI/CD quality checks.



- **[LinkML (`linkml/linkml` - Linked Data Modeling Language)](https://github.com)**  

  Modern open-source schema and ontology modeling framework generating JSON Schema, OWL/RDF, SHACL, SQL DDL, Pydantic Python classes, and GraphQL schemas from a single YAML model.



- **[RDFLib (`RDFLib/rdflib`) & pySHACL (`RDFLib/pySHACL`)](https://github.com)**  

  Essential open-source Python libraries for parsing, serializing (Turtle, JSON-LD, RDF/XML), querying (SPARQL), and validating RDF knowledge graphs against W3C SHACL shapes.



- **[Egeria (`odpi/egeria`)](https://github.com)**  

  LF AI & Data open-source metadata and semantic governance standard providing open APIs and connectors to synchronize ontologies, glossaries, and metadata across enterprise tools.



- **[VocBench (`art-uniroma2/vocbench3`) & Skosmos (`NatLibFi/Skosmos`)](https://github.com)**  

  Open-source collaborative web platforms for editing and publishing controlled vocabularies, SKOS thesauri, and multilingual enterprise taxonomies via Linked Data APIs.



### Additional Strong Open-Source Options
