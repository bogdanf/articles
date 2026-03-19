# Build a Vector + Knowledge-Graph Retriever in Oracle Database 26ai

Most retrieval demos stop at one idea: split documents into chunks, embed each chunk, run a nearest-neighbor query, and hand the top rows to the LLM.

That works, but it is too blunt for many real questions.

If a user asks about a very specific entity, a short fact, or a sentence-sized concept, the best semantic match may be smaller than the chunk you actually want to return. A better design is to search across several semantic surfaces at once, then use graph structure to walk back to the larger chunk that should be shown to the model.

That is the pattern this tutorial builds in Oracle Database 26ai:

- Store full chunks.
- Also store smaller graph nodes such as atomic facts, small chunks, and key elements.
- Search all of them with vectors.
- Use the graph to map the winning hit back to the parent chunk.

The result is a retriever that behaves like vector search, but with the precision and provenance of a knowledge graph.

## What we will build

We will build a tiny retrieval system over three real books:

- *Pride and Prejudice*
- *Moby-Dick*
- *Frankenstein*

Each document chunk will produce a mini graph that looks like this:

```text
(chunk) --HAS_ATOMIC_FACT--> (atomic_fact) --HAS_KEY_ELEMENT--> (key_element)
   |
   +--HAS_SMALL_CHUNK-----> (small_chunk)
```

The important design choice is this:

- The semantic match may happen on `atomic_fact`, `small_chunk`, or `key_element`.
- The returned context is still the parent `chunk`.

That is what makes this more than "just another vector table".

## Why Oracle Database 26ai fits this pattern

Oracle Database 26ai gives you the main building blocks in SQL:

- `VECTOR` for storing embeddings.
- `TO_VECTOR` for constructing vectors in SQL.
- `VECTOR_DISTANCE` for similarity scoring.
- `CREATE PROPERTY GRAPH` for defining a graph over relational objects.
- `GRAPH_TABLE` for matching graph patterns and returning them as rows.

That last point matters. `GRAPH_TABLE` means graph matches are not trapped inside a graph-only runtime. They come back as ordinary rows that you can join to ordinary relational tables. That makes vector + graph retrieval feel natural in SQL.

## The loading pattern

The ingestion flow in this tutorial uses a pragmatic pattern that scales well from prototypes to real systems:

1. Build a mini graph per document chunk in memory.
2. Insert all vertices into one base vertex table.
3. Insert all edges into one base edge table.
4. Expose typed materialized views on top of those base tables.
5. Build the property graph from those views.

This is slightly more verbose than creating one table per node type up front, but it keeps ingestion simple and uniform. New node types can be added later without redesigning the entire loader.

## Step 1: Create the relational schema

We start with two base tables: one for vertices and one for edges.

```sql
CREATE TABLE books_vertex_table (
    id             VARCHAR2(64) NOT NULL,
    type           VARCHAR2(30) NOT NULL,
    source         VARCHAR2(50) NOT NULL,
    chunk_text     CLOB NOT NULL,
    embedding      VECTOR(4, FLOAT32) NOT NULL,
    display_prefix VARCHAR2(100),
    display_link   VARCHAR2(500),
    display_title  VARCHAR2(200),
    file_location  VARCHAR2(200),
    last_ingested  TIMESTAMP DEFAULT SYSTIMESTAMP,
    CONSTRAINT books_vertex_pk PRIMARY KEY (id, type)
);

CREATE TABLE books_edge_table (
    id           VARCHAR2(64) PRIMARY KEY,
    src_id       VARCHAR2(64) NOT NULL,
    src_type     VARCHAR2(30) NOT NULL,
    dst_id       VARCHAR2(64) NOT NULL,
    dst_type     VARCHAR2(30) NOT NULL,
    relationship VARCHAR2(30) NOT NULL,
    CONSTRAINT books_edge_src_fk
        FOREIGN KEY (src_id, src_type)
        REFERENCES books_vertex_table (id, type)
        ON DELETE CASCADE,
    CONSTRAINT books_edge_dst_fk
        FOREIGN KEY (dst_id, dst_type)
        REFERENCES books_vertex_table (id, type)
        ON DELETE CASCADE
);
```

### Why this schema looks like this

`books_vertex_table` stores every node type in one place:

- `chunk`
- `atomic_fact`
- `small_chunk`
- `key_element`

The `(id, type)` composite key matters because the graph uses multiple node types. It avoids accidental collisions across types and makes edge references explicit.

