# Databases

**persist information across sessions**
_any structured storage_ is a database

```
A database is a persistence layer offering CRUD. In backend work specifically, it’s a **disk-based** persistence layer, chosen deliberately for capacity over raw speed. Everything else in this chapter follows from that one trade-off.
```

#### Database management system
software to store data and provide efficient CRUD operation.


> Why not just a text file:

1. Parsing is slow and error prone
2. No structure -> no fast retrieval
3. No concurrency control
	1. if two user changes simultaneously


![[Pasted image 20261214130728.png]]


- **CRM (customer relationship management)** -> **relational**. Contacts, sales opportunities, and their relationships are critical, structured data that demands strong integrity and complex queries. Postgres is a great fit.
- **CMS (content management system)** -> **non-relational** (or JSON in Postgres). An article can contain an image, a code block, a YouTube embed, wildly varied content you can’t pin to a fixed schema. “Take it all and dump it” suits a document store



### Datatypes



![[Pasted image 20261214131039.png]]


Decimal : only 10 digits 12345678.90 
float : fast ,but loses precision -> 1.87 -> 1.9

![[Pasted image 20261214131455.png]]



Postgres’s own docs recommend `text`, there’s essentially **no performance difference** between them, and you can index `text` just fine

Only use `char(n)` when the length is genuinely _always_ identical, e.g. two-letter day codes `Mo`, `Tu`, `We`,


`json` is stored as plain text; `jsonb` is serialized into Postgres’s own binary format. Almost always choose **`jsonb`**: it queries and indexes far faster


> use snake_case in postgres

![[Pasted image 20261215144819.png]]


## Indexes :: Performance Lever

An index is essentially a separate, ordered **lookup table** mapping each indexed value to the disk **location** of its row. Query by an indexed field and the database scans this compact, sorted structure (internally a B-tree), finds the entry fast, reads the location, and jumps straight to the row, no full scan. Two properties matter:

- **Direct lookup**: value -> location, instead of checking every row.
- **Order**: an index can be ascending or descending. If you frequently run `ORDER BY created_at DESC`, build the index _descending_ so the rows come back already in order, with no extra sort step.

but internally B-tree  handles it![[Pasted image 20261215150402.png]]









