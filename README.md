# Kyogas 
*(it's actually spelled "kiógas")*

Kyogas (file extension .`kyo`) is a minimalistic markup language with static typing that I made because I didn't have anything better to do, and because JSON is too verbose and I despise YAML using indentation for everything.


## Why should I use it?
Here are some advantages of Kyogas that other markup formats don't offer:
- No bloaty syntax 
- Easy and fast to type
- Intuitive error codes that actually tell you what went wrong
- Static typing
- and a lot more to come!

Before I explain the syntax, it's important for you to know that Kyogas is currently only implemented in C#. 
In the future, implementations will be made in other languages.

# Syntax

## Comments

Comments are only inline — no multi-line comments — and are marked with `|`

As mentioned before, Kyogas has static typing, which means that every key has a set type.

Here is a table comparing a Kyogas type to its C# counterpart:

|  Kyogas  | C#  |
|----|----|
|  str  |  string  |
|  int  |  int  |
|  flt  |  float  |
|  uint |  uint  |
|  byte |  byte  |
|  bool |  bool  |
|  arr<type>  | type[]  |

## Arrays

Arrays are started with `<-`, followed by the name/key, and closed with `->`

Valid: `arr<str> <-things` — this represents an array of strings named `things`.

invalid: `arr<str> things`

***Note that the closing line MUST be the array terminator ONLY. If there are random characters after or before it, the parser will throw an error.***

### Valid vs Invalid Arrays

Invalid: 
```
arr<str> <-showcase
    "super cool"
    "and awesome"
    "strings should"
    "go here"
    "!!!!"
-> hi mom!!
```

(notice the random string trailing the closing `->` symbol)

Valid:

```
arr<str> <-showcase
    "super cool"
    "and awesome"
    "strings should"
    "go here"
    "!!!!"
->
```

## Dictionaries

Dictionaries are technically in the form of Objects, but they should work for all your dictionary needs.

Example object for a sword: 

```
obj sword <==
    int dmg: 45
    flt range: 6.7
    str name: "Sword"
    byte cost: 255
==>
```

## Null
You can assign the equivalent to `null` to a key with the `empty` keyword:
`str name: empty` = `string name = null;`

# Example snippet

```
| A player save file for an RPG
str name: player
byte lvl: 5
uint gold: 358
uint xp: 44
byte hp: 100
byte max-hp: 100
byte defense: 4
byte attack: 45
```

Kyogas compiles into C# variables. We are still working on functionality to turn C# objects into Kyogas, however.

# Resources

Also see the [Kyogas website](https://pixelqualitysoftware.github.io/kyogas_website/index.html) and the [error index](https://pixelqualitysoftware.github.io/kyogas_website/errors.html)