`embedding VECTOR(4, FLOAT32)` uses a tiny four-dimensional vector only because this tutorial uses a deterministic toy embedding function. In a real system you would use a much larger dimension from an actual embedding model.

`books_edge_table` is intentionally generic. It stores source node, destination node, and relationship name. That is enough to materialize a property graph later.

## Step 2: Create typed materialized views

We now carve the generic vertex and edge tables into typed views that are easier to use in the graph definition.

```sql
CREATE MATERIALIZED VIEW books_vertices_chunk
REFRESH ON DEMAND
AS
SELECT
    id,
    type,
    source,
    chunk_text AS content,
    embedding,
    display_prefix,
    display_link,
    display_title,
    file_location,
    last_ingested
FROM books_vertex_table
WHERE type = 'chunk';

CREATE MATERIALIZED VIEW books_vertices_af
REFRESH ON DEMAND
AS
SELECT
    id,
    type,
    chunk_text AS content,
    embedding
FROM books_vertex_table
WHERE type = 'atomic_fact';

CREATE MATERIALIZED VIEW books_vertices_sc
REFRESH ON DEMAND
AS
SELECT
    id,
    type,
    chunk_text AS content,
    embedding
FROM books_vertex_table
WHERE type = 'small_chunk';

CREATE MATERIALIZED VIEW books_vertices_ke
REFRESH ON DEMAND
AS
SELECT
    id,
    type,
    chunk_text AS content,
    embedding
FROM books_vertex_table
WHERE type = 'key_element';

CREATE MATERIALIZED VIEW books_edges_haf
REFRESH ON DEMAND
AS
SELECT *
FROM books_edge_table
WHERE relationship = 'HAS_ATOMIC_FACT';

CREATE MATERIALIZED VIEW books_edges_hsc
REFRESH ON DEMAND
AS
SELECT *
FROM books_edge_table
WHERE relationship = 'HAS_SMALL_CHUNK';

CREATE MATERIALIZED VIEW books_edges_hke
REFRESH ON DEMAND
AS
SELECT *
FROM books_edge_table
WHERE relationship = 'HAS_KEY_ELEMENT';
```

### Why use materialized views?

This pattern gives you a clean separation:

- Ingestion stays simple because it writes to two generic base tables.
- The graph stays readable because it uses typed views with stable shapes.

Because these materialized views use `REFRESH ON DEMAND`, you refresh them explicitly after loading new data.

## Step 3: Create the property graph

Now define the graph over those typed views.

```sql
CREATE OR REPLACE PROPERTY GRAPH books_graph
  VERTEX TABLES (
    books_vertices_chunk
      KEY (id, type)
      LABEL chunk
      PROPERTIES (
        id,
        type,
        source,
        content,
        display_prefix,
        display_link,
        display_title,
        file_location,
        last_ingested
      ),

    books_vertices_af
      KEY (id, type)
      LABEL atomic_fact
      PROPERTIES (id, type, content),

    books_vertices_sc
      KEY (id, type)
      LABEL small_chunk
      PROPERTIES (id, type, content),

    books_vertices_ke
      KEY (id, type)
      LABEL key_element
      PROPERTIES (id, type, content)
  )
  EDGE TABLES (
    books_edges_haf
      KEY (id)
      SOURCE KEY (src_id, src_type) REFERENCES books_vertices_chunk (id, type)
      DESTINATION KEY (dst_id, dst_type) REFERENCES books_vertices_af (id, type)
      LABEL has_atomic_fact
      NO PROPERTIES,

    books_edges_hsc
      KEY (id)
      SOURCE KEY (src_id, src_type) REFERENCES books_vertices_chunk (id, type)
      DESTINATION KEY (dst_id, dst_type) REFERENCES books_vertices_sc (id, type)
      LABEL has_small_chunk
      NO PROPERTIES,

    books_edges_hke
      KEY (id)
      SOURCE KEY (src_id, src_type) REFERENCES books_vertices_af (id, type)
      DESTINATION KEY (dst_id, dst_type) REFERENCES books_vertices_ke (id, type)
      LABEL has_key_element
      NO PROPERTIES
  );
```

### What this graph definition is doing

`CREATE PROPERTY GRAPH` does not copy data into a separate graph store. It defines a graph layer over existing relational objects.

Each `VERTEX TABLES` entry says:

- which relational object contains a vertex type
- what the vertex key is
- what label the graph should use
- which columns become graph properties

