- `Tuples` are not nary in PureScript, find a solution to the potential of large heterogeneous arrays. 
- `JPath` does not seem to appear in Argonaut, ought it be `[String]`? 
- Why is the maximum depth of a `JPath` `2`?
- Is `Level` always equal to `length JPath`?
- `TableStyle` shows:

  ```haskell
     table :: Level  -- why is this needed here?
           -> Markup -- is this the parent to append? or inject-able Markup?
           -> Markup -- is this intended to be the table wrapper? or the fully rendered table?
     cell :: JSemantic -- cell value?
           -> Markup -- is this the parent to append? or inject-able Markup?
           -> Markup -- result of one cell rendered?
     head :: JPath -- is this the table header? or the header of a row?
           -> Markup -- is this the parent to append? or inject-able Markup?
           -> Markup
     row :: Markup -- is this the table header? or the header of a row?
           -> Markup -- rendered result of row? Or result in table?
  ```

- What about table bodies? Is this intended to always be an html `<table>` or can it be `<divs>`?
- If it can be both, do we need to enforce that the resulting html `<table>` is valid?
- How does this work with extremely nested structures? Lists of objects with lists of objects with lists of objects ...?

---

Homogeneous object values become lists, what if a value is null or list?

```json
{
   "foo"  : "foozle",
   "bars" : [{
       "zip" : [5, 3, 2, 1, 0],
       "zop": null
   },{
       "zip":null,
       "zop":[5, 4, 3, 2, 1]
   }]
}
```
would be rendered as
```
|------------|---------------------------|
|    foo     |            bars           |
|------------|---------------------------|
|  "foozle"  |     zip     |     zop     |
|            |-------------|-------------|
|            | [5,3,2,1,0] |     null    |
|            |-------------|-------------|
|            |    null     | [5,4,3,2,1] |
|------------|-------------|-------------|

```
What if the containing lists are very long?

---

```json
{
    "foo": "foozle",
    "bars": [
        {
            "zip": 0,
            "zop": 5
        },
        {
            "zip": 3,
            "zop": 7
        }
    ]
}
```

would render as:

```
|----------|-----------|
|   foo    |    bars   |
|----------|-----------|
| "foozle" | zip | zop |
|          |-----|-----|
|          |  0  |  5  |
|          |-----|-----|
|          |  3  |  7  |
|----------|-----|-----|
```

if there are 2 of these in a collection of homogeneous json

```
|----------|-----------|
|   foo    |    bars   |
|----------|-----------|
| "foozle" | zip | zop |
|          |-----|-----|
|          |  0  |  5  |
|          |-----|-----|
|          |  3  |  7  |
|----------|-----------|
|   foo    |    bars   |
|----------|-----------|
| "chozle" | zip | zop |
|          |-----|-----|
|          |  7  |  6  |
|          |-----|-----|
|          |  0  |  2  |
|----------|-----------|
|   foo    |    bars   |
|----------|-----------|
| "boggle" | zip | zop |
|          |-----|-----|
|          |  3  |  8  |
|          |-----|-----|
|          |  3  |  8  |
|----------|-----|-----|
```

Or is further flattening expected? desirable?

```
|----------|-----------|
|   foo    |    bars   |
|----------|-----------|
| "foozle" | zip | zop |
|          |-----|-----|
|          |  0  |  5  |
|          |-----|-----|
|          |  3  |  7  |
|----------|-----------|  <- should these separates 
| "chozle" |  7  |  6  |     be treated in some special way?
|          |-----|-----|
|          |  0  |  2  |
|----------|-----------|
| "boggle" |  3  |  8  |
|          |-----|-----|
|          |  3  |  8  |
|----------|-----|-----|
```