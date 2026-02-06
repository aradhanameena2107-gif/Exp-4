AIM: Study of sets in Python

THEORY : Python Sets

- A Set is an unordered collection of items where every element is unique (no duplicates) and must be immutable (though the set itself is mutable). In Python, sets are written with curly brackets {}.

Key Characteristics:

- Unordered: The items in a set do not have a defined order; they may appear in a different order every time you use them and cannot be referred to by index or key.

- Unchangeable (Immutable Elements): While you can add or remove items from a set, the individual elements must be of an immutable type (like strings, ints, or tuples).

- Unique Elements: Sets automatically filter out duplicate values. If you try to add "apple" to a set that already contains it, the set remains unchanged.

- Frozensets: A frozenset is a version of a set that is itself immutable. Once created, you cannot add or remove elements.


Set Operations:

Sets are mathematically powerful, allowing for operations that compare different collections:

- Union (|): Combines elements from both sets.

- Intersection (&): Finds elements present in both sets.

- Difference (-): Finds elements in the first set that are not in the second.

- Symmetric Difference (^): Finds elements present in either of the sets, but not both.

ALGORITHM:

Problem 1: Unique Event Participants

Objective: Remove duplicate registrations from a list of names.

1. Initialize a list named participants containing several names, including duplicate entries.

2. Convert the list into a set using the set() constructor. This automatically removes all duplicate values because sets only store unique elements.

3. Store the result in a new variable unique_participants.

4. Display the final collection of unique names.

Problem 2: Common Elective Subjects

Objective: Identify subjects chosen by all three students.

1. Define three separate sets (student1, student2, and student3), each containing a collection of subject strings.

2. Apply the Intersection operation using the & operator across all three sets.

3. Ientify elements that exist simultaneously in all three sets.

4. Print the resulting set containing only the common subjects.

Problem 3: Club Membership Analysis

Objective: Find students enrolled in both clubs and those enrolled in only one.

1. Create two sets: Football and Cricket, containing the names of members in each respective club.

2. Intersection Logic: Use the & operator to find students present in both the Football set and the Cricket set.

3. Symmetric Difference Logic: Use the ^ operator to find students who are in the Football set or the Cricket set, but not both.

4. Output both the list of dual-club members and single-club members.

Problem 4: Absent Students

Objective: Find students who are in the master list but not in the attendance list.

1. Initialize a set named students containing the names of all enrolled students.

2. Initialize a set named present containing the names of students who attended.

3. Difference Logic:

- Use the subtraction operator - to perform a Set Difference (students - present).

- This removes all names found in the present set from the total students set.

4. Display the resulting absent set.

Problem 5: Remove Invalid Entries

Objective: Update a course list by removing a specific discontinued code.

1. Define a set named courses containing various course codes.

2. Modification:

- Use the .discard() method on the courses set.

- Pass the specific string (e.g., "Python") as the argument to remove it from the collection.

3. Display the updated courses set to verify the element has been removed.

CONCLUSION:

The experiments conducted in this notebook demonstrate that Sets are a highly efficient and specialized data structure in Python for managing collections of unique data. By leveraging set properties, we can perform complex data comparisons with minimal code compared to using lists.
