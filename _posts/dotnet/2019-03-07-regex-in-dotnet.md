---
layout: post
author: Wouter Van Schandevijl
title:  ".NET Regex Tutorial"
date:   2019-04-19 01:00:00
desc: >
  Basic .NET Regex cheat sheet
bigimg:
  url: regex-water-big.png
  desc: Unsplash picture by Àlex Folguera
  origin: https://unsplash.com/photos/eSfsjp6xuYU
img:
  url: regex-matches.jpg
  desc: Picture by Devin Avery
  origin: https://unsplash.com/photos/ZsgPd6ovNag
categories: dotnet
tags: [cheat-sheet,regex]
series: regex
interesting:
  - url: http://blog.stevenlevithan.com/archives/balancing-groups
    desc: "Steven Levithan: Fun with .NET Regex Balancing Groups"
toc:
  title: 🔥 .NET Regex
last_modified_at: 2026-12-13
updates:
  - date: 2026-12-13
    desc: "Added GeneratedRegex, Escape, Split, NonBacktracking and RightToLeft"
---

Not nearly as confusing as it is in JavaScript.

```c#
using System.Text.RegularExpressions;

bool isMatch = Regex.IsMatch("input", @"\w+", RegexOptions.None);
Match match = Regex.Match("input", @"\w+");
MatchCollection matches = Regex.Matches("input", @"\w+");
string result = Regex.Replace("input", @"(\w+)", "$1");
```


<!--more-->

The static methods cache the last 15 patterns (`Regex.CacheSize`).
When executing the same regex many times, keep a `Regex` instance around,
or better, use [GeneratedRegex](#generatedregex).

Its methods may throw a [`RegexMatchTimeoutException`](https://docs.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regexmatchtimeoutexception?)



<!--block1-->


## Creation

```csharp
var regex = new Regex(@"\d+", RegexOptions.None);

var commentedRegex = new Regex("""
  \d    # Any digit
  [ ]   # Literal space
  [0-9] # With character class
  """, RegexOptions.IgnorePatternWhitespace);
Assert.Matches(commentedRegex, "1 2");

// Escape user input before using it in a pattern
string pattern = Regex.Escape("1+1=2?");
Assert.Equal(@"1\+1=2\?", pattern);
```

- `RegexOptions.Compiled`: Increased startup time for decreased execution time.
- `RegexOptions.IgnoreCase`.
- `RegexOptions.ExplicitCapture`: Only explicitly named/numbered groups are captured. (Skip the `(?:…)`).
- `RegexOptions.Multiline`: `^` and `$` match beginning and end of line.
- `RegexOptions.Singleline`: `.` matches `\n`.
- `RegexOptions.NonBacktracking` (.NET 7): Matching in linear time, so no catastrophic backtracking. Doesn't support all constructs, such as backreferences.
- `RegexOptions.RightToLeft`: Search from the end: `Regex.Match("1-22-333", @"\d+", RegexOptions.RightToLeft)` matches `333`.


## Tes A Match

```csharp
Match match = Regex.Match("1-22-333", @"(\d+)-(\d+)-(\d+)(-\d+)?");

IReadOnlyList<Group> groups = match.Groups;
Assert.Equal(5, groups.Count);

Assert.Equal("1-22-333", groups.First().Value);

Group one = match.Groups.OfType<Group>().Skip(1).First();
Assert.Equal("1", one.Value);

Group fours = match.Groups.OfType<Group>().Last();
Assert.False(fours.Success);
```

### Multiple Named Matches

```csharp
string pattern = @"(?<one>\d+)-(?<two>\d+)";
IReadOnlyList<Match> matches = Regex.Matches("1-22, 1-2", pattern);

Assert.Equal(2, matches.Count);

Match first = matches[0];
Assert.Equal("1-22", first.Value);

Match second = matches[^1]; // Like: matches.Last()
Assert.Equal("1-2", second.Value);


IReadOnlyList<Group> groups = first.Groups;
Group one = groups.Skip(1).First();
Assert.Equal("one", one.Name);
Assert.Equal("1", one.Value);
```


## Split

```c#
string[] parts = Regex.Split("1, 22,333", @",\s*");
Assert.Equal(["1", "22", "333"], parts);

// Captured groups end up in the result
Assert.Equal(["1", "-", "2"], Regex.Split("1-2", "(-)"));
```


## Replace

### Basic Usage

```c#
var regex = new Regex(@"(\d)-(\d+)");
var result = regex.Replace("1-22", "$1+$2");
Assert.Equal("1+22", result);

result = Regex.Replace("1", @"(?<amount>\d+)", "$$ ${amount}");
Assert.Equal("$ 1", result);
```

### Replace with Function

```c#
string input = "Hello World!";
string pattern = @"Hello";

var result = Regex.Replace(input, pattern, (Match m) => $"<b>{m.Value}</b>");
Assert.Equal("<b>Hello</b> World!", result);
```

### Other Substitutions

- `$&` : entire match
- ```$```` : before
- `$'` : after
- `$+` : last captured group
- `$_` : entire input string


### GeneratedRegex

Since .NET 7, a source generator writes the matching code at build time.
The analyzer suggests it with [SYSLIB1045](https://learn.microsoft.com/en-us/dotnet/fundamentals/syslib-diagnostics/syslib1040-1049).

```csharp
public partial class RegexTests
{
  [GeneratedRegex(@"(\d+)-(\d+)")]
  private static partial Regex DashedNumbers { get; }

  [Fact]
  public void Regex_GeneratedAtCompileTime()
  {
    Match match = DashedNumbers.Match("1-22");
    Assert.Equal("22", match.Groups[2].Value);
  }
}
```

The partial property needs .NET 9 (C# 13).
On .NET 7 and 8, use a method instead: `private static partial Regex DashedNumbers();`

| Creation                  | Pattern parsed     | Matching                      | Startup | Matching speed |
|---------------------------|--------------------|-------------------------------|---------|----------------|
| `new Regex(pattern)`      | every construction | interpreted                   | fast    | slow           |
| `Regex.Match(input, pat)` | first call, cached | interpreted                   | fast    | slow           |
| `RegexOptions.Compiled`   | every construction | IL emitted at runtime         | slow    | fast           |
| `[GeneratedRegex]`        | at build time      | C# generated at build time    | none    | fast           |

With `[GeneratedRegex]`:

- An invalid pattern is a build error instead of an `ArgumentException` at runtime.
- F12 on `DashedNumbers` shows the generated C#, with comments explaining what each part of the pattern does.
- It works with Native AOT and trimming. `RegexOptions.Compiled` falls back to the interpreter there.
- The pattern must be a constant: build patterns from user input with `new Regex()`.
