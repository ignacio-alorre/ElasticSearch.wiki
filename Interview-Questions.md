<u>**How does Elasticsearch work?**</u><br>
Indexing Documents to the Repository. During an indexing operation, Elasticsearch converts raw data such as log files or message files into internal documents and stores them in a basic data structure similar to a JSON object. Simply do an HTTP POST that transmits your document as a simple JSON object.

<u>**What is Kibana?**</u><br>
Kibana is an open source data visualization plugin for Elasticsearch. It provides visualization capabilities on top of the content indexed on an Elasticsearch cluster. Users can create bar, line and scatter plots, or pie charts and maps on top of large volumes of data.

<u>**Why is NRT applied to Elasticsearch?**</u><br>
In Elasticsearch NRT stands for Near Real Time Search platform. Elasticsearch is a near real-time search platform. What this means is there is a slight latency (normally one second) from the time you index a document until the time it becomes searchable.

<u>**What is a Cluster in Elasticsearch?**</u><br>
A cluster is a collection of one or more nodes (servers) that together holds your entire data and provides federated indexing and search capabilities across all nodes. A cluster is identified by a unique name which by default is “elasticsearch”. This name is important because a node can only be part of a cluster if the node is set up to join the cluster by its name.

<u>**What is Node in Elasticsearch?**</u><br>
A node is a single server that is part of your cluster, stores your data, and participates in the cluster’s indexing and search capabilities. Just like a cluster, a node is identified by a name which by default is a random Universally Unique IDentifier (UUID) that is assigned to the node at startup.

<u>**What is Index in Elasticsearch?**</u><br>
* An index is a collection of documents that have somewhat similar characteristics. For example, you can have an index for customer data, another index for a product catalog, and yet another index for order data.

* An index is identified by a name (that must be all lowercase) and this name is used to refer to the index when performing search, update, and delete operations against the documents in it.

<u>**What is Document in Elasticsearch?**</u><br>
A document is a basic unit of information that can be indexed. For example, you can have a document for a single customer, another document for a single product, and yet another for a single order. This document is expressed in JSON (JavaScript Object Notation) which is a ubiquitous internet data interchange format.

<u>**What are Shards in Elasticsearch and Explain the concept?**</u><br>
An index can potentially store a large amount of data that can exceed the hardware limits of a single node. For example, a single index of a billion documents taking up 1TB of disk space may not fit on the disk of a single node or may be too slow to serve search requests from a single node alone.

To solve this problem, Elasticsearch provides the ability to subdivide your index into multiple pieces called shards. When you create an index, you can simply define the number of shards that you want. Each shard is in itself a fully-functional and independent “index” that can be hosted on any node in the cluster.

<u>**What are the benefits of Sharding in Elasicsearch?**</u><br>
Sharding is important for two primary reasons:
* It allows you to horizontally split/scale your content volume
* It allows you to distribute and parallelize operations across shards (potentially on multiple nodes) thus increasing performance/throughput

<u>**What are Replicas and Explain what do you understand?**</u><br>
In a network/cloud environment where failures can be expected any time, it is very useful and highly recommended to have a failover mechanism in case a shard/node somehow goes offline or disappears for whatever reason.

To this end, Elasticsearch allows you to make one or more copies of your index’s shards into what are called replica shards, or replicas for short.

<u>**What are the benefits of Replicas in Elasticsearch?**</u><br>
Replication is important for two primary reasons:

* It provides high availability in case a shard/node fails. For this reason, it is important to note that a replica shard is never allocated on the same node as the original/primary shard that it was copied from.
* It allows you to scale out your search volume/throughput since searches can be executed on all replicas in parallel.

<u>**How do you interact with Cluster in Elasticsearch?**</u><br>
Elasticsearch provides a very comprehensive and powerful REST API that you can use to interact with your cluster.

<u>**What are the benefits of REST API’s in Elasticsearch?**</u><br>
There are many benefits of using REST API’s in Elasticsearch, they are:

* Check your cluster, node, and index health, status, and statistics
* Administer your cluster, node, and index data and metadata
* Perform CRUD (Create, Read, Update, and Delete) and search operations against your indexes
* Execute advanced search operations such as paging, sorting, filtering, scripting, aggregations, and many others

<u>**How do you create an Index in Elasticsearch?**</u><br>
Now let’s create an index named “customer” and then list all the indexes again:

```js
PUT /customer?pretty
GET /_cat/indices?v
```

The first command creates the index named “customer” using the PUT verb. We simply append pretty to the end of the call to tell it to pretty-print the JSON response (if any). The second command is just to verify the new index is present.

<u>**How do you delete an Index?**</u><br>
Now let’s delete the index that we just created and then list all the indexes again:

```js
DELETE /customer?pretty
GET /_cat/indices?v
```

