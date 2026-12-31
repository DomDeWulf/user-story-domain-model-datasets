# How the domain models are annotated

This document explains how three experts create a domain model from the user stories of a project. The work is done in one Excel workbook per project, in which the experts first decide individually and then agree on a shared result. The first workbook is [ArchivesSpace](../projects/archivesspace/archivesspace.xlsx).

The process has three steps: classes, associations and attributes. Each step builds on the result of the previous one.

| Step | Individual decisions | Agreed result |
|---|---|---|
| 1. Classes | Sheet "Classes" | Sheet "Agreed classes" |
| 2. Associations | Sheet "Associations" | Sheet "Agreed associations" |
| 3. Attributes | Sheet "Attributes" | Sheet "Agreed attributes" |

## Working in the workbook

- Each expert has their own columns ("Expert 1", "Expert 2", "Expert 3") and fills in only those.
- Only the yellow cells are filled in.
- The experts decide independently and do not look at each other's columns before the discussion.
- A red cell marks a duplicate entry, or an association that has both a name and a reason for rejection.

## Step 1: Classes

The sheet lists all class candidates of the project. [How class candidates are extracted](class-candidate-rules.md) explains where they come from. For each candidate, an expert either leaves the reason empty to keep it or chooses one reason to reject it:

| Reason | Meaning |
|---|---|
| redundant | Same concept as another class; the more descriptive name is kept |
| irrelevant | Has little or nothing to do with the problem |
| vague | Unclear boundaries or too broad |
| attribute | Only describes another object; it is considered again in step 3 |
| operation | An action, not a thing; it is kept if it has features of its own |
| role | Only a role in an association; the intrinsic class is used instead (Person, not Owner) |
| implementation | Technical construct that is not part of the real-world domain |
| derived | Can be derived from other classes |

The experts then discuss their decisions and enter the agreed classes, without empty rows in between. The workbook supports up to 35 agreed classes.

## Step 2: Associations

All pairs of agreed classes appear automatically. To keep a pair, an expert enters a name and the stories that support it. To reject it, they choose a reason:

| Reason | Meaning |
|---|---|
| irrelevant | No relationship, or outside the problem |
| implementation | Concerns only the technical solution |
| action | A transient event; if it implies a lasting relationship, that relationship is kept and named accordingly |
| ternary | Involves three classes; the binary associations are used instead |
| derived | Follows from other associations |

**Names** say what the relationship is, not how it came about: "Bank holds Account", not "Bank computer maintains accounts". They are read from Class A to Class B. If a name only fits the other way round, the passive is used ("Account is held by Bank").

The experts then discuss their decisions and enter the agreed associations. The two classes can be swapped here to make the name easier to read. Two kinds of associations that do not appear among the pairs are also added here:

- a second meaning for the same pair, such as "owns" and "drives"
- a class related to itself, such as "Person manages Person"

The agreed classes must not change once this step has started. The pairs would move, but the experts' answers would stay in their old rows.

## Step 3: Attributes

The experts first list the candidate attributes together. Each candidate has:

- **Owner:** a class, or an association written as Class-Class if the value only exists for that link. For example, a membership date belongs to Person-Club.
- **Stories:** the user stories that support it.
- **Evidence:** "stated" if the user stories support it, or "inferred" if it comes from domain knowledge.

Each expert then leaves the reason empty to keep the attribute or chooses one reason to reject it:

| Reason | Meaning |
|---|---|
| object | Exists independently or refers to a class; it is modeled as a class or association |
| derived | Can be computed from other values, such as an age |
| identifier | Internal ID that does not exist in the domain |
| internal | Internal state that is invisible from outside |
| fineDetail | Minor detail that hardly matters |
| implementation | Exists only for the technical solution |
| irrelevant | Not relevant to the problem |

Finally, the experts discuss their decisions and enter the agreed attributes.

## Example

This story is not part of the dataset:

> As a member, I want to see the due date of my borrowed books, so that I return them on time.

| Step | Result |
|---|---|
| Classes | `Member` and `Book` are kept; `DueDate` is rejected as an attribute |
| Associations | Member **borrows** Book |
| Attributes | `dueDate` belongs to Member-Book, because it only exists while a member has borrowed a book; evidence: stated |

## Sources

- Blaha, M., & Rumbaugh, J. (2005). *Object-Oriented Modeling and Design with UML*, Sec. 12.2.
- Bragilovski et al. (2025). [Leveraging machines to derive domain models from user stories](https://doi.org/10.1007/s00766-025-00442-9), Sec. 3.

Association names and attributes extend the procedure of Bragilovski et al.
