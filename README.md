# C# practice projects

Four small console projects I wrote while learning C#. Each one is its own folder, and each runs with `dotnet run` (.NET 8 or newer).

| Project | What's in it |
|---|---|
| [Calculator](Calculator/) | Expression parser (recursive descent) that builds an expression tree |
| [ProblemSolving](ProblemSolving/) | 11 classic algorithms with a runner that checks its own answers |
| [NumberGuessing](NumberGuessing/) | Guessing game that narrows the range, with input validation |
| [PasswordGenerator](PasswordGenerator/) | Uses `RandomNumberGenerator` and a Fisher-Yates shuffle |

```bash
cd Calculator
dotnet run
```

Along the way I used pattern matching, switch expressions, tuples, ranges, local functions and LINQ.

Mahmoud Saleh
