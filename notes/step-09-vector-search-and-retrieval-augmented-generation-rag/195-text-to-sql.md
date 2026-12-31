# How does Text-to-SQL work with LLMs?

> **Step 9: Vector Search and Retrieval-Augmented Generation (RAG)** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/text-to-sql)

## TL;DR
Text-to-SQL lets users ask a database questions in plain language: an LLM, given the schema, writes a SQL query, and the database runs it and does the real counting. The hard parts are giving the LLM the right schema, catching queries that run but are wrong, and keeping it safe with database-level permissions.

## Key Concepts
- **Database / SQL** — data lives in tables (rows, columns); SQL (Structured Query Language) queries it.
- **Text-to-SQL** — converting a plain question into correct SQL for a given database.
- **Schema** — tables, columns, types, relationships.
- **Schema linking** — selecting only the tables and columns relevant to the question.
- **Few-shot prompting** — adding a few example questions with correct SQL to the prompt.
- **Self-correction loop** — feed errors back to the LLM, retry up to a fixed number (e.g. 3).
- **Self-consistency** — generate several queries and compare results.
- **Benchmarks** — Spider, BIRD (large, messy real databases; strong systems still miss a good share).
- **Prompt injection** — hidden instructions in a question or data that trick the LLM.

## How It Works

### SQL background (example)
customers(id, name, city): Ankit/Delhi, Priya/Mumbai, Rahul/Delhi. orders(id, customer_id, amount, order_date): 101 (cust 1, 500), 102 (cust 2, 1200), 103 (cust 1, 300).
- `SELECT name FROM customers WHERE city = 'Delhi';` returns Ankit, Rahul.
- Total per city: `SELECT c.city, SUM(o.amount) AS total_amount FROM customers c JOIN orders o ON o.customer_id = c.id GROUP BY c.city;` returns Delhi 800, Mumbai 1200 (Rahul has no orders).
- Most staff cannot write this and wait hours or days for analysts, who get repeated requests.

### Why an LLM plus a database
- LLM only writes SQL; the database runs it. LLMs are bad at exact math over many rows, databases are good. The LLM never needs to read the millions of rows, only the structure.

### Steps
1. User types the question.
2. System collects the schema.
3. Build a prompt: instructions, schema, question (for example "Use only the tables and columns given below", plus the relation `orders.customer_id refers to customers.id`).
4. LLM writes SQL (the instruction reduces but does not remove made-up names).
5. Check, then run on the database.
6. Show the result, often with an LLM plain-language explanation ("Mumbai has the highest total, with 1200").

### Why the schema matters
Without it, the LLM guesses `users.location` instead of `customers.city` and the query fails. A good schema includes:
- Table names.
- Column names and types.
- Relationships (how to join).
- Sample values (so it writes 'Delhi', not 'delhi' or 'New Delhi').
- Descriptions (for example "amount is in rupees", "status 'C' means cancelled"). Most important in real firms, where columns are cryptic (cst_typ, flg_2).

### Big databases: schema linking
Real databases have hundreds or thousands of tables; too long, costly and confusing for one prompt.
1. Write a short description for each table.
2. Embed each description.
3. Embed the incoming question.
4. Pick tables closest to the question and include only those. Example: orders and customers chosen; employees and warehouses skipped.
- Some systems let the LLM pick tables from a list of names and descriptions.
- This is the RAG idea: retrieve first, then generate.
- Also store example questions with correct SQL, retrieve similar ones into the prompt (few-shot), with no extra training.

### Checking and fixing
**Type 1: SQL does not run** (for example `customers.location` missing). Send the error back ("column location does not exist... fix the SQL"); LLM uses `city`. Repeat up to about 3 tries.

**Type 2: SQL runs but is wrong** (more dangerous, no error). Question "How many customers placed an order?" `SELECT COUNT(customer_id) FROM orders;` gives 3 (counts rows) but the right answer is 2, using `COUNT(DISTINCT customer_id)`.

Mitigations:
- Show the SQL with the result for expert checking.
- Ask the LLM to explain the SQL in plain language.
- Self-consistency across several generated queries.
- Ask follow-ups on ambiguity ("last month" may be last 30 days or previous calendar month).
- Test on your own questions with known answers before launch.

### Keeping it safe
"Delete all the orders" could produce `DELETE FROM orders;`; prompt injection can do this indirectly. Rules:
- Read-only database user (most important: words cannot trick a database permission).
- Allow only SELECT; reject other SQL.
- Limit accessible tables per user (salesperson must not see salary).
- Time limit and row limit.
- Never rely on the LLM to behave; the database must block what is not allowed.

## Diagram(s)

### Text-to-SQL pipeline
```mermaid
flowchart TD
    A["User question"] --> B["Schema linking<br/>pick relevant tables"]
    B --> C["Prompt: rules + schema + question"]
    C --> D["LLM writes SQL"]
    D --> E{"Safe SELECT?"}
    E -->|"no"| F["Reject"]
    E -->|"yes"| G["Run on read-only database"]
    G --> H{"Error?"}
    H -->|"yes"| I["Send error to LLM, retry"]
    I --> D
    H -->|"no"| J["Result shown to user"]
```

## Trade-offs & Pitfalls
**Advantages:**
- Anyone can query in plain language.
- Saves analyst time.
- Answers come from real data, computed by the database.
- SQL is visible for checking.

**Disadvantages:**
- SQL can run without errors yet be wrong.
- Ambiguous questions ("best customer": most orders or most money?).
- Big, messy databases with unclear column names.
- Company rules must be written down (for example "revenue excludes cancelled orders").
- Needs strong safety since LLM-written code hits real data.

## Key Takeaways
- The LLM writes SQL; the database computes the answer.
- The schema (with descriptions, samples, relationships) is the LLM's map.
- Use schema linking (embeddings, RAG-style) for big databases; few-shot examples need no training.
- Error-driven self-correction fixes failing SQL; silent wrong answers need review, self-consistency and testing.
- Enforce safety with read-only DB users, SELECT-only, table access limits, time and row limits.
- Benchmarks: Spider and BIRD.