Each `EDGE TABLES` entry says:

- which relational object contains an edge type
- how source and destination keys map to vertices
- what edge label the graph should use

This is why the earlier choice of stable keys in the base tables matters so much.

## Step 4: Prepare a real, small dataset

To keep the tutorial reproducible, we will hard-code structured extraction output instead of calling an LLM.

The data is synthetic in structure, but it is about real books and real concepts.

```python
from dataclasses import dataclass
import array
import hashlib
import math
import re
import uuid

import networkx as nx
import oracledb


@dataclass
class BookChunk:
    display_prefix: str
    display_link: str
    display_title: str
    source: str
    file_location: str
    chunk_content: str
    atomic_facts: list[dict]


BOOKS = [
    BookChunk(
        display_prefix="Project Gutenberg",
        display_link="https://www.gutenberg.org/ebooks/1342",
        display_title="Pride and Prejudice",
        source="BOOKS_DEMO",
        file_location="pride-and-prejudice.txt",
        chunk_content=(
            "Pride and Prejudice follows Elizabeth Bennet as she navigates "
            "marriage, class, and first impressions in Regency England. "
            "Mr. Darcy and Elizabeth Bennet must overcome pride and "
            "misunderstanding before they can understand each other clearly."
        ),
        atomic_facts=[
            {
                "content": (
                    "Pride and Prejudice follows Elizabeth Bennet as she "
                    "navigates marriage and class expectations in Regency England."
                ),
                "key_elements": [
                    "elizabeth bennet",
                    "marriage",
                    "class",
                    "regency england",
                ],
            },
            {
                "content": (
                    "Mr. Darcy and Elizabeth Bennet's misunderstandings drive "
                    "the novel's critique of pride and first impressions."
                ),
                "key_elements": [
                    "mr. darcy",
                    "pride",
                    "first impressions",
                    "misunderstanding",
                ],
            },
        ],
    ),
    BookChunk(
        display_prefix="Project Gutenberg",
        display_link="https://www.gutenberg.org/ebooks/2701",
        display_title="Moby-Dick",
        source="BOOKS_DEMO",
        file_location="moby-dick.txt",
        chunk_content=(
            "Moby-Dick follows Ishmael aboard the Pequod as Captain Ahab "
            "obsessively hunts the white whale. The novel combines maritime "
            "labor, fate, and obsession on the open sea."
        ),
        atomic_facts=[
            {
                "content": (
                    "Moby-Dick follows Ishmael aboard the Pequod during "
                    "Captain Ahab's obsessive pursuit of the white whale."
                ),
                "key_elements": [
                    "ishmael",
                    "pequod",
                    "captain ahab",
                    "white whale",
                ],
            },
            {
                "content": (
                    "The novel connects maritime labor, fate, and obsession "
                    "on the open sea."
                ),
                "key_elements": [
                    "maritime labor",
                    "fate",
                    "obsession",
                    "sea",
                ],
            },
        ],
    ),
    BookChunk(
        display_prefix="Project Gutenberg",
        display_link="https://www.gutenberg.org/ebooks/84",
        display_title="Frankenstein",
        source="BOOKS_DEMO",
        file_location="frankenstein.txt",
        chunk_content=(
            "Frankenstein follows Victor Frankenstein, who creates life and "
            "then confronts responsibility, isolation, and the consequences "
            "of unchecked ambition. The creature's suffering turns the novel "
            "into a study of science, creation, and moral failure."
        ),
        atomic_facts=[
            {
                "content": (
                    "Frankenstein follows Victor Frankenstein after he "
                    "creates life and confronts responsibility for that act."
                ),
                "key_elements": [
                    "victor frankenstein",
                    "creation of life",
                    "responsibility",
                ],
            },
            {
                "content": (
                    "The novel studies science, creation, isolation, and moral "
                    "failure through the creature's suffering."
                ),
                "key_elements": [
                    "science",
                    "creation",
                    "isolation",
                    "moral failure",
                ],
            },
        ],
    ),
]
```

## Step 5: Use a deterministic toy embedding function

For a tutorial, reproducibility matters more than realism. The code below uses a tiny hand-built embedding function so you can reason about the distances.

The four dimensions are:

- dimension 0: romance / character relations
- dimension 1: sea / voyage / obsession
- dimension 2: science / creation
- dimension 3: social conflict / responsibility

