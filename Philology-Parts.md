# Philology Parts

- [Philology Parts](#philology-parts)
  - [Layer Fragments](#layer-fragments)
    - [Apparatus](#apparatus)
      - [Apparatus Model](#apparatus-model)
      - [Apparatus Editor](#apparatus-editor)
    - [Chronology](#chronology)
    - [Ligature](#ligature)
    - [Metrics](#metrics)
    - [Orthography](#orthography)
    - [Quotation](#quotation)
    - [Witnesses](#witnesses)

Here you find a short description of the most relevant philologic  parts. Most of them are derived from legacy projects, and might be refactored.

As for any part editor, the general part editors share a common UI at their top and bottom regions. On the top, you can find some information about the parent item; on the bottom, you find a `close` and a `save` button. The former closes the editor without saving (you will be prompted for confirmation if you have edited data); the latter saves the data and goes back to the items list. The `save` button is disabled when data are not valid, or are unchanged.

## Layer Fragments

### Apparatus

- ID: `fr.net.fusisoft.apparatus`
- thesauri: `apparatus-tags`, `apparatus-witnesses`, `apparatus-authors` (all optional)

#### Apparatus Model

Each apparatus fragment has these properties:

- `tag`: an optional arbitrary string representing a categorization of some sort for that fragment, e.g. "margin", "interlinear", etc. This can be overridden by variants `tag`.

- `entries`: 1 or more variants/notes, each with these properties:

  - `type`: an enumerated constant to be chosen among replacement (0), addition before (1), addition after (2), note (3).
  - `value`: the variant's value. May be zero (empty or null) for deletions. Is optional (because not used) when `type` is note.
  - `tag`: an optional arbitrary string representing a categorization of some sort for that fragment, e.g. "margin", "interlinear", etc. It overrides the fragment's `tag`.
  - `normValue`: an optional normalized form derived from `value`. Normalization details are up to each single project, and the model makes no assumptions about it.
  - `note`: an optional annotation. When `type` is _note_, `value` has no meaning, and this property contains the note's text. Otherwise, this can be an additional note, side to side with the variant's value.
  - `authors`: optional array of annotated authors. Each has a `value` and an optional `note`.
  - `witnesses`: optional array of annotated witnesses, as above.
  - `isAccepted`: boolean, true if the variant represents the accepted text (=lemma).
  - `groupId`: an optional arbitrary ID to be used for grouping fragments in the layer together.

If required, notes can be Markdown to include some minimal formatting. This should anyway be limited to very basic formatting, e.g. italic and bold.

#### Apparatus Editor

[[/images/parts/fr-apparatus01-tips.png|Apparatus Fragment Editor]]

The apparatus fragment editor shows the list of all the entries in the fragment.

Each entry can be edited, moved up or down, or deleted. When there is an entry representing an accepted variant, it is highlighted.

Also, the whole fragment can receive a tag, which can be typed or selected in the control above the list.

Each entry is edited in the entry editor:

[[/images/parts/fr-apparatus02-tips.png|Apparatus Fragment Editor - Entry]]

You can select the entry type, and fill its controls as needed. Witnesses and authors appear below, with their lists in two expandable regions, each having its title and count.

Each of these lists has buttons to move or delete each item, which can be edited in-place for its value and optional note. The value is either a text box, or a dropdown list if using a thesaurus with a closed list of witnesses or authors.

Once done, you can either save the entry with the round checkmark button, or discard all the changes with the red cancel button next to it.

### Chronology

TODO:

### Ligature

TODO:

### Metrics

TODO:

### Orthography

TODO:

### Quotation

TODO:

### Witnesses

TODO:
