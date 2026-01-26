# Glossary

The following collects definitions for the most common terms used in this book in one place. This is meant as a tool for readers so that if they find a particular term that is not clear they can quickly look it up here. Any definition that references another term in the glossary will be indicated by using italics the first time that concept is used in the definition.

## ABox

The individuals in a [*Semantic Knowledge Graph*](#semantic-knowledge-graph). Instances of *classes* with [*property*](#property) values that point to other individuals as well as simple datatypes. Analogous to rows in a relational database and instances in Object-Oriented Programming. The A is for assertions and stands for the various specific property values for each instance.

## ACID. 

ACID is an acronym that describes four key properties of reliable database transactions: Atomicity, Consistency, Isolation, and Durability. Atomicity ensures that a transaction is treated as a single unit that either fully succeeds or fully fails; Consistency guarantees that transactions move the system from one valid state to another according to defined rules; Isolation ensures that concurrent transactions do not interfere with one another; and Durability ensures that once a transaction is committed, its effects persist even in the event of system failure. ACID properties are foundational to relational database systems and transactional workloads. In the context of Semantic Knowledge Graphs and distributed data architectures, strict ACID guarantees are sometimes relaxed or complemented with other consistency models to support scalability, federation, and streaming data integration.

## Agile Methods. 

Agile Methods are a family of iterative and incremental approaches to software and data-system development that emphasize collaboration, adaptability, and continuous delivery of value. Rather than relying on fixed, upfront specifications, agile methods prioritize short development cycles, frequent feedback, and the ability to respond to changing requirements. Common principles include close stakeholder involvement, working solutions over exhaustive documentation, and continuous improvement. In the context of Semantic Knowledge Graphs, agile methods support the gradual evolution of models and data—allowing ontologies, metadata, and integrations to mature incrementally as understanding of the domain improves.

## AllegroGraph. 

AllegroGraph is a commercial graph database and triplestore optimized for storing, querying, and reasoning over large-scale Semantic Knowledge Graphs. Developed by Franz Inc., it provides native support for RDF, RDFS, OWL, and SPARQL, along with scalable reasoning, geospatial and temporal features, full-text search, and integration with programming languages such as Python and Java. AllegroGraph is designed to support enterprise-grade semantic applications, including data integration, governance, analytics, and knowledge-driven AI. In practice, it is often used as the core persistence and reasoning engine for production semantic systems.
Amazon Neptune. Amazon Neptune is a fully managed cloud graph database service provided by Amazon Web Services that supports both RDF-based Semantic Knowledge Graphs and labeled property graphs. It offers native support for RDF and SPARQL, as well as property-graph models queried with Gremlin, and is designed for scalability, high availability, and integration with other AWS services. Amazon Neptune is commonly used to deploy graph applications without managing underlying infrastructure. In the context of Semantic Knowledge Graphs, Neptune can function as a hosted triplestore, though its reasoning and semantic capabilities are more limited than those of specialized semantic graph platforms.

## Annotation Property. 

An annotation [*property*](#property) is a property used to attach human-readable or descriptive metadata to ontology elements rather than to define domain semantics. Annotation properties are commonly used for labels, definitions, comments, and documentation, and they do not participate directly in logical reasoning or inference. Unlike *datatype* or *object properties*, annotation properties can be defined for entities other than Individuals which is why they are primarily used for [*metadata*](#metadata) about an *ontology*.

## Apache Hadoop. 

Hadoop is an open-source framework for distributed storage and processing of large-scale datasets across clusters of commodity hardware. It is best known for the Hadoop Distributed File System (HDFS), which provides fault-tolerant storage, and for batch-processing models such as MapReduce. Developed under the Apache Software Foundation, Hadoop was a foundational technology for early big-data architectures. In the context of Semantic Knowledge Graphs, Hadoop is often part of legacy or hybrid data platforms, where semantic models and metadata layers are introduced to impose structure, meaning, and governance over data stored and processed in large-scale distributed systems.

## Apache Jena. 

Apache Jena is an open-source framework for building Semantic Web and Semantic Knowledge Graph applications in Java. It provides APIs and tools for working with RDF graphs, ontologies expressed in OWL, and SPARQL queries and updates. Apache Jena includes components for in-memory and persistent storage, reasoning, inference, and dataset management, as well as the Fuseki SPARQL server for deploying RDF data as web-accessible services. Developed under the Apache Software Foundation, Apache Jena is widely used for prototyping and implementing semantic systems, particularly where tight integration with Java applications is required.

## Apache Kafka. 

Kafka is a distributed event-streaming platform used to publish, store, and process streams of records in a scalable and fault-tolerant manner. Originally developed for high-throughput messaging, Kafka is widely used to support real-time data pipelines, event-driven architectures, and streaming analytics. Data is organized into topics, partitioned for scalability, and consumed by independent applications at their own pace. Developed under the Apache Software Foundation, Kafka plays a central role in modern data architectures. In the context of Semantic Knowledge Graphs, Kafka is often used to ingest events and operational data into semantic pipelines, where streaming data can be enriched with metadata, validated, and integrated with knowledge graphs in near real time.

## Axiom

A logical expression that defines a class. We call these axioms because in logic an axiom is a logical expression asserted to be true without proof. Similarly, in OWL axioms are defined by the user and the reasoner then uses them to validate the model and to infer additional information based on the axioms.

## Backward Chaining

A rule-based system is 1) a collection of facts (a [*knowledge base*](#knowledge-base)) about the domain 2) a collection of rules and 3) an inference engine. The inference engine is the reasoning engine that executes the rules. There are two types of reasoning: [*forward chaining*](#forward-chaining) and backward chaining. Backward chaining starts from a goal or query and works backward, looking for rules whose consequents match the goal and then attempting to prove their antecedents. This approach is goal-driven and is commonly used when answering specific questions. [*Prolog*](Prolog) is a widely used language that primarily uses backward chaining.

## BFO (Basic Formal Ontology) 

BFO is a top-level ontology that provides a small, domain-independent set of categories intended to support the consistent integration of more specialized ontologies. It distinguishes fundamental types of entities—such as continuants and occurrents—and provides high-level principles for modeling objects, processes, qualities, and relations in a logically rigorous way. BFO is widely used in scientific and biomedical ontology development and is a core ontology within the OBO Foundry ecosystem. In the context of Semantic Knowledge Graphs, BFO is sometimes adopted as an upper ontology to promote interoperability and modeling discipline, though its abstract nature can make it less suitable for direct use in application-oriented or enterprise-focused semantic systems without additional adaptation.


## Bounded Context

a concept from [*Domain-Driven Design (DDD)*](#domain-driven-design-ddd) that defines a clear boundary within which a particular domain model, vocabulary, and set of assumptions are valid and consistently used. Within a bounded context, terms have precise meanings and models are internally coherent, while the same terms may have different meanings in other contexts. By explicitly defining these boundaries, bounded contexts reduce ambiguity, limit coupling between systems, and enable teams to evolve models independently while integrating with other contexts through well-defined interfaces or translation mechanisms.

## Class

A class in the Web Ontology Language (OWL) represents a set of individuals that share common characteristics. It's analogous to a category or a type, like Person or City, and is used to group entities with similar properties. OWL classes form the backbone of an ontology's logical structure and support reasoning about class membership and relationships. The semantics for an OWL class are the same as the semantics for a set in logic and set theory.

## Conceptual Model

an abstract representation of a domain that captures the key concepts, relationships, and constraints independent of any technical implementation. A conceptual model focuses on what exists in the domain and how those elements relate, rather than how they are stored, processed, or implemented in software. In semantic systems, conceptual models are often expressed using ontology constructs such as classes and relationships, and they serve as a stable foundation for downstream design, implementation, and integration activities.

## Data Product

A data product is an organizationally owned data artifact, produced and maintained by a domain, that is intentionally designed for consumption, governed by explicit policies, and exposed through one or more standardized interfaces.

## Datatype Property

A datatype property is a [*property*](#property) whose values are [*literals*](#literal), such as strings, numbers, dates, or other concrete data values defined by XML Schema datatypes. Datatype properties are typically used to represent attributes or descriptive fields of a resource, such as names, identifiers, or timestamps.

## Design Model

a more detailed and technically oriented representation derived from a conceptual model, specifying how domain concepts and relationships will be realized in a concrete system. A design model incorporates implementation-relevant details such as constraints, validation rules, data shapes, and integration considerations, while still remaining independent of specific runtime code. In semantic knowledge graph development, the design model often refines OWL-based conceptual models using technologies such as SHACL and SPARQL to support data validation, quality checks, and system interoperability.

## Domain-Driven Design (DDD)

Domain-Driven Design (DDD) is a software design approach that emphasizes modeling software systems around the core business domain and the concepts used by domain experts. DDD promotes the development of a shared, precise vocabulary (known as the ubiquitous language) that is consistently reflected in models, code, and documentation. By structuring systems around bounded contexts and aligning *technical design* with domain semantics, DDD aims to manage complexity, improve communication between technical and non-technical stakeholders, and support the long-term evolution of large, complex systems.

## Enrichment

the process of augmenting existing data with additional meaning, structure, or inferred knowledge beyond what was explicitly provided at ingestion time. In semantic systems, enrichment commonly includes activities such as reasoning to derive implicit facts, linking entities to external *vocabularies* or datasets, adding classifications, tags, or [*metadata*](#metadata), and generating embeddings or other analytical features. Enrichment increases the value, usability, and analytical power of a knowledge graph without requiring changes to the original source data.

## Entity

Anything in the ontology. A Class, Property, or Individual. Note: not the same as in Entity/Relation modeling.

## Forward chaining

Forward chaining starts from known facts in the [*knowledge base*](#knowledge-base) and repeatedly applies [*rules*](#rule) whose antecedents are satisfied, adding their consequents as new facts. This approach is data-driven and is often used when all possible inferences are to be derived from a knowledge base. The Semantic Web Rule system (SWRL) utilizes forward chaining and is part of the [*OWL*](#owl) specification.

## HTML (Hypertext Markup Language)

the standard markup language used to structure and present content on the World Wide Web. HTML represents documents as a hierarchy of elements, such as headings, paragraphs, links, images, and forms, which browsers interpret to render web pages for human users. By combining a simple, declarative syntax with hyperlinks that connect documents across the Web, HTML provides the foundational structure on which web applications and interactive behaviors implemented with scripting languages are built.

## Implementation

the concrete realization of a design model in a working system, where models are instantiated using specific technologies, tools, and configurations. In the context of semantic knowledge graphs, implementation includes activities such as loading data into a triplestore, configuring reasoning and validation engines, integrating with programming languages or APIs, and building data pipelines that populate and maintain the graph. Implementation translates abstract and design-level decisions into executable artifacts that operate within a particular technical environment.

## Individual

An instance of one or more OWL classes. Individuals are analogous to instances in Object-Oriented Programming (OOP) and rows in relational databases.

## IRI (Internationalized Resource Identifier)

a W3C standard identifier used to uniquely name and reference resources in semantic and web-based systems. An IRI is a generalized form of a *URI* that allows the full range of Unicode characters, making it possible to represent identifiers using characters from many natural languages rather than being limited to ASCII. In RDF and related Semantic Web technologies, IRIs are used to identify *classes*, *properties*, [*individuals*](#individual), and *vocabularies* in a globally unambiguous way, enabling data from different sources to be linked and interpreted consistently across systems. An IRI looks similar to a URL. URLs are a type of IRI.

## Knowledge Base

A file or database storage mechanism used to store information modeled in a Very High Level Language such as OWL or Prolog.

## Knowledge Graph

Data stored in a graph data format including *RDF*, *RDF-star*, *property graphs* and [*semantic knowledge graphs*](#semantic-knowledge-graph).

## Labelled Property Graphs

A type of knowledge graph that explicitly models edges in a graph rather than having implicit edges as RDF triples do.

## Lexical Vocabulary

A lexical vocabulary is a curated list of approved terms used to ensure consistency in naming and categorization of a domain. It resolves synonyms, near-duplicates, and ambiguous labels, providing a shared language for both human stakeholders and downstream systems. Lexical vocabularies are typically just called vocabularies; however, vocabulary has a related but different definition in regard to Semantic Knowledge Graphs, hence in this book the term Lexical Vocabulary is used to distinguish from ontology [*vocabulary*](#vocabulary).

## Literal

The most general kind of non-class datatype. What owl:Thing is to classes, rdfs:Literal is to datatypes such as xsd:string and xsd:integer.

## Metadata

data that describes, explains, or provides context about other data, making it easier to understand, manage, and use. Metadata can include information such as meaning, structure, origin, ownership, quality, access rights, and lifecycle status of data assets. In semantic systems, metadata is often modeled explicitly using standard vocabularies, enabling consistent interpretation, governance, discovery, and integration of data across tools, teams, and organizations.

## Mono-hierarchy

A class model that does not use multiple inheritance, where each class has exactly one superclass.

## Multiple inheritance

A model where a class can have more than one superclass. The opposite of a mono-hierarchy.

## Object Property

An object [*property*](#property) is a property whose values are other resources identified by *IRIs*. Object properties are used to model relationships between *entities* in a domain, such as organizational membership, ownership, or part–whole relationships and form the structural backbone of [*Semantic Knowledge Graphs*](#semantic-knowledge-graph).

## OWL

The Web Ontology Language . A W3C standard used to define Conceptual models that are intuitive to users and domain experts and can be used by systems to validate and reason about domains and data. OWL is based on a decidable subset of First Order Logic called Description Logic.

## owl:Nothing

The empty set, the set that has no instances. Every class is a superclass of owl:Nothing. No individual is an instance of owl:Nothing.

## owl:Thing

The set that is a superset of all sets. All *OWL classes* are subclasses of owl:Thing. All individuals are instances of owl:Thing.

## owl:topDataProperty

The [*property*](#property) that all data properties are sub-properties of.

## owl:topObjectProperty

The [*property*](#property) that all object properties are sub-properties of.

## Phase

A significant process, such as “Design Core Ontology Structure” that will often consist of multiple sprints. Also called an Epic in Agile.

## Prefix

A short (2-5 letter) indicator preceding a name with a colon (e.g., owl:Thing). A way of defining a namespace so that IRIs can have the same name but be different objects. Also, allows us to refer to IRIs with short names rather than having to enter the entire IRI.

## Prolog 

Prolog (Programming in Logic) is a declarative programming language based on formal logic, in which programs are expressed as facts and rules and computation is performed through logical inference. Rather than specifying control flow explicitly, Prolog answers queries by applying unification and backtracking to determine whether goals can be satisfied by the defined rules. Prolog has historically been used in artificial intelligence and expert systems. In the context of Semantic Knowledge Graphs, Prolog illustrates a rule-based reasoning approach that contrasts with ontology-based reasoning in OWL, which restricts expressiveness to ensure decidability and predictable reasoning behavior.

## Property

A property is a named relationship or attribute used to describe how resources are connected to one another or to values. In *RDF*, [*SPARQL*](#sparql) and [*OWL*](#owl), properties are used as predicates in *triples* and define the meaning of the link between a subject and an object, allowing data to express structure, relationships, and characteristics in a machine-interpretable way. In OWL there are 3 types of properties: 1) *Datatype properties*, 2) *Object properties*, and 3) *Annotation properties*.

## RDF (Resource Description Framework)

a *W3C* standard data model for representing information about resources in a machine-readable, graph-based form. RDF expresses knowledge as simple statements called triples, each consisting of a subject, a predicate, and an object, which together form a directed graph rather than a table or tree. Resources and relationships are identified using *Internationalized Resource Identifiers (IRIs)*, which enables unambiguous identification and linking of data across systems and domains. By using this uniform graph model, RDF supports data integration, extensibility, and interoperability on the Web, allowing independently created datasets to be combined and queried consistently without requiring a shared physical schema.

## Regular expression

A pattern matching language in most programming languages, SPARQL, and other tools that can both match patterns and transform matched data into different patterns.

## Rule

A rule is a formal statement that specifies how new information can be derived from existing information. It is typically written in the form “if antecedent, then consequent.” The antecedent (also called the left-hand side or condition) is a set of one or more expressions that must be satisfied for the rule to apply. The consequent (also called the right-hand side or conclusion) is the expression or assertion that is inferred when the antecedent holds. A rule captures a piece of domain logic: whenever these conditions are true, this conclusion must also be true. Rules are evaluated by an automated reasoner called the *inference engine*. An inference engine can support [*forward chaining*](#forward-chaining), [*backward chaining*](#backward-chaining), or both.

## Semantic Knowledge Graph

A knowledge graph is a structure that represents knowledge as a graph, also known as a Semantic Network. Knowledge graphs can include *RDF* graphs, *property graphs*, and Semantic Knowledge Graphs. A Semantic Knowledge Graph is an RDF graph that utilizes *OWL ontologies* to define the schemas of the graph.

## SHACL

Shapes Constraint Language. A W3C standard to define data integrity constraints and to analyze knowledge graphs and report where they violate integrity constraints.

## SPARQL

SPARQL Protocol and RDF Query Language. A W3C standard graph query language to query knowledge graphs.

## Sprint

Agile term for a short, time-boxed period (2–3 weeks).

## Story

A specific user-driven requirement. Stories have the form: “A <kind of user> needs <feature>  to <achieve some goal>  E.g., “A customer service representative needs to see all flights between two cities sorted by price to provide customers with options.”

## Streaming format

A model to map OWL entities to a text description that can be saved in a file. The most popular streaming format for OWL is Turtle. Other streaming formats include RDF/XML, JSON-LD, and OWL Functional Syntax.

## SWRL

Semantic Web Rule Language. A very powerful forward chaining rule language that is an extension of OWL. Some concepts that can’t be modeled in OWL can be modeled in SWRL. The classic example is modeling the concept of an uncle or aunt.

## TBox

The conceptual level of a Semantic Knowledge Graph. The classes, properties, axioms, and rules. The T stands for Terminology because this level defines the terminology of a domain rather than the specific data in the domain.

## Transformation

A SPARQL query or other tool that matches a pattern in the knowledge graph and transforms it into another pattern. E.g., find all English labels and generate Spanish labels with the equivalent meaning.

## URI (Uniform Resource Identifier)

a standardized identifier used to uniquely identify resources on the Web. A URI is a character string with a defined syntax that can name or locate a resource, including web pages, documents, services, or abstract concepts. URIs provide the foundational identification mechanism of the Web and Semantic Web, enabling resources to be referenced consistently and linked across systems, regardless of whether the identifier directly resolves to a network location. URIs are a type of *IRI*. URIs were defined before IRIs and hence it is common for documentation to refer to URIs. However, the preferred term now is IRI.

## URL (Uniform Resource Locator)

a specific type of *IRI* that identifies a resource by describing both its location and the protocol used to access it. A URL typically includes a scheme such as http, https, or ftp, followed by a network address and optional path, query, or fragment components, allowing software to retrieve the identified resource. While all URLs are IRIs, not all IRIs are URLs, since some IRIs serve only as names without implying a retrievable location.

## Vocabulary

An ontology designed to be reusable, ideally curated by some professional organization. E.g., *Simple Knowledge Organization System (SKOS), Dublin Core, Gist, FINBO*. There are three kinds of ontology vocabularies: 1) *Upper Models* are ontologies designed to serve as a common starting point for all ontologies in an organization or community. Example upper models are the Basic Formal Ontology (BFO)  and the Simple Upper Level Ontology (SULO)  2) Technical or horizontal vocabularies define models for technical domains that span domains such as PROV for data provenance. 3) Domain or vertical ontologies define reusable models for a domain or industry. Examples are SNOMED for Healthcare and FIBO for financial services.

## W3C (World Wide Web Consortium)

the international standards organization responsible for developing and maintaining the core technical standards of the Web. Founded by Tim Berners-Lee, the W3C brings together industry, academic, and public-sector members to create open, consensus-based specifications such as *HTML, RDF, OWL*, and [*SPARQL*](#sparql). Its mission is to ensure the long-term growth and interoperability of the Web by defining standards that promote openness, accessibility, and compatibility across platforms, tools, and organizations.
