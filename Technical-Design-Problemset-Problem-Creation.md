When creating a problemset, user could choose to pick an existing problem to be included in the problemset or create a new one.

## Implementation

Considerations:
- Numbering
- Draft / unpublished problemsets / problems
- Problem origin: uneditable

### Allow mixed data type for problemset's problems

Problemset payload:

```json
{
    "problems": [
        1531,
        {
            "description": "new problem description"
        },
        53,
        135,
        {
            "description": "create new problem instead choose existing one"
        }
    ]
}
```

It's valid in OpenAPI using [`oneOf`](https://swagger.io/docs/specification/data-models/oneof-anyof-allof-not/#oneof), but might be confusing.

### Only allow ids (preferred)

If the user wants to create a new problem for the problemset's problems, they need to create it first and then refer it using its id.

Problemset payload:

```json
{
    "problems": [1531, 1539, 53, 135, 1540]
}
```

We can also create problems bulk creation endpoint which then return the created id of the new problems to make it easier.

### Different field for select existing and create new problems (least preferred)

Problemset payload:

```json
{
    "select_problems": [
        1531,
        53,
        135
    ],
    "new-problems": [
        {
            "description": "new problem description"
        },
        {
            "description": "create new problem instead choose existing one"
        }
    ]
}
```

Seems like a bad design, but it could work.