```python
LEXICON = {
    "elizabeth": [1.0, 0.0, 0.0, 0.6],
    "darcy": [0.8, 0.0, 0.0, 0.4],
    "marriage": [0.9, 0.0, 0.0, 0.8],
    "class": [0.4, 0.0, 0.0, 1.0],
    "regency": [0.6, 0.0, 0.0, 0.5],
    "pride": [0.6, 0.0, 0.0, 0.5],
    "impressions": [0.4, 0.0, 0.0, 0.3],
    "moby": [0.0, 0.8, 0.0, 0.1],
    "ahab": [0.0, 1.0, 0.0, 0.3],
    "whale": [0.0, 1.0, 0.0, 0.1],
    "pequod": [0.0, 0.9, 0.0, 0.1],
    "maritime": [0.0, 0.7, 0.0, 0.1],
    "sea": [0.0, 0.8, 0.0, 0.1],
    "obsession": [0.0, 0.5, 0.0, 0.7],
    "victor": [0.0, 0.0, 1.0, 0.2],
    "frankenstein": [0.0, 0.0, 0.9, 0.2],
    "creature": [0.0, 0.0, 0.9, 0.4],
    "creation": [0.0, 0.0, 1.0, 0.2],
    "science": [0.0, 0.0, 0.8, 0.2],
    "life": [0.0, 0.0, 0.7, 0.1],
    "isolation": [0.0, 0.0, 0.4, 0.8],
    "responsibility": [0.0, 0.0, 0.3, 0.8],
}


def demo_embed(text: str) -> list[float]:
    text = text.lower()
    vector = [0.0, 0.0, 0.0, 0.0]
    for token, weights in LEXICON.items():
        if token in text:
            vector = [a + b for a, b in zip(vector, weights)]
    if sum(vector) == 0:
        vector = [0.1, 0.1, 0.1, 0.1]
    norm = math.sqrt(sum(x * x for x in vector))
    return [x / norm for x in vector]
```

Replace this with a real embedding model later. The rest of the pipeline stays the same.

## Step 6: Build a mini graph per chunk

This is the key ingestion idea. Each document chunk becomes a graph:

- one `chunk` node
- several `small_chunk` nodes
- several `atomic_fact` nodes
- several `key_element` nodes

```python
def md5_id(text: str) -> str:
    return hashlib.md5(text.encode("utf-8")).hexdigest()


def split_small_chunks(text: str) -> list[str]:
    return [
        part.strip()
        for part in re.split(r"(?<=[.!?])\s+", text.strip())
        if part.strip()
    ]


def make_mini_graph(book: BookChunk) -> nx.DiGraph:
    g = nx.DiGraph()

    chunk_id = md5_id(book.chunk_content)
    g.add_node(
        chunk_id,
        id=chunk_id,
        text=book.chunk_content,
        type="chunk",
        display_prefix=book.display_prefix,
        display_link=book.display_link,
        display_title=book.display_title,
        file_location=book.file_location,
    )

    for sentence in split_small_chunks(book.chunk_content):
        sc_id = md5_id(sentence) + "sc"
        g.add_node(sc_id, id=sc_id, text=sentence, type="small_chunk")
        g.add_edge(chunk_id, sc_id, relationship="HAS_SMALL_CHUNK")

    for af in book.atomic_facts:
        af_id = md5_id(af["content"]) + "af"
        g.add_node(af_id, id=af_id, text=af["content"], type="atomic_fact")
        g.add_edge(chunk_id, af_id, relationship="HAS_ATOMIC_FACT")

        for ke in af["key_elements"]:
            ke_id = md5_id(ke) + "ke"
            g.add_node(ke_id, id=ke_id, text=ke, type="key_element")
            g.add_edge(af_id, ke_id, relationship="HAS_KEY_ELEMENT")

    return g
```

### Why build the graph this way?

This design gives the retriever several different landing points:

- a broad topic can hit the chunk
- a sentence-like question can hit a small chunk
- a precise claim can hit an atomic fact
- an entity or noun phrase can hit a key element

All of those routes still map back to the same parent chunk.

## Step 7: Upload vertices and edges

The loader below writes the mini graph into the two base tables.

One small but useful choice is that chunk nodes are embedded on `display_title`, not full chunk text. That makes the chunk embedding a higher-level topic anchor, while small nodes carry the detailed semantics.

