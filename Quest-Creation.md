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