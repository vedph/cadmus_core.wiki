Here you find a short description of each general-purpose part.

## Categories

- ID: `net.fusisoft.categories`
- thesauri: `categories@en` (required)

### Categories Model

The categories part is a collection of 1 or more categories assigned to the parent item. For instance, you might have an epigraphic corpus with categories like funerary, honorary, decree, law, etc.

Each category is identified by a string, defined in a corresponding **thesaurus** (named `categories@en`).

The thesaurus can be structured to represent a **hierarchy**, by using dots as level separators in the IDs. For instance, this thesaurus fragment has a `language` category including 3 children categories for phonology, morphology, and syntax:

```json
"id": "categories@en",
"entries": [
  {
    "id": "language",
    "value": "language"
  },
  {
    "id": "language.phonology",
    "value": "language: phonology"
  },
  {
    "id": "language.morphology",
    "value": "language: morphology"
  },
  {
    "id": "language.syntax",
    "value": "language: syntax"
  }
]
```

### Categories Editor

When editing a part, the categories are shown in a tree representing their hierarchy. You can freely walk the tree, expanding and collapsing its nodes. Once you find the desired category, just click on it to add it to the part.

The list of the categories currently added to the part is shown at the bottom. You can remove any of these categories by clicking on the delete button next to each category listed.

Note that the categories part should include at least 1 category. You will not be allowed to save an empty categories part (which would be meaningless). If you want to remove all the categories, just remove the whole categories part.

## Historical Date

- ID: `net.fusisoft.historical-date`
- thesauri: none.

### Historical Date Model

This part represents a historical date, which is something more complex than a simple number.

A historical date contains a datation with a model including 1 (point `A`) or 2 points (points `A` and `B`). These represent points on a timeline; 2 points represent an interval, where either the initial or the final point can also be unknown (for *terminus ante* and *terminus post*, respectively).

Each point has these properties:

- `value`: the numeric value of the point. Its interpretation depends on other points properties: it may represent a year or a century, or a span between two consecutive Gregorian years.
- `isCentury`: true if `value` is a century number; false if it's a Gregorian year.
- `isSpan`: true if the value is the first year of a pair of two consecutive years. This is used for calendars which span across two Gregorian years, e.g. 776/5 BC.
- `month`: the month number (1-12) or 0.
- `day`: the day number (1-31) or 0.
- `isApproximate`: true if the point is approximate ("about").
- `isDubious`: true if the point is dubious ("perhaphs").
- `hint`: a short textual hint used to better explain or motivate the datation point.

As a sample, consider this datation from SEG 46,1531: `367/366 B.C.? - ca. 150 A.D. (Roman copy)`:

1. point A:
   - `value` = -367
   - `isSpan` = true
   - `isDubious` = true
2. point B:
   - `value` = 150
   - `isApproximate` = true
   - `hint` = "Roman copy"

### Historical Date Editor

TODO:

## Index Keywords

## Keywords

## Note

## Tiled Text

## Token Text

## Layer Fragments

### Comment