```python
def upload_mini_graph(conn, mini_g: nx.DiGraph, source: str) -> None:
    node_rows = []
    texts_for_embedding = []

    for node_id, attrs in mini_g.nodes(data=True):
        if attrs["type"] == "chunk":
            text_for_embedding = attrs["display_title"]
        else:
            text_for_embedding = attrs["text"]

        node_rows.append((node_id, attrs, text_for_embedding))
        texts_for_embedding.append(text_for_embedding)

    embeddings = [array.array("f", demo_embed(text)) for text in texts_for_embedding]

    with conn.cursor() as cur:
        for (node_id, attrs, _), embedding in zip(node_rows, embeddings):
            cur.execute(
                """
                INSERT INTO books_vertex_table (
                    id,
                    type,
                    source,
                    chunk_text,
                    embedding,
                    display_prefix,
                    display_link,
                    display_title,
                    file_location,
                    last_ingested
                ) VALUES (
                    :id,
                    :type,
                    :source,
                    :chunk_text,
                    :embedding,
                    :display_prefix,
                    :display_link,
                    :display_title,
                    :file_location,
                    SYSTIMESTAMP
                )
                """,
                {
                    "id": node_id,
                    "type": attrs["type"],
                    "source": source,
                    "chunk_text": attrs["text"],
                    "embedding": embedding,
                    "display_prefix": attrs.get("display_prefix"),
                    "display_link": attrs.get("display_link"),
                    "display_title": attrs.get("display_title"),
                    "file_location": attrs.get("file_location"),
                },
            )

        for src, dst, edge_attrs in mini_g.edges(data=True):
            cur.execute(
                """
                INSERT INTO books_edge_table (
                    id,
                    src_id,
                    src_type,
                    dst_id,
                    dst_type,
                    relationship
                ) VALUES (
                    :id,
                    :src_id,
                    :src_type,
                    :dst_id,
                    :dst_type,
                    :relationship
                )
                """,
                {
                    "id": str(uuid.uuid4()),
                    "src_id": src,
                    "src_type": mini_g.nodes[src]["type"],
                    "dst_id": dst,
                    "dst_type": mini_g.nodes[dst]["type"],
                    "relationship": edge_attrs["relationship"],
                },
            )

    conn.commit()
```

After loading, refresh the materialized views:

```python
def refresh_materialized_views(conn) -> None:
    with conn.cursor() as cur:
        cur.execute(
            """
            BEGIN
              DBMS_MVIEW.REFRESH(
                'BOOKS_VERTICES_CHUNK,BOOKS_VERTICES_AF,BOOKS_VERTICES_SC,BOOKS_VERTICES_KE,' ||
                'BOOKS_EDGES_HAF,BOOKS_EDGES_HSC,BOOKS_EDGES_HKE',
                method => 'C'
              );
            END;
            """
        )
    conn.commit()
```

And a tiny runnable wrapper:

```python
def main():
    conn = oracledb.connect(
        user="YOUR_USER",
        password="YOUR_PASSWORD",
        dsn="YOUR_DSN",
    )

    for book in BOOKS:
        mini_g = make_mini_graph(book)
        upload_mini_graph(conn, mini_g, source=book.source)

    refresh_materialized_views(conn)
    conn.close()


if __name__ == "__main__":
    main()
```

## Step 8: Inspect the graph before doing retrieval

Before mixing vectors into the picture, verify that the graph shape is correct.

```sql
SELECT *
FROM GRAPH_TABLE (
    books_graph
    MATCH (c IS chunk) -[e IS has_atomic_fact]-> (af IS atomic_fact)
    COLUMNS (
        c.id AS chunk_id,
        c.display_title AS chunk_title,
        af.id AS atomic_fact_id,
        af.content AS atomic_fact_text
    )
)
ORDER BY chunk_title;
```

This query is worth pausing on because it explains how `GRAPH_TABLE` works.

### `GRAPH_TABLE`, in plain English

`GRAPH_TABLE` is a row-producing operator in the `FROM` clause.

It has three jobs:

1. choose the graph object to query
2. match one or more graph patterns
3. project the match into normal SQL columns

That third point is the magic. Once the graph match has been turned into rows, you can use every normal SQL tool you already know: joins, filters, window functions, sorting, top-k, and so on.

## Step 9: The first real retrieval query

Now let us search for this question:

```text
Which novel follows Elizabeth Bennet and explores marriage and class?
```

With the toy embedding function above, the query vector is:

```sql
TO_VECTOR('[0.6919, 0.0000, 0.0000, 0.7220]', 4, FLOAT32)
```

