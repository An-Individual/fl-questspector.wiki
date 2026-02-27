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

# Numbers

At their heart, Conditions are just a series of logic statements about numbers and numbers come from two places. They can be written out directly, or they can be pulled from the provided Qualities list. The written ones are pretty straightforward. They're just simple positive integer numbers. So `123` is good, but `-123` is not and neither is `12.3`. For the pedantic amount you, `0` is also valid.

Qualities appear in the Conditions as simple text strings like `story` that are mapped to Quality IDs elsewhere in the Quest's CSV file. Qualities have a few different properties that are either a positive integer or `0`. If a Quality isn't present in the provided list, it's value is treated at 0. Qualities also have more than one value you can reference. These can be accessed with a `.` followed by their property name. These properties are:

- `.level` or `.baseLevel` which map to the Quality's level not including equipment.
- `.effectiveLevel` maps to the Quality's level including equipment.
- `.cap` maps to the Quality's maximum level if applicable. Qualities without a cap will return 0 here.

So with the right mappings `watchful.level` is the character's Watchful without gear, `watchful.effectiveLevel` is their Watchful with gear, and `watchful.cap` can be used to check if they've completed any of the steps to increase their Watchful cap. So if you wanted to check if the Character had leveled their Watchful to its cap you could use `watchful.level=watchful.cap`.

If you write a Quality name without a property, the assumption is that you're referring to the Quality's effective level. So `watchful` on its own is equivalent to `watchful.effectiveLevel`.

# Comparisons

Numbers are no good on their own. Conditions need to be true or false and to get there we need to compare them to each other. You do that with equality statements. The supported statements are:

- `=` or `==` meaning Equal To.
- `!=` which means Not Equal To.
- `>` which means Greater Than.
- `>=` which means Greater Than or Equal To.
- `<` which means Less Than.
- `<=` which means Less Than or Equal To.

So `story=3` is true if the `story` Quality's effective level is `3` and `watchful>=70` is true if the character's Watchful is greater than or equal to 70. The parser is ambivalent about white space so you can write `story   =  3` and it will pick it up just fine.

You can also just write a Number statement on its own and the parser will assume that this is a test for whether that number is greater than 0. So `story` on it's own is equivalent to `story>0` and is a nice short way to check if the character has the `story` quality. The same thing happens if you write a number on it's own, but there isn't a good reason to do this. `70` will always be greater than 0.

# Logic

Of course, being able to test the value of a single quality is only so useful. Often you need to combine tests against multiple qualities. This is done with AND and OR logic. Statements can be linked by writing `&` or `&&` between them for ANDs or `|` or `||` between them for ORs. For example, `a&b` is true if both `a` is true and `b` is true while `a|b` is true if either `a` or `b` are true.

You can chain logic together in more than just pairs. You an write `a && b && c && d` to and all 4 statements together. This can get hairy if you mix ANDs and ORs though. We'll talk about that in the next section.

# Brackets

The parser uses `(` and `)` brackets to group meaningful pieces of logic together. This is primarily useful when mixing ANDs and ORs. For example, if you write `a && b || c && d` the parser will group this up as `(((a && b) || c) && d`. Which means the entire statement is false if `d` is false. If you mean this to be interpreted differently you could write something like `(a && b) || (c && d)`.

# NOTs

You can write `!` to invert the logic of the thing that follows it. So `story` would check if the character had the `story` quality and `!story` would check if the character didn't have it. You can put them before brackets like `!(a=4)` or `!(a&b)` which are equivalent to writing `a!=4` or `(a|b)`. The parser will even accept statements like `!a=4` as equivalent to `a!=4`, though you should not do this because it is weird.