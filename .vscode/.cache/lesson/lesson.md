# Lesson: 52: Reverse List Builder

Cheat concern: medium

## Estimated time

~30 minutes

## Goal

Write a C# program that stores five numbers in a list and shows them in reverse order with a loop.

## Concepts

List<int>, Add(), Count, a for loop that counts down, and positions in a list.

## Instructions (step by step)

Lesson: Reverse List Builder. The student writes a C# program that stores five numbers in a list and shows them in reverse order with a loop.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Fill the list. The student asks for five numbers in a loop, converts them, and adds them to a list. Let the student do this alone. A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. Show them. The program shows the numbers in the order they were entered. string.Join is fine here.
4. Backward. New idea: a for loop can start at the last position and count down with i--. Ask which position is the last one, and which one the loop must still visit. Show the rocket example.
5. Same layout. The numbers should be separated like in the example. A comma too many at the end is a good small problem: one way is to build a second list, another is to check for the last number.
6. Test it. Have the student try the example, and five numbers where two are the same. list.Reverse() exists, but this assignment practices the loop.
7. Explain it. Ask the student, in their own words, where the reverse loop starts, where it stops, and why.

Common mistakes: starting at Count so the program stops with an error, i > 0 which leaves out the first number, i++ in a loop that should count down, calling Reverse() and skipping the loop, comparing the text and not the numbers.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Write down the positions the loop visits, first to last, before running it. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Store five numbers**
   Student must show: A loop reads five numbers and adds them to a list.
3. **Show the numbers**
   Student must show: The numbers are shown in the order they were entered.
4. **Loop in reverse**
   Student must show: A for loop goes from the last position down to 0 and shows every number once.
5. **Test the order**
   Student must show: The student compared both lines, and the second is exactly the first one backward.
6. **Explain it**
   Student must show: The student explains in their own words where the reverse loop starts, where it stops, and why.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 25 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 20 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 15 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Counting down

```csharp
for (int i = 3; i >= 1; i--)
    Console.WriteLine(i);
Console.WriteLine("Liftoff");
```

### The last position

```csharp
List<string> line = new List<string> { "Ann", "Raj", "Mei" };
Console.WriteLine(line[line.Count - 1]);
Console.WriteLine(line[0]);
```

### A comma only between values

```csharp
string[] days = { "Mon", "Wed", "Fri" };
for (int i = 0; i < days.Length; i++)
{
    Console.Write(days[i]);
    if (i < days.Length - 1)
        Console.Write(", ");
}
Console.WriteLine();
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
