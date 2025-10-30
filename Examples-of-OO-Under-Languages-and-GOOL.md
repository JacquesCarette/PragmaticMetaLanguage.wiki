# GOOL

[GOOL](https://arxiv.org/pdf/1911.11824) is a Generic Object-Oriented Language.  GOOL is an example of an over language for the following under languages: Python, Java, C#, and C++.

To better understand the relationship between GOOL and the under languages, we will collect examples of different features that the 4 target languages share and show the syntax of each feature in that language.  (ChatGPT was used to write some of the code examples to save time.)

## Evaluation of a mathematical expression

$x^3 + 3 \sin(y) + e^{-z/2}$

### Python

```


import math

# x, y, z are numbers (float)
result = x**3 + 3 * math.sin(y) + math.exp(-z / 2)
```

### Java

```
// x, y, z are double
double result = Math.pow(x, 3) + 3 * Math.sin(y) + Math.exp(-z / 2.0);
```

### C#

```
// using System;
// x, y, z are double
double result = Math.Pow(x, 3) + 3 * Math.Sin(y) + Math.Exp(-z / 2.0);
```

### C++

#include <cmath>

```
// x, y, z are double
double result = std::pow(x, 3) + 3 * std::sin(y) + std::exp(-z / 2.0);
```

## For-each Loops (from [GOOL](https://arxiv.org/pdf/1911.11824) paper)

### Python

```
for age in ages:
```

### Java

```
for ( int age : ages) {
```

### C#

```
foreach ( int age in ages) {
```

### C++

```
for ( std :: vector<int >:: iterator age = ages .begin (); age != ages . end (); age++) {
```

## List Slicing

## Printing

## Procedures with input, output and input-output parameters

etc.