This is the atomic-fact retrieval query:

```sql
SELECT *
FROM (
    SELECT DISTINCT
        VECTOR_DISTANCE(
            v.embedding,
            TO_VECTOR('[0.6919, 0.0000, 0.0000, 0.7220]', 4, FLOAT32),
            COSINE
        ) AS dist,
        g.chunk_content,
        g.chunk_id,
        g.chunk_display_prefix,
        g.chunk_display_link,
        g.chunk_display_title,
        g.chunk_source,
        g.search_content
    FROM GRAPH_TABLE (
        books_graph
        MATCH (c IS chunk) -[e IS has_atomic_fact]-> (af IS atomic_fact)
        COLUMNS (
            c.content        AS chunk_content,
            c.id             AS chunk_id,
            c.display_prefix AS chunk_display_prefix,
            c.display_link   AS chunk_display_link,
            c.display_title  AS chunk_display_title,
            c.source         AS chunk_source,
            af.id            AS matched_node_id,
            af.content       AS search_content
        )
    ) g
    JOIN books_vertex_table v
      ON v.id = g.matched_node_id
     AND v.type = 'atomic_fact'
)
WHERE dist < 0.5
ORDER BY dist ASC
FETCH FIRST 10 ROWS ONLY;
```

## Step 10: Explain the SQL line by line

This is the heart of the tutorial.

### `MATCH (c IS chunk) -[e IS has_atomic_fact]-> (af IS atomic_fact)`

This walks one edge from a `chunk` vertex to an `atomic_fact` vertex.

- `c` is the chunk variable
- `e` is the edge variable
- `af` is the atomic fact variable
- `IS chunk` and `IS atomic_fact` constrain the labels

This pattern says: "find all chunk-to-atomic-fact relationships."

### `COLUMNS (...)`

The `COLUMNS` clause turns a graph match into a normal row set.

We project:

- full chunk metadata
- the matched atomic fact ID
- the matched atomic fact text

This matters because the SQL after `GRAPH_TABLE` is ordinary SQL. The graph gives us a matched node ID; the relational join gives us access to that node's vector.

### `JOIN books_vertex_table v ON v.id = g.matched_node_id AND v.type = 'atomic_fact'`

This is where graph retrieval becomes hybrid retrieval.

The graph match tells us **which node** was matched.

The join gives us the **stored embedding** for that node.

Without this join, `GRAPH_TABLE` alone would only tell us connectivity. With the join, we can rank graph hits semantically.

### `VECTOR_DISTANCE(v.embedding, TO_VECTOR(...), COSINE) AS dist`

This computes semantic distance between:

- the stored vector for the matched node
- the query vector

Lower is better.

If the atomic fact talks about Elizabeth Bennet, marriage, and class, its vector should land very close to the query vector.

### `WHERE dist < 0.5`

This is a coarse recall threshold.

It says: only keep candidates that are "close enough" semantically.

This is not an Oracle requirement. It is just a tuning choice. In a real system, you will almost certainly tune this threshold with real evaluation data.

### `ORDER BY dist ASC`

Sort from best match to worst match.

Because `VECTOR_DISTANCE` returns a distance, smaller means more similar.

### `FETCH FIRST 10 ROWS ONLY`

Keep only the top candidates from this path.

This is especially useful when the graph is large and you are going to merge several retrieval paths later.

### `SELECT DISTINCT`

Graph patterns can produce duplicates, especially when multiple paths project the same chunk-level information. `DISTINCT` removes obvious duplicates early.

## Step 11: Add the other retrieval paths

Atomic facts are only one way to arrive at a chunk.

For a stronger retriever, we also search:

- `chunk -> small_chunk`
- `chunk -> atomic_fact -> key_element`
- `chunk`

The SQL structure stays the same:

- use `GRAPH_TABLE` to produce candidate rows
- join the matched node ID back to the vector table
- score with `VECTOR_DISTANCE`
- keep a small top-k

Here is the combined query:

