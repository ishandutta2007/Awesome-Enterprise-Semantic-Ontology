![Awesome Enterprise Semantic Ontology Banner](assets/banner.svg)

<p align="center">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/badge/Semantic_Layer-OWL_%7C_RDF_%7C_SHACL-0EA5E9?style=flat-square" alt="Semantic Layer"/>
<img src="https://img.shields.io/badge/Knowledge_Graphs-GraphRAG-10B981?style=flat-square" alt="Knowledge Graphs"/>
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome"/>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧠 Awesome Enterprise Semantic Ontology

> **Curated Directory of Enterprise Semantic Layers, Headless Metrics Stores, W3C OWL/RDF/SHACL Ontology Engines, Property & Knowledge Graph Databases, Active Metadata Catalogs, and GraphRAG Frameworks**

**Last updated: December 2026**

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Semantic Ontologies**. These platforms, semantic engines, and knowledge graph stores translate raw, fragmented database schemas and unstructured documents into a unified business language—defining canonical enterprise entities (Customers, Orders, Assets, Employees), relationships, governed KPIs, OWL/RDFS reasoning rules, and closed-loop operational actions for BI tools and AI agents.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [📄 Disclaimer](#-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The core **Knowledge Graph & Semantic Layer market** is valued at approximately **$1.7B–$2.04B in 2026** (up from ~$1.4B–$1.5B in 2025, growing at 18%–37%+ CAGR), while broader enterprise semantic infrastructure and data fabric definitions reach **$41B–$44B+**. Market structure is **dually polarized**: **highly concentrated** at the hyperscale cloud and AI platform layer (Palantir, Microsoft, Databricks, Snowflake, Neo4j), yet **moderately fragmented** at the specialized tooling layer where RDF/OWL reasoners, property graph engines, headless BI metric stores, and GraphRAG frameworks compete for complex multi-hop reasoning workloads.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[LightRAG (`HKUDS/LightRAG`)](https://github.com/HKUDS/LightRAG)** [![GitHub_Stars](https://img.shields.io/github/stars/HKUDS/LightRAG?style=social&color=white)](https://github.com/HKUDS/LightRAG/stargazers)  
  Simple, fast, and lightweight GraphRAG framework combining dual-level knowledge graph retrieval with vector search for grounded LLM reasoning.

- **[Microsoft GraphRAG (`microsoft/graphrag`)](https://github.com/microsoft/graphrag)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/graphrag?style=social&color=white)](https://github.com/microsoft/graphrag/stargazers)  
  Modular graph-based Retrieval-Augmented Generation (RAG) system extracting entity-relationship ontologies and hierarchical community summaries from unstructured documents.

- **[Cognee (`topoteretes/cognee`)](https://github.com/topoteretes/cognee)** [![GitHub_Stars](https://img.shields.io/github/stars/topoteretes/cognee?style=social&color=white)](https://github.com/topoteretes/cognee/stargazers)  
  Open-source semantic memory and knowledge graph engine for AI agents, transforming unstructured data into interconnected, queryable graphs.

- **[Graphiti (`getzep/graphiti`)](https://github.com/getzep/graphiti)** [![GitHub_Stars](https://img.shields.io/github/stars/getzep/graphiti?style=social&color=white)](https://github.com/getzep/graphiti/stargazers)  
  Temporally-aware knowledge graph framework built for AI agents to continuously ingest, update, and query evolving enterprise facts and relationships.

- **[Dgraph (`dgraph-io/dgraph`)](https://github.com/dgraph-io/dgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/dgraph-io/dgraph?style=social&color=white)](https://github.com/dgraph-io/dgraph/stargazers)  
  Distributed, horizontally scalable open-source GraphQL and RDF-inspired graph database built for low-latency, high-throughput enterprise workloads.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Flagship open-source universal semantic layer and headless BI engine providing centralized entity/metric modeling, pre-aggregations, caching, and SQL/GraphQL/REST APIs.

- **[Wren AI (`Canner/WrenAI`)](https://github.com/Canner/WrenAI)** [![GitHub_Stars](https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white)](https://github.com/Canner/WrenAI/stargazers)  
  Open-source Generative BI (GenBI) engine centered on a semantic Modeling Definition Language (MDL) that maps relationships, metrics, and calculations so LLMs generate accurate SQL.

- **[Neo4j Community Edition (`neo4j/neo4j`)](https://github.com/neo4j/neo4j)** [![GitHub_Stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white)](https://github.com/neo4j/neo4j/stargazers)  
  Leading open-source native property graph database featuring ACID transactions, the Cypher query language, built-in HNSW vector search, and APOC ontology/graph procedures.

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata repository and governance platform featuring hierarchical Business Glossaries, semantic domain modeling, column-level lineage, and RBAC policies.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source analytics engineering framework for modular SQL transformations, testing, and semantic model definitions.

- **[DataHub (`datahub-project/datahub`)](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible, stream-based open-source metadata platform originally created at LinkedIn for enterprise data discovery, glossary term association, data contracts, and impact analysis.

- **[FalkorDB (`FalkorDB/FalkorDB`)](https://github.com/FalkorDB/FalkorDB)** [![GitHub_Stars](https://img.shields.io/github/stars/FalkorDB/FalkorDB?style=social&color=white)](https://github.com/FalkorDB/FalkorDB/stargazers)  
  Ultra-fast open-source property graph database using sparse matrices and GraphBLAS for low-latency GraphRAG knowledge traversal.

- **[Lightdash (`lightdash/lightdash`)](https://github.com/lightdash/lightdash)** [![GitHub_Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  Modern open-source Looker alternative built natively on `dbt`—exposing governed `dbt` semantic models, dimensions, and metrics as self-service BI explorations.

- **[Apache AGE (`apache/age`)](https://github.com/apache/age)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/age?style=social&color=white)](https://github.com/apache/age/stargazers)  
  Open-source PostgreSQL extension bringing openCypher property graph storage and multi-hop relationship traversal directly into relational PostgreSQL alongside `pgvector`.

- **[Memgraph (`memgraph/memgraph`)](https://github.com/memgraph/memgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/memgraph/memgraph?style=social&color=white)](https://github.com/memgraph/memgraph/stargazers)  
  High-speed open-source in-memory property graph engine supporting openCypher, streaming ingestion, and real-time GraphRAG analytics.

- **[TypeDB (`typedb/typedb`)](https://github.com/typedb/typedb)** [![GitHub_Stars](https://img.shields.io/github/stars/typedb/typedb?style=social&color=white)](https://github.com/typedb/typedb/stargazers)  
  Polymorphic, strongly-typed conceptual database with a native type-theoretic schema, hypergraphs, and symbolic reasoning engine.

- **[Kùzu (`kuzudb/kuzu`)](https://github.com/kuzudb/kuzu)** [![GitHub_Stars](https://img.shields.io/github/stars/kuzudb/kuzu?style=social&color=white)](https://github.com/kuzudb/kuzu/stargazers)  
  Embeddable, in-process property graph database management system optimized for analytical Cypher queries and local GraphRAG pipelines.

- **[TerminusDB (`terminusdb/terminusdb`)](https://github.com/terminusdb/terminusdb)** [![GitHub_Stars](https://img.shields.io/github/stars/terminusdb/terminusdb?style=social&color=white)](https://github.com/terminusdb/terminusdb/stargazers)  
  Open-source, Git-like versioned knowledge graph and document database written in Rust and Prolog supporting branching, merging, time-travel diffs, and strict JSON/OWL schema ontologies.

- **[RDFLib (`RDFLib/rdflib`)](https://github.com/RDFLib/rdflib)** [![GitHub_Stars](https://img.shields.io/github/stars/RDFLib/rdflib?style=social&color=white)](https://github.com/RDFLib/rdflib/stargazers)  
  Essential open-source Python library for parsing, serializing (Turtle, JSON-LD, RDF/XML), and querying (SPARQL) RDF knowledge graphs.

- **[Oxigraph (`oxigraph/oxigraph`)](https://github.com/oxigraph/oxigraph)** [![GitHub_Stars](https://img.shields.io/github/stars/oxigraph/oxigraph?style=social&color=white)](https://github.com/oxigraph/oxigraph/stargazers)  
  Modern, lightweight open-source RDF triple store and SPARQL graph database written in Rust backed by RocksDB with Python, JavaScript/WebAssembly, and CLI bindings.

- **[MetricFlow (`dbt-labs/metricflow`)](https://github.com/dbt-labs/metricflow)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/metricflow?style=social&color=white)](https://github.com/dbt-labs/metricflow/stargazers)  
  Open-source semantic metric engine compiling declarative YAML metric and entity definitions into optimized warehouse SQL queries.

- **[Protégé (`protegeproject/protege`)](https://github.com/protegeproject/protege)** [![GitHub_Stars](https://img.shields.io/github/stars/protegeproject/protege?style=social&color=white)](https://github.com/protegeproject/protege/stargazers)  
  Stanford University's world-renowned open-source ontology editor for designing W3C OWL 2 ontologies, SKOS taxonomies, and SWRL rules.

- **[Apache Jena (`apache/jena`)](https://github.com/apache/jena)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/jena?style=social&color=white)](https://github.com/apache/jena/stargazers)  
  Premier open-source Java framework for Semantic Web and Linked Data systems—featuring the TDB2 RDF triple store, Fuseki SPARQL 1.1 server, SHACL validation, and OWL/RDFS inference engines.

- **[OpenLink Virtuoso (`openlink/virtuoso-opensource`)](https://github.com/openlink/virtuoso-opensource)** [![GitHub_Stars](https://img.shields.io/github/stars/openlink/virtuoso-opensource?style=social&color=white)](https://github.com/openlink/virtuoso-opensource/stargazers)  
  High-performance open-source hybrid multi-model database and RDF quad store powering DBpedia and large-scale enterprise Linked Data SPARQL endpoints.

- **[Egeria (`odpi/egeria`)](https://github.com/odpi/egeria)** [![GitHub_Stars](https://img.shields.io/github/stars/odpi/egeria?style=social&color=white)](https://github.com/odpi/egeria/stargazers)  
  LF AI & Data open-source metadata and semantic governance standard providing open APIs and connectors to synchronize ontologies, glossaries, and metadata across enterprise tools.

- **[LinkML (`linkml/linkml`)](https://github.com/linkml/linkml)** [![GitHub_Stars](https://img.shields.io/github/stars/linkml/linkml?style=social&color=white)](https://github.com/linkml/linkml/stargazers)  
  Modern open-source schema and ontology modeling framework generating JSON Schema, OWL/RDF, SHACL, SQL DDL, Pydantic Python classes, and GraphQL schemas from a single YAML model.

- **[pySHACL (`RDFLib/pySHACL`)](https://github.com/RDFLib/pySHACL)** [![GitHub_Stars](https://img.shields.io/github/stars/RDFLib/pySHACL?style=social&color=white)](https://github.com/RDFLib/pySHACL/stargazers)  
  Open-source Python validator for validating RDF knowledge graphs against W3C SHACL shapes.

- **[ROBOT (`ontodev/robot`)](https://github.com/ontodev/robot)** [![GitHub_Stars](https://img.shields.io/github/stars/ontodev/robot?style=social&color=white)](https://github.com/ontodev/robot/stargazers)  
  Command-line open-source ontology engineering tool for automating OWL reasoning (ELK/HermiT), template-driven ontology generation from spreadsheets, diffing, and CI/CD quality checks.

- **[Skosmos (`NatLibFi/Skosmos`)](https://github.com/NatLibFi/Skosmos)** [![GitHub_Stars](https://img.shields.io/github/stars/NatLibFi/Skosmos?style=social&color=white)](https://github.com/NatLibFi/Skosmos/stargazers)  
  Open-source web-based SKOS vocabulary browser and publishing tool for controlled vocabularies and multilingual enterprise taxonomies via Linked Data APIs.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries, keep descriptions factual, include official links, and maintain the sorting order.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Semantic-Ontology&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Semantic-Ontology&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Semantic Ontology**! If you find this curated list helpful for your semantic layer, knowledge graph, or GraphRAG projects:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute new tools or updates
- 📢 **Share** it with your data engineering, ontology, and AI teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## 📄 Disclaimer

All product names, logos, and brands are property of their respective owners. Market valuations, revenue estimates, and pricing figures are compiled from public sources and market intelligence for informational purposes only.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Enterprise-Semantic-Ontology&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Enterprise-Semantic-Ontology_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Enterprise-Semantic-Ontology_growth.svg">
  </picture>
</a>
