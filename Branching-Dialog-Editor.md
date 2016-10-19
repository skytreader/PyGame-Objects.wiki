**Note:** This is a work-in-progress, not concrete documentation.

Branching dialog files are meant to be readable by both programmers and non-programmers who may work on a game's dialog alike.

# Definitions and assumptions

This assumes that the player is represented in the game by an **avatar** regardless of perspective. We also assume that in initiating conversations the player is a silent protagonist (i.e., in no conversation will the player ever be the first party to actually _say_ a string of dialogue). This is neatly patterned after _Skyrim_.

A **string of dialog** is a sequence of non-empty lines. The start of the first line of a string of dialog may contain keywords but the rest should be taken as pure dialog. The example below shows _two_ strings of dialog.

```
Baba yetu, yetu uliye
Mbinguni yetu, yetu amina!
Baba yetu yetu uliye
M jina lako e litukuzwe.

Utupe leo chakula chetu
Tunachohitaji, utusamehe
Makosa yetu, hey!
Kama nasi tunavyowasamehe
Waliotukosea usitutie
Katika majaribu, lakini
Utuokoe, na yule, muovu e milele!
```

# Structure

The structure of a branching dialog file is as follows.

The first line is the keyword `START:`. This is optionally followed by a string of dialogue. If the string of dialogue is present, this means that the player's avatar initiates the conversation and this string is the _reply_ to the player's prompt.

This is followed by several sections which follow the format,

```
[section_label]
<option>

<reply>

result
```

Where:
- `section_label` contains no spaces.
- `<option>` and `<reply>` is a string of dialogue.
- `result` is the label of another section to which the script jumps to after this section of the dialogue.

The section `END` is a special section that terminates the whole conversation.