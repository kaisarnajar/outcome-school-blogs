# What are Structured Outputs in LLMs and How Do They Work?

> **Step 4: How LLMs Generate Text** · ⏱️ 14 min read · [Read original](https://outcomeschool.com/blog/structured-outputs-in-llms)

## TL;DR
Structured outputs are LLM responses forced to follow an exact format you define, such as a JSON object with fixed fields and types. At every generation step, tokens that would break the format are blocked, and the model picks from the rest. The format is guaranteed (unless the reply is cut off or refused), but the values are not.

## Key Concepts
- **Schema** — a description of the format, most commonly written in JSON Schema.
- **Grammar** — rules compiled from the schema that know which tokens can come next at any point.
- **Masking** — setting the scores of invalid tokens to minus infinity, so their probability is 0.
- **Constrained decoding** — the technique (grammar plus masking); structured outputs are the result.

## How It Works

### Why asking in the prompt is not enough
Code reading an LLM's reply breaks on small variations: extra text ("Sure! Here is the JSON..."), `"two"` instead of `2`, `customer_name` instead of `name`, or a missing bracket. A 1% failure rate on 10,000 emails a day means 100 failures a day.

| Approach | Valid JSON? | Your fields and types? |
|---|---|---|
| Asking in the prompt | Usually | Usually |
| JSON mode | Yes | Usually |
| Structured outputs | Yes | Yes |

JSON mode does not know which fields you want. The last row has two exceptions: a reply cut in the middle, and a refusal.

### The schema
For a customer email ("I ordered 2 steel bottles... one came broken. I want a replacement"):

```json
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "product": { "type": "string" },
    "quantity": { "type": "integer" },
    "request": { "type": "string", "enum": ["refund", "replacement", "question"] }
  },
  "required": ["name", "product", "quantity", "request"],
  "additionalProperties": false
}
```

- `properties`: fields and their types. `enum`: a fixed list of allowed values.
- `required`: fields that must be present. `additionalProperties: false`: no extra fields.

Reply: `{ "name": "Riya", "product": "steel bottle", "quantity": 2, "request": "replacement" }`

### Constrained decoding, step by step
Normally every token has some chance of being picked, and small chances of a wrong one add up over hundreds of steps. The fix sits between scoring and picking:

1. The schema is converted into a grammar.
2. The model scores every token as usual.
3. The grammar checks the text so far and marks every token that would break the format.
4. Marked tokens get a score of minus infinity (probability 0).
5. One of the remaining tokens is picked; go back to step 2.

The model still decides what to write; the grammar only removes invalid choices.

### Worked example
The output so far is `{ "quantity":` and, for illustration, the vocabulary has five tokens. The schema needs an integer, so only `2` is allowed.

| Token | Score | Before masking | After masking |
|---|---|---|---|
| `"two"` | 3.0 | 0.53 | 0 |
| `2` | 2.5 | 0.32 | **1.0** |
| `two` | 1.0 | 0.07 | 0 |
| `Sure` | 0.5 | 0.04 | 0 |
| `}` | 0.2 | 0.03 | 0 |

The model preferred `"two"`, but could only pick `2`. Real vocabularies have 100,000 or more tokens, and usually several are allowed. Inside a string value almost all are, so the model writes values freely while the grammar controls brackets, quotes, field names and types.

### Why it is fast enough
- The schema is compiled **before** generation. The first request with a new schema can be slower, and many providers save the compiled grammar for later ones.
- When only one token is possible (such as the next field name), some engines add it without asking the model.

### Using it in code
You send only the schema; the provider or serving engine builds the grammar. With the Claude API, a Pydantic class is converted to JSON Schema:

```python
class CustomerEmail(BaseModel):
    name: str
    product: str
    quantity: int
    request: Literal["refund", "replacement", "question"]

response = client.messages.parse(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": f"Extract the details: {email}"}],
    output_format=CustomerEmail,
)

if response.stop_reason == "end_turn":
    order = response.parsed_output
```

Read `parsed_output` (a ready object, so `order.quantity` is a real integer) only when `stop_reason` shows a normal finish. Other providers use different parameter names. For self-hosted open models, engines such as vLLM support it through libraries such as XGrammar.

### In tool calling
An agent's tool input must match what the tool expects: `create_replacement(order_id, quantity)` fails on `"quantity": "one"`. Many APIs have a **strict** setting that applies constrained decoding to tool inputs.

## Diagram(s)

### The generation loop
```mermaid
flowchart TD
    S["Schema"] -->|"compiled once"| G["Grammar"]
    A["LLM scores every token"] --> B["Mask tokens that break the format"]
    G --> B
    B --> C["Pick from what is left"]
    C --> D["Add to the output"]
    D --> E{"Finished?"}
    E -->|"no"| A
    E -->|"yes"| F["Output that matches the schema"]
```

## Trade-offs & Pitfalls

### What is not guaranteed
Valid does not mean correct: if the model misreads the email and writes 3, the output still passes.

| Case | What to do |
|---|---|
| Missing information in a required field (the model must write something) | Allow an empty value, e.g. `quantity: int \| None`, and tell the model to use it |
| Reply cut at the token limit | Check the stop reason before reading |
| Refusal for safety reasons | Handle it; the reply will not match the schema |
| Unsupported rules, e.g. "between 1 and 100" | Check them in your own code; many providers support only part of JSON Schema |

### Best practices
- **Clear names and descriptions:** the model reads them. `quantity` could mean 2 ordered or 1 broken; "The number of items ordered" settles it.
- **Use `enum` for fixed values**, plus one like `"other"` for cases that do not fit.
- **Put the reason field before the decision field:** fields are written in order, so a later reason cannot change the decision.
- **Keep the schema small:** deep schemas with many optional fields compile slower, and some providers reject very complex ones.

### When to use
Use them when **code** reads the output: extracting details from emails, invoices and forms, sorting into categories, or sending input to tools and APIs. Use normal text when a **human** reads it, such as chat replies and articles.

## Key Takeaways
- JSON mode guarantees valid JSON; structured outputs also guarantee your fields and types.
- Constrained decoding masks invalid tokens to probability 0 at every step.
- The format is guaranteed, the values are not, so still validate them.
- Always check the stop reason before parsing.
- Order fields so that reasoning comes before the decision.
