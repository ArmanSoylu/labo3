# Lab 3: small programs in three languages

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)

University lab exercises.

| Program | Language | What it does |
|---|---|---|
| [`pi number.py`](pyhton/pi%20number.py) | Python | Approximates π with the Leibniz series and shows how many steps each precision needs |
| [`function encrypt.js`](javascript/function%20encrypt.js) | JavaScript | Encrypts text by shifting character codes, and decrypts it again |
| [`dice roll.cs`](csharp/dice%20roll.cs) | C# | Rolls two dice about 100 times and counts the sums |
| [`#Guess the number.py`](tests/%23Guess%20the%20number.py) | Python | Number guessing game |
| [`javascript test1.js`](tests/javascript%20test1.js) | JavaScript | The same game for the browser |

## Known mistakes

- `function encrypt.js` contains `i%lt;` where `i<` belongs, so it does not run.
- `dice roll.cs` uses `=+` instead of `++`, so it stores the last roll instead of counting. It is also only a `Main` method and needs a class around it.