```sql
WITH q AS (
    SELECT TO_VECTOR('[0.6919, 0.0000, 0.0000, 0.7220]', 4, FLOAT32) AS query_vec
    FROM dual
),
atomic_hits AS (
    SELECT *
    FROM (
        SELECT DISTINCT
            'atomic_fact' AS hit_type,
            VECTOR_DISTANCE(v.embedding, q.query_vec, COSINE) AS dist,
            g.chunk_content,
            g.chunk_id,
            g.chunk_display_prefix,
            g.chunk_display_link,
            g.chunk_display_title,
            g.chunk_source,
            g.search_content
        FROM q
        CROSS JOIN GRAPH_TABLE (
            books_graph
            MATCH (c IS chunk) -[e IS has_atomic_fact]-> (af IS atomic_fact)
            COLUMNS (
                c.content        AS chunk_content,
                c.id             AS chunk_id,
                c.display_prefix AS chunk_display_prefix,
                c.display_link   AS chunk_display_link,
                c.display_title  AS chunk_display_title,
                c.source         AS chunk_source,
                af.id            AS matched_node_id,
                af.content       AS search_content
            )
        ) g
        JOIN books_vertex_table v
          ON v.id = g.matched_node_id
         AND v.type = 'atomic_fact'
    )
    WHERE dist < 0.5
    ORDER BY dist
    FETCH FIRST 10 ROWS ONLY
),
small_chunk_hits AS (
    SELECT *
    FROM (
        SELECT DISTINCT
            'small_chunk' AS hit_type,
            VECTOR_DISTANCE(v.embedding, q.query_vec, COSINE) AS dist,
            g.chunk_content,
            g.chunk_id,
            g.chunk_display_prefix,
            g.chunk_display_link,
            g.chunk_display_title,
            g.chunk_source,
            g.search_content
        FROM q
        CROSS JOIN GRAPH_TABLE (
            books_graph
            MATCH (c IS chunk) -[e IS has_small_chunk]-> (sc IS small_chunk)
            COLUMNS (
                c.content        AS chunk_content,
                c.id             AS chunk_id,
                c.display_prefix AS chunk_display_prefix,
                c.display_link   AS chunk_display_link,
                c.display_title  AS chunk_display_title,
                c.source         AS chunk_source,
                sc.id            AS matched_node_id,
                sc.content       AS search_content
            )
        ) g
        JOIN books_vertex_table v
          ON v.id = g.matched_node_id
         AND v.type = 'small_chunk'
    )
    WHERE dist < 0.5
    ORDER BY dist
    FETCH FIRST 10 ROWS ONLY
),
key_element_hits AS (
    SELECT *
    FROM (
        SELECT DISTINCT
            'key_element' AS hit_type,
            VECTOR_DISTANCE(v.embedding, q.query_vec, COSINE) AS dist,
            g.chunk_content,
            g.chunk_id,
            g.chunk_display_prefix,
            g.chunk_display_link,
            g.chunk_display_title,
            g.chunk_source,
            g.search_content
        FROM q
        CROSS JOIN GRAPH_TABLE (
            books_graph
            MATCH
                (c IS chunk) -[e1 IS has_atomic_fact]-> (af IS atomic_fact),
                (af IS atomic_fact) -[e2 IS has_key_element]-> (ke IS key_element)
            COLUMNS (
                c.content        AS chunk_content,
                c.id             AS chunk_id,
                c.display_prefix AS chunk_display_prefix,
                c.display_link   AS chunk_display_link,
                c.display_title  AS chunk_display_title,
                c.source         AS chunk_source,
                ke.id            AS matched_node_id,
                af.content       AS search_content
            )
        ) g
        JOIN books_vertex_table v
          ON v.id = g.matched_node_id
         AND v.type = 'key_element'
    )
    WHERE dist < 0.5
    ORDER BY dist
    FETCH FIRST 10 ROWS ONLY
),
chunk_hits AS (
    SELECT *
    FROM (
        SELECT DISTINCT
            'chunk' AS hit_type,
            VECTOR_DISTANCE(v.embedding, q.query_vec, COSINE) AS dist,
            g.chunk_content,
            g.chunk_id,
            g.chunk_display_prefix,
            g.chunk_display_link,
            g.chunk_display_title,
            g.chunk_source,
            g.search_content
        FROM q
        CROSS JOIN GRAPH_TABLE (
            books_graph
            MATCH (c IS chunk)
            COLUMNS (
                c.content        AS chunk_content,
                c.id             AS chunk_id,
                c.display_prefix AS chunk_display_prefix,
                c.display_link   AS chunk_display_link,
                c.display_title  AS chunk_display_title,
                c.source         AS chunk_source,
                c.id             AS matched_node_id,
                c.display_title  AS search_content
            )
        ) g
        JOIN books_vertex_table v
          ON v.id = g.matched_node_id
         AND v.type = 'chunk'
    )
    WHERE dist < 0.5
    ORDER BY dist
    FETCH FIRST 10 ROWS ONLY
),
all_hits AS (
    SELECT * FROM atomic_hits
    UNION ALL
    SELECT * FROM small_chunk_hits
    UNION ALL
    SELECT * FROM key_element_hits
    UNION ALL
    SELECT * FROM chunk_hits
),
best_hit_per_chunk AS (
    SELECT
        a.*,
        ROW_NUMBER() OVER (
            PARTITION BY chunk_id
            ORDER BY dist ASC
        ) AS rn
    FROM all_hits a
)
SELECT
    hit_type,
    ROUND(dist, 4) AS dist,
    chunk_display_title,
    search_content,
    chunk_display_link
FROM best_hit_per_chunk
WHERE rn = 1
ORDER BY dist ASC
FETCH FIRST 5 ROWS ONLY;
```

