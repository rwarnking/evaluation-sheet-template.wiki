# _Wiki of the Evaluation Sheet Template_

# Description

This project allows you to create a evaluation sheets.
For this you only need to supply data in form of `.csv`-files about:
- the [participants](#participant-list)
- the [groups](#group-list)
- the [assignments](#assignments)
- the [group points](#group-points)

This template allows you to customize the sheet [appearance](#settings).

# Example Images

TODO

# Usage

This section explains in more detail how the template can be used.

## Data Folder

This project expects the data to be present in a folder beginning with a year
(i.e. `2018`) followed by an event-name (i.e. course-name).

Examples:
```
2018_example-coursename-1
2018-19_example-coursename-2
2019_example-coursename-3
```

Inside this folder the at least the following `.csv`-files are needed:

### Participant List

The participant list should contain all participants that are part of
the course and are supposed to appear on the evaluation sheets.

Each row (`participant`) needs to supply the following information:
- Firstname
- Lastname
- Field of study
- Unique identifier

Example:

```
Firstname; Lastname; fieldofstudy; identifier;
"First040"; "Lastname040"; "Master of Science;10"; 102830;
"First017"; "Lastname017"; "Bachelor of Arts;9"; 305645;
"First042"; "Lastname042"; "Master of Science;6"; 606172;
"First131"; "Lastname131"; "Bachelor of Science;1"; 771320;
```

### Group List

The group list is used to assign each group the correct students.
For this each group gets a list of participants indicated by the
unique identifier used in the participant list.

Each row (`group`) needs to supply the following information:
- `tutorid`: unique identifier of the supervisor/tutor
- `groupid`: unique identifier for the group
- `date`: allows to assign a specific time slot
- `participants`: list of unique participant ids
- `droppedout`: indicates since when or until when a participant was part of the group

Example:

```
tutorid; groupid; date; participants; droppedout;
1; 1; Mo. 08:30; {305645,606172}; {0,0};
1; 2; Wed. 12:30; {102830,771320}; {0,-4};
2; 3; Fr. 17:00; {112761,871230,492291}; {0,-5,7};
1; 4; Sat. 11:00; {390012,241956,590221}; {0,0,0};
```

The `droppedout` column is used to mark and process participants that
dropped out or changed the group.
- positive integer indicate that from which sheet on the participant was part of the group
- negative integer indicate up to which sheet the participant was part of the group

Given the presented example the following information can be obtained:
- `group 1` has two member both of which were in that group from the beginning and did finish together (`0`)
- `group 2` has two member. The second dropped out at `sheet 4` and no one took his place (`-4`)
- `group 3` has three member, but the third is only part of the group beginning with `sheet 7`, at which point participant two already dropped out
- `group 4` has three member from the beginning to the end

OBACHT: Only the positive values are inclusive.\
`7` means that the participant was part of this group for `sheet 7`.\
`-7` means that the participant was not part of the group after `sheet 6`.

OBACHT: This syntax allows to indicate participants switching groups, but
does not allow for a participant switching into a group and out of it again.

### Assignments

The assignments should be saved in files called `sheet_XX.csv`,
where `XX` is replaced by the sheet number.

Each row (`assignment`) needs to supply the following information:
- `taskid`: unique identifier of the task/assignment
- `title`: assignment title (uses `textbf`)
- `points`: how much points a task should give
- `description`: field for a potential desctiption

Example:

```
taskid; title; points; description
1; Assignment 1; 10; Example description;
2; Assignment 2; 0; \begin{itemize}\item Question 1\item Question 2\end{itemize};
3; Longer very important title; 25; ;
3a; Assignment 3a; 5; \textbf{Text 1};
3b; ; 1; \textcolor{javapurple}{Text 2};
```

As can be seen in the example: The assignments can be styled at will.
It is possible to add subtasks by using the `taskid` followed by a letter.
For these it is also recommended to use the description cell instead of
the title.
Furthermore it is possible to use `itemize`, `textcolor`, `lstinline`, `mathmode` or similar inside the text fields.

OBACHT: `taskid`s can be continuous but are not needed to be.
You can have ids beginning with `1` for every sheet or use arbitrary numbers.

### Group Points

Lastly a `.csv`-file is needed in which the points of each group for each assignment of the current sheet are saved.
Naming-pattern: `sheet_XX_points.csv`

Each row (`groupid`) needs to supply information for each assignment.
Example:

```
groupid; 1; 2; 3; 3a; 3b; 3c; 3d; 3e; 3f; 4; 4a; 4b; 4c; 4d
1; 6; 0; 22; 4; 1; 8; 1; 4; 4; 16; 6; 2; 3; 5;
2; 3; 0; 15; 4; 1; 4; 0; 2; 4; 5; 1; 1; 0; 3;
3; 1; 0; 10; 0; 0; 0; 2; 4; 4; 10; 6; 2; 2; 0;
```

OBACHT: This file needs to be present for all sheets, but the 
values do not matter. Therefore it can be filled with `0`s if this 
feature is not used.

# Settings

Inside the `.tex` file it is possible to modify the settings or
to `enable` or `disable` some features.

## Sheet Information

- define current event/course
    - `\def\coursename{example-coursename-1}` (`37`)
- define current year/semester
    - `\def\semester{2018-19}` (`40`)
- define sheet number
    - `\def\sheetnumber{02}` (`44`)
- define sheet number
    - `\def\sheetnumber{02}` (`44`)
- define tutor id
    - `\def\tutornumber{1}` (`47`)
- define language
    - `\def\pdflanguage{\english}` (`53`)

## Style Settings

- enable/disable name
    - `\newcommand{\showname}{\enable}` (`58`)
- enable/disable field of study
    - `\newcommand{\showstudy}{\enable}` (`59`)
- enable/disable person identifier
    - `\newcommand{\showpersonid}{\enable}` (`60`)
- enable/disable person identifier
    - `\newcommand{\showpersonid}{\disable}` (`60`)
- enable/disable tutor group identifier
    - `\newcommand{\showtutorgroupid}{\disable}` (`61`)
- enable/disable global group identifier
    - `\newcommand{\showgroupid}{\disable}` (`62`)
- enable/disable date
    - `\newcommand{\showdate}{\enable}` (`63`)
- enable/disable displaying points
    - `\newcommand{\showpoints}{\enable}` (`65`)
- set number of group columns
    - `\newcommand{\columns}{4}` (`68-70`)

## Database Settings

The database settings can also be modified to certain degree.

- select separator (for all `.csv`-files), default: `;`
    - `\DTLsetseparator{;}` (`75`)

For the columns of each `.csv` file are keys present,
this allows to have custom names inside the databases while still being
able to access them.

For the `particpants.csv`:
- `\def\personid{Matrikelnr}` (`82`)
- `\def\firstname{Vorname}` (`83`)
- `\def\lastname{Nachname}` (`84`)
- `\def\studyfield{Studiengaenge}` (`85`)
- `\def\droppedout{droppedout}` (`86`)

For the `groups.csv`:
<!--
- `\def\tutoridKey{tutorid}`
- `\def\groupidKey{groupid}`
- `\def\dateKey{date}`
- `\def\participantsKey{participants}`
- `\def\droppedoutKey{droppedout}` 
-->
- TODO

For the `sheet_XX.csv`:
<!-- - `\def\taskidKey{taskid}` -->
<!-- - `\def\titleKey{title}` -->
- `\def\pointsKey{points}` (`88`)
- TODO
<!-- - `\def\descriptionKey{description}` -->

The `sheet_XX_points.csv` has only the `groupid` column that is not an
arbitrary assignment number, and the `grouid`-key is reused from the `groups.csv`.

OBACHT: These do not work with `ä, ü, ö`.

Information about where to find the files:
- specify template for participants file
    - `\DTLloaddb{participants}{\semester_\coursename/participants.csv}`
- specify template for groups file
    - `\DTLloaddb{groups}{\semester_\coursename/groups.csv}`
- specify template for points file
    - `\DTLloaddb{points}{\semester_\coursename/sheet_\sheetnumber_points.csv}`
- specify template for assignments file
    - `\DTLloaddb{assignments}{\semester_\coursename/sheet_\sheetnumber.csv}`

# Visuals

This project implements some visual features to improve the usability.

1. The points of all major assignments (no subtasks) are automatically summed
and presented in the sum row
2. The total sum of possible points is also calculated an displayed
3. If a group has less than `50%` of the max points its sum cell is marked `red`
4. If a group has more than `95%` of the max points its sum cell is marked `green`
5. Columns of groups that did not participate in the current sheet are
printed `gray` to prohibit entering numbers into the column by accident
6. The header cells of groups that did not participate in the current sheet
are not printed (names and other information are redacted)
