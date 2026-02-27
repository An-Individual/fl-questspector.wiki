Questspector defines quests in a reasonably simple CSV format that can be written in any Spreadsheet program. You can look at the CSV files [here](https://github.com/An-Individual/fl-questspector/tree/main/quests/definitions). This page explains what that format is and how it's used to generate the quests tab.

# Anatomy of a Quest

The quest system consists of 4 components.

- **Categories:** Which group quests together.
- **Quests:** Which represent a tracked story line.
- **States:** Which are the steps of tracked quests.
- **Tasks:** An optional component of states, mostly used to track unordered quest steps.

You can see these components in the picture below. The Category is pretty self explanatory. The Quests primarily define a title. Their state and the description when you expand them comes from the selected State. And the component below the description with the check marks are the Tasks.

![A picture showing the expandable layers of the Questspector page.](https://github.com/An-Individual/images/blob/main/QuestspectorComponents.png?raw=true)

# Building a Quest CSV

A quest CSV file has 3-4 columns. The first column tells the parser what each row represents and the meaning of the following cells depends on that first one. The parser reads the file from the top down, applying components to their most recently declared parent. So you start by declaring a Category. You declare a Quest which becomes part of that Category. You declare states that become part of that Quest. Then you define a new Quest and it gets added to that Category and the next set of States you define become part of the new Quest. There are 6 types of rows.

- Category rows declare a category.
- Quest rows define a quest.
- State rows define a quest state.
- Task rows define a task
- Mappings rows map short text strings to Quality IDs. These are used to write the filter logic the tool uses to figure out which state the character is in.
- Comment rows are skipped and an be used to add notes or create dividers that make the sheets easier to read.

## Categories

There are two ways to declare a category. You either a declare a new category with `category` or declare that you're augmenting an existing category with `augcat`.

A regular category definition is formatted like this.

| A        | B     | C  | D        |
|:--------:|:-----:|:--:|:--------:|
| category | Title | ID | Ordering |

The Title is the text the text the user will see. The ID is a short unique string identifying the Category. It can only contain letter, number, and underscore characters and has a character limit of 100. The Ordering is a number used to determine how high the category appears in the list. Higher numbers means higher placement. For example, this is the definition of the Tales of London category.

| A        | B               | C      | D   |
|:--------:|:---------------:|:------:|:---:|
| category | Tales of London | london | 200 |

Augmenting a category is even simpler. The formatting is:

| A      | B  |
|:------:|:--:|
| augcat | ID |

Here, ID is just the ID of another category that has been defined elsewhere. The standard pattern has been to keep all the files for a single category in their own folder with a `category.csv` containing the category definition and the quests being split across other CSVs in that folder. However, smaller categories may simply exist as a single file.

## Quests

Quests are even simpler than categories. Their formatting is:

| A     | B     | C  |
|:-----:|:-----:|:--:|
| quest | Title | ID |

These have the same meaning as the category equivalents. The difference is that quests don't have an Ordering value. They are instead sorted by state and then alphabetically.

## States

Here's where things start to get interesting. There are 5 quest states and each one has more than one string that can declare it. They are:

- **Not Started:** Means the quest is accessible to the player but they haven't taken the initial steps that start the narrative.
  - `not started`
  - `notstarted`
  - `ns`
- **Hidden:** Refers to the state being hidden, not the quest. Is equivalent to the Not Started state. Generally used for quests that don't contain middle steps or cases like vanities to reduce the gamification pressure of a unchecked box.
  - `hidden`
  - `h`
- **In Progress:** The player has started the story and their are active steps they could take to progress it.
  - `in progress`
  - `inprogress`
  - `ip`
  - `started`
  - `s`
- **Blocked:** The player has started the quest but something is preventing them from continuing it. Usually this is a Living Story or the need to progress another quest that unlocks something like access to the Lab.
  - `blocked`
  - `b`
- **Completed:** The player has done everything there is to do as part of this quest.
  - `completed`
  - `complete`
  - `c`

The quests currently written tend to use the single or double letter options. The formatting of a state row looks like this:

| A       | B           | C         |
|:-------:|:-----------:|:---------:|
| {state} | Description | Condition |

The `<state>` is one of the strings from the state list above. The Description is the text that appears when the user clicks on the quest. Descriptions support some limited Markdown formatting. See [[Markdown Support]] for details. The Condition is the logic which, if true, results in the quest selecting that state (see [[Conditions]]).

The important thing to understand is how a state is selected. The tool takes the player's Qualities list and starts from the LAST defined state, working UPWARDS until it finds one with a condition that returns true. When it finds one, that becomes the Quest's state. This makes it easier to write quests chronologically, and lets you do some clever things when you wrap your head around it. Consider the below from Playing with Soul.

| A  | B                                           | C                  |
|:--:|:--------------------------------------------|:-------------------|
| ip | Hostilities resume in the Singing Mandrake. | story=4            |
| b  | You are waiting on a living story.          | story=4 && waiting |

In this case, the In Progress state occurs after the Living Story in the narrative. But if a state has a series of blocking conditions to unlock it it can be convenient to put the blocks below that state rather than above it because it means you have to put fewer conditions on the state itself.

## Tasks

Tasks are defined by the first column being empty and are formatted as follows:

| A | B           | C                                           | D                               |
|:-:|:-----------:|:-------------------------------------------:|:-------------------------------:|
|   | Description | Completed Condition or Percentage Statement | Visibility Condition (optional) |

As with the States, the Description has limited Markdown support (see [[Markdown Support]]). The C column contains either a Condition (see [[Conditions]]) that puts a check mark in completion field if true, or a percentage statement in the format `<number or quality> / <number or quality>` that puts a percentage in the completion field. For example, with the right mappings `watchful.level/watchful.cap` would show how close you are to leveling your Watchful to it's cap or `echoes/160000` would show how close you are to affording Hesperidean Cider. The formatting of these Quality statements is discussed on the [[Conditions]] page.

The Visibility Condition is optional. By default, a Task is always visible if it's parent state has been selected. If you specify a Visibility Condition, the task is only visible if the Condition is true.

## Mappings

Mappings rows are structurally fairly simple. Their rough structure looks like the below.

| A        | B              |
|:--------:|:--------------:|
| mappings | {mapping list} |

The mappings list is a series of `<letters>=<numbers>` statements separated by commas. These mappings are used to identify quality values in the Condition statements (see [[Conditions]]). The first thing to cover with mappings rows is that they can be slotted in anywhere, define values for all rows below them, and future mappings rows augment, but do not replace, previous mappings rows. For example, consider the following two mappings rows.

| A        | B           |
|:--------:|:-----------:|
| mappings | a=123,b=456 |
| mappings | b=321,c=987 |

The first row maps `a` to `123` and `b` to `456`. The second row changes the `b` mapping to `321` and adds the `c` mappings to `987`, but leaves the `a` mapping untouched. So you can put some mappings in at the start of a quest. Add some additional ones part way through for a particularly complex step. Then start a new quest with newly declare mappings that overwrite some or all of the previous mappings.

The other thing to discuss is, where do the numbers come from? If you open Fallen London and look at your Myself or Possessions page, every thing there has a unique number ID associated with it. These are mappings to those IDs. If your character has the Quality you need to map, figuring it out is fairly simple. Just use the [Sheetifier extension](https://github.com/An-Individual/fl-sheetifier) extension to export your character data and find it in the list. You can also parse it out of the page, but poking through HTML and looking for `data-quality-id` properties, but the extension is the friendlier choice. If your character doesn't have the quality, look for its page on the [Fallen London Wiki](https://fallenlondon.wiki). Enterprising editors have filled in most of the ID values, though you often need to edit the page to see it.

## Comment Rows

Comment rows are skipped by the parser and are any row where the value in the fist column starts with `//`. For example, both of the below are comment rows.

| A         | B               |
|:---------:|:---------------:|
| //        | *************** |
| //comment |                 |

You can also safely add notes to a Quest CSV by "writing in the margins" using columns 5 and later. The parser never touches any row beyond 4.