<u>**How many types of Configuration files are there in Elasticsearch?**</u><br>
Elasticsearch has three configuration files:

* elasticsearch.yml for configuring Elasticsearch
* jvm.options for configuring Elasticsearch JVM settings
* log4j2.properties for configuring Elasticsearch logging

These files are located in the config directory, whose default location depends on whether or not the installation is from an archive distribution (tar.gz or zip) or a package distribution (Debian or RPM packages).

<u>**What are breaking changes in Elasticsearch?**</u><br>
You need to be aware of when migrating your application from one version of Elasticsearch to another.

As a general rule:

* Migration between minor versions – e.g. 6.x to 6.y – can be performed by upgrading one node at a time.
* Migration between consecutive major versions – e.g. 5.x to 6.x – requires a full cluster restart.
* Migration between non-consecutive major versions – e.g. 2.x to 6.x – is not supported.

<u>**What is Single document APIs in Elasticsearch?**</u><br>

Index API, Get API, Delete API, Update API

<u>**What are Multi-document APIs?**</u><br>

Multi Get API, Bulk API, Delete By Query API, Update By Query API, Reindex API

<u>**What is Routing in Elasticsearch?**</u><br>

When executing a search, it will be broadcast to all the index/indices shards (round robin between replicas). Which shards will be searched on can be controlled by providing the routing parameter.

<u>**What are Aggregations?**</u><br>

The aggregation’s framework helps provide aggregated data based on a search query. It is based on simple building blocks called aggregations, that can be composed in order to build complex summaries of the data.

An aggregation can be seen as a unit-of-work that builds analytic information over a set of documents. The context of the execution defines what this document set is (e.g. a top-level aggregation executes within the context of the executed query/filters of the search request).

<u>**What are the different types of aggregations in Elasticsearch?**</u><br>
There are many different types of aggregations, each with its own purpose and output.

* Metric – Aggregations that keep track and compute metrics over a set of documents.
* Matrix – A family of aggregations that operate on multiple fields and produce a matrix result based on the values extracted from the requested document fields. Unlike metric and bucket aggregations, this aggregation family does not yet support scripting.
* Pipeline – Aggregations that aggregate the output of other aggregations and their associated metrics

<u>**What are Indices APIs?**</u><br>
The indices APIs are used to manage individual indices, index settings, aliases, mappings, and index templates.

<u>**What is cat API in Elasticsearch?**</u><br>
All the cat commands accept a query string parameter help to see all the headers and info they provide, and the /_cat command alone lists all the available commands.

<u>**What are the different cat commands available in Elasticsearch cat API?**</u><br>
The different commands available in cat APIs are:

* cat aliases, cat allocation, cat count, cat fielddata
* cat health, cat indices, cat master, cat nodeattrs
* cat nodes, cat pending tasks, cat plugins, cat recovery
* cat repositories, cat thread pool, cat shards, cat segments
* cat snapshots, cat templates

<u>**What is Query DSL in Elasticsearch?**</u><br>
Elasticsearch provides a full Query DSL (Domain Specific Language) based on JSON to define queries. Think of the Query DSL as an AST (Abstract Syntax Tree) of queries, consisting of two types of clauses:

* **Leaf query clauses** – Leaf query clauses look for a particular value in a particular field, such as the match, term or range queries. These queries can be used by themselves.

* **Compound query clauses** – Compound query clauses wrap other leaf or compound queries and are used to combine multiple queries in a logical fashion (such as the bool or dis_max query), or to alter their behavior (such as the constant_score query).

<u>**What is Ingest Node?**</u><br>
Use an ingest node to pre-process documents before the actual document indexing happens. The ingest node intercepts bulk and index requests, it applies transformations, and it then passes the documents back to the index or bulk APIs.

<u>** What are the different types of X-Pack APIs?**</u><br>
X-Pack APIs – X-Pack exposes REST APIs that are used by the UI components and can be called directly to configure and access X-Pack features.

* Info API
* Graph Explore API
* Machine Learning APIs
* Security APIs
* Watcher APIs
* Migration APIs

<u>**What are the different types of X-Pack Commands?**</u><br>
X-Pack includes commands that help you configure security:

* certgen
* certutil
* migrate
* saml-metadata
* setup-passwords
* syskeygen
* users

<u>**What is Explore API in Elasticsearch?**</u><br>
The Graph explore API enables you to extract and summarize information about the documents and terms in your Elasticsearch index.

<u>**What is Migration APIs in Elasticsearch?**</u><br>
The migration APIs simplify upgrading X-Pack indices from one version to another.

* Migration Assistance API
* Migration Upgrade API
* Deprecation Info APIs

<u>****</u><br>
<u>****</u><br>
<u>****</u><br>
<u>****</u><br>
<u>****</u><br>
<u>****</u><br>