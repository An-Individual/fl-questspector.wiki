The Questspector works by asking the player to upload a CSV file containing their character's Quality information. A Quality is a collection of properties tied to an ID. If you haven't already, I recommend using the [Sheetifier extension](https://github.com/An-Individual/fl-sheetifier) extension to take a look at your character data as the rest of this page will make more sense with that context.

With a collection of Character Qualities in hand, the Questspector refers to its Quest definitions to figure out the story states it should display and the heart of that engine is the Condition. The Quest CSVs map short strings to Quality IDs (see [[Quest Creation]]) and those strings are referenced in Condition Statements to determine if the player's Quality list meets the condition.

*(This is a slight simplification. The CSV files are parsed into a JSON format during the build step and that is where the mappings are applied.)*

This page covers conditions in details but here is a very quick point form summary for those eager to get on with it. The parser is ambivalent about white space between meaningful elements.

- Comparisons are made in the format `<number><comparision><number>`. (eg. `story=4`)
  - Valid comparisons are:
    - Equal To (`=` or `==`)
    - Not Equal To (`!=`)
    - Greater Than (`>`)
    - Greater Than or Equal To (`>=`)
    - Less Than (`<`)
    - Less Than or Equal To (`<=`)
  - Numbers are either just plain numbers (eg. `123`) or a mapped property name (eg. `abc`)
    - By default, mapped property names refer to the Qualities Effective Level. But a `.` can be used to reference a specific property. Valid properties are.
      - `.level` or `.baseLevel` is the base level of the Quality without equipment.
      - `.effectiveLevel` the level of the Quality with equipment. (default)
      - `.cap` is the maximum level the Quality can have if applicable.
- A mapped Quality name can also be used on it's own to check if the Quality is greater than 0.
  - For example `story` is equivalent to `story > 0`
- Comparisons can be linked together with ANDs (`&` or `&&`) or ORs (`|` or `||`).
  - For example, `story && wait` is true if only if the player has both `story` and `wait` while `story || wait` is true if the player has either of them.
- Brackets `()` can be used to group logic statements to tell the parser the order it should be applied in.
  - For example `(a & b) | c` has a different meaning from `a & (b | c)`.
- A `!` can be added to the left of any Comparision or bracket to negate it.
  - For example `!story` is equivalent to `story <= 0` and `!(story=4)` is equivalent to `story != 4`.