## Step 12: Why the combined query works

Each CTE answers the same question using a different graph path.

### `atomic_hits`

Best for precise claims.

If the question contains a detailed statement, an atomic fact often gives the strongest signal.

### `small_chunk_hits`

Best for sentence-like phrasing.

If a user asks in wording very close to a sentence in the text, a small chunk can outperform both the full chunk and the key elements.

### `key_element_hits`

Best for entities, nouns, and compact concepts.

This path is often the difference between "close enough" retrieval and really strong retrieval.

A query such as `Elizabeth Bennet class marriage` may not need a whole sentence to match well. A key-element node can carry that meaning directly.

### `chunk_hits`

This is the broad fallback.

Sometimes the title or overall topic of the chunk is enough.

### `UNION ALL`

We do not deduplicate yet because we still want to preserve which path produced which candidate.

### `ROW_NUMBER() OVER (PARTITION BY chunk_id ORDER BY dist ASC)`

This is the deduplication step.

If several paths lead back to the same chunk, keep only the strongest version of that chunk.

That is a very practical detail. In real systems, you almost always want diversity at the chunk level, not five slightly different ways of finding the same chunk.

## Step 13: What result should you expect?

For the question:

```text
Which novel follows Elizabeth Bennet and explores marriage and class?
```

The winning chunk should be *Pride and Prejudice*.

A plausible output shape would look like this:

```text
HIT_TYPE      DIST    CHUNK_DISPLAY_TITLE     SEARCH_CONTENT
------------  ------  ----------------------  ----------------------------------------------
atomic_fact   0.0006  Pride and Prejudice     Pride and Prejudice follows Elizabeth Bennet...
small_chunk   0.0011  Pride and Prejudice     Pride and Prejudice follows Elizabeth Bennet...
chunk         0.0063  Pride and Prejudice     Pride and Prejudice
```

The exact numbers may differ if you change the toy embedding function, but the ranking logic should remain the same.

## Step 14: Why this is better than chunk-only retrieval

Chunk-only retrieval has one semantic surface per chunk.

This design creates several semantic surfaces per chunk:

- high-level chunk title
- sentence-like small chunks
- precise atomic facts
- compact key elements

The graph then acts like glue:

- vectors tell you what is semantically close
- edges tell you how that close thing belongs to a larger answer context

Without the graph, a match on `elizabeth bennet` is just a hit on a tiny entity string.

With the graph, that same match can reliably recover the book chunk that should be passed to the answering model.

## Step 15: Production notes

This tutorial keeps things intentionally small and deterministic. In a real system, you will usually add:

- a real embedding model instead of `demo_embed`
- a reranking step after the initial merge
- source filtering or tenant filtering
- vector indexes for scale

Oracle Database 26ai supports vector indexes such as HNSW and IVF. Start with exact search first so you understand retrieval quality, then add approximate indexing when the dataset gets large enough that exact scans become too expensive.

## Final takeaway

The main idea is not complicated:

1. break a document chunk into several graph node types
2. embed all of them
3. search several graph paths
4. use the graph to return the parent chunk

That one pattern gives you the best part of vector search and the best part of graph structure at the same time.

If you only remember one SQL idea from this tutorial, make it this one:

- `GRAPH_TABLE` finds the right node in the graph
- a normal join attaches the vector
- `VECTOR_DISTANCE` ranks the match
- the parent chunk becomes the answer context

That is the essence of vector + knowledge-graph retrieval in Oracle Database 26ai.
