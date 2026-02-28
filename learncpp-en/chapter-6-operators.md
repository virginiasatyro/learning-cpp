# Chapter 5 - Operators

## [6.1 Operator precedence and associativity](https://www.learncpp.com/cpp-tutorial/operator-precedence-and-associativity/)

### Chapter introduction

- An **operation** is a mathematical process involving zero or more input values (called **operands**) that produces a new value (called an output value). 
- The specific operation to be performed is denoted by a construct (typically a symbol or pair of symbols) called an **operator**.

### Operator precedence

- To assist with parsing a compound expression, all operators are assigned a level of precedence. Operators with a higher **precedence** level are grouped with operands first.

### Operator associativity

- If two operators with the same precedence level are adjacent to each other in an expression, the operator’s **associativity** tells the compiler whether to evaluate the operators (not the operands!) from left to right or from right to left.

### Table of operator precedence and associativity

### Parenthesization

### Use parenthesis to make compound expressions easier to understand

- <span style="color:green">**BEST PRACTICE**</span>: Use parentheses to make it clear how a non-trivial compound expression should evaluate (even if they are technically unnecessary).

```C++
x = (y + z + w);   // instead of this
x = y + z + w;     // it's okay to do this

x = ((y || z) && w); // instead of this
x = (y || z) && w;   // it's okay to do this

x = (y *= z); // expressions with multiple assignments still benefit from parenthesis
```

- <span style="color:green">**BEST PRACTICE**</span>: Expressions with a single assignment operator do not need to have the right operand of the assignment wrapped in parenthesis.

### Value computation of operations

- The C++ standard uses the term **value computation** to mean the execution of operators in an expression to produce a value. The precedence and association rules determine the order in which value computation happens.
- For example, given the expression `4 + 2 * 3`, due to the precedence rules this groups as `4 + (2 * 3)`. The value computation for `(2 * 3)` must happen first, so that the value computation for `4 + 6` can be completed.

### Evaluation of operands

- The C++ standard (mostly) uses the term **evaluation** to refer to the evaluation of operands.
- For example, given expression a + b, a will be **evaluated** to produce some value, and b will be evaluated to produce some value.

### The order of evaluation of operands (including function arguments) is mostly unspecified

- <span style="color:red">**WARNING**</span>: Ensure that the expressions (or function calls) you write are not dependent on operand (or argument) evaluation order.

## [6.2 Arithmetic operators](https://www.learncpp.com/cpp-tutorial/arithmetic-operators/)

### Unary arithmetic operators

|Operator	| Symbol	| Form	| Operation |
| ------- | ------- | ----- | --------- |
| Unary plus |	  + |	+x	| Value of x |
|Unary minus	|-	| -x	| Negation of x |

- **Unary operators** are operators that only take one operand.

### Binary arithmetic operators

| Operator       | Symbol | Form  | Operation                       |
| -------------- | ------ | ----- | ------------------------------- |
| Addition       | +      | x + y | x plus y                        |
| Subtraction    | -      | x - y | x minus y                       |
| Multiplication | *      | x * y | x multiplied by y               |
| Division       | /      | x / y | x divided by y                  |
| Remainder      | %      | x % y | The remainder of x divided by y |

### Integer and floating point division

- **Floating point division** returns a floating point value, and the fraction is kept.
- **Integer division** drops any fractions and returns an integer value.

### Using `static_cast<>` to do floating point division with integers

```C++
#include <iostream>

int main()
{
    constexpr int x{ 7 };
    constexpr int y{ 4 };

    std::cout << "int / int = " << x / y << '\n';
    std::cout << "double / int = " << static_cast<double>(x) / y << '\n';
    std::cout << "int / double = " << x / static_cast<double>(y) << '\n';
    std::cout << "double / double = " << static_cast<double>(x) / static_cast<double>(y) << '\n';

    return 0;
}
// int / int = 1
// double / int = 1.75
// int / double = 1.75
// double / double = 1.75
```

### Dividing by 0 and 0.0

- Integer division with a divisor of `0` will cause undefined behavior.
- The result of dividing by floating point value `0.0` is implementation-defined 

### Arithmetic assignment operators

| Operator                  | Symbol | Form   | Operation                       |
| ------------------------- | ------ | ------ | ------------------------------- |
| Addition assignment       | +=     | x += y | Add y to x                      |
| Subtraction assignment    | -=     | x -= y | Subtract y from x               |
| Multiplication assignment | *=     | x *= y | Multiply x by y                 |
| Division assignment       | /=     | x /= y | Divide x by y                   |
| Remainder assignment      | %=     | x %= y | Put the remainder of x / y in x |

### Modifying and non-modifying operators

- An operator that can modify the value of one of its operands is informally called a **modifying operator**.
  - The assignment operators, including the standard assignment operator (`=`), the arithmetic assignment operators (`+=`, `-=`, `*=`, `/=`, and `%=`), and the bitwise assignment operators (`<<=`, `>>=`, `&=`, `|=` and `^=`).
  - The increment and decrement operators (`++` and `--` respectively). 

## [6.3 Remainder and Exponentiation](https://www.learncpp.com/cpp-tutorial/remainder-and-exponentiation/)

### The remainder operator (`operator%`)

- The **remainder operator** (also commonly called the **modulo operator** or **modulus operator**) is an operator that returns the remainder after doing an integer division.

### Remainder with negative numbers

- The remainder operator can also work with negative operands. `x % y` always returns results with the sign of `x`.

- <span style="color:green">**BEST PRACTICE**</span>: Prefer to compare the result of the remainder operator (`operator%`) against 0 if possible.

### Where’s the exponent operator?

```C++
#include <cmath>

double x{ std::pow(3.0, 4.0) }; // 3 to the 4th power
```

- If you want to do integer exponentiation, you’re best off using your own function to do so.

- <span style="color:red">**WARNING**</span>: In the vast majority of cases, integer exponentiation will overflow the integral type. This is likely why such a function wasn’t included in the standard library in the first place.

## [6.4 Increment/decrement operators, and side effects](https://www.learncpp.com/cpp-tutorial/increment-decrement-operators-and-side-effects/)

### Incrementing and decrementing variables

| Operator                           | Symbol | Form | Operation                                      |
| ---------------------------------- | ------ | ---- | ---------------------------------------------- |
| Prefix increment (pre-increment)   | ++     | ++x  | Increment x, then return x                     |
| Prefix decrement (pre-decrement)   | --     | --x  | Decrement x, then return x                     |
| Postfix increment (post-increment) | ++     | x++  | Copy x, then increment x, then return the copy |
| Postfix decrement (post-decrement) | --     | x--  | Copy x, then decrement x, then return the copy |

### Prefix increment and decrement

```C++
#include <iostream>

int main()
{
    int x { 5 };
    int y { ++x }; // x is incremented to 6, x is evaluated to the value 6, and 6 is assigned to y

    std::cout << x << ' ' << y << '\n';
    return 0;
}
// 6 6
```

### Postfix increment and decrement

```C++
#include <iostream>

int main()
{
    int x { 5 };
    int y { x++ }; // x is incremented to 6, copy of original x is evaluated to the value 5, and 5 is assigned to y

    std::cout << x << ' ' << y << '\n';
    return 0;
}
// 6 5
```

### When to use prefix vs postfix

- <span style="color:green">**BEST PRACTICE**</span>: Favor the prefix versions, as they are more performant and less likely to cause surprises.

### Side effects can cause order of evaluation issues

### The sequencing of side effects

- <span style="color:red">**WARNING**</span>: C++ does not define the order of evaluation for function arguments or the operands of operators.

- <span style="color:red">**WARNING**</span>: Don’t use a variable that has a side effect applied to it more than once in a given statement. If you do, the result may be undefined. One exception is for simple assignment expressions such as `x = x + y` (which is essentially equivalent to `x += y`).

## [6.5 The comma operator](https://www.learncpp.com/cpp-tutorial/the-comma-operator/)

| Operator | Symbol | Form | Operation                             |
| -------- | ------ | ---- | ------------------------------------- |
| Comma    | ,      | x, y | Evaluate x then y, returns value of y |

- The **comma operator**  `,` allows you to evaluate multiple expressions wherever a single expression is allowed. The comma operator evaluates the left operand, then the right operand, and then returns the result of the right operand.

```C++
z = (a, b); // evaluate (a, b) first to get result of b, then assign that value to variable z.
z = a, b; // evaluates as "(z = a), b", so z gets assigned the value of a, and b is evaluated and discarded.
```

- This makes the comma operator somewhat dangerous to use.
- In almost every case, a statement written using the comma operator would be better written as separate statements. 

- <span style="color:green">**BEST PRACTICE**</span>: Avoid using the comma operator, except within for loops.

### Comma as a separator

```C++
void foo(int x, int y) // Separator comma used to separate parameters in function definition
{
    add(x, y); // Separator comma used to separate arguments in function call
    constexpr int z{ 3 }, w{ 5 }; // Separator comma used to separate multiple variables being defined on the same line (don't do this)
}
```

## [6.6 The conditional operator](https://www.learncpp.com/cpp-tutorial/the-conditional-operator/)

| Operator    | Symbol | Form      | Meaning                                                        |
| ----------- | ------ | --------- | -------------------------------------------------------------- |
| Conditional | ?:     | c ? x : y | If conditional c is true then evaluate x, otherwise evaluate y |

- The **conditional operator** `?:` (also sometimes called the **arithmetic if operator**) is a **ternary operator** (an operator that takes 3 operands). 

### An example

```C++
#include <iostream>

int getValue()
{6
    std::cout << "Enter a number: ";
    int x{};
    std::cin >> x;
    return x;
}

int main()
{
    int x { getValue() };
    int y { getValue() };
    int max { (x > y) ? x : y };
    std::cout << "The max of " << x <<" and " << y << " is " << max << ".\n";

    return 0;
}
```

### The conditional operator evaluates as part of an expression

```C++
#include <iostream>

int main()
{
    constexpr bool inBigClassroom { false };
    constexpr int classSize { inBigClassroom ? 30 : 20 };
    std::cout << "The class size is: " << classSize << '\n';

    return 0;
}
```

### Parenthesizing the conditional operator

- <span style="color:green">**BEST PRACTICE**</span>: Parenthesize the entire conditional operation (including operands) when used in a compound expression. For readability, consider parenthesizing the condition if it contains any operators (other than the function call operator).

### The type of the expressions must match or be convertible

```C++
#include <iostream>

int main()
{
    std::cout << (true ? 1 : 2) << '\n';    // okay: both operands have matching type int

    std::cout << (false ? 1 : 2.2) << '\n'; // okay: int value 1 converted to double

    std::cout << (true ? -1 : 2u) << '\n';  // surprising result: -1 converted to unsigned int, result out of range

    return 0;
}
```

### So when should you use the conditional operator?

- Initializing an object with one of two values.
- Assigning one of two values to an object.
- Passing one of two values to a function.
- Returning one of two values from a function.
- Printing one of two values.

- <span style="color:green">**BEST PRACTICE**</span>: Prefer to avoid the conditional operator in complicated expressions.

## [6.7 Relational operators and floating point comparisons](https://www.learncpp.com/cpp-tutorial/relational-operators-and-floating-point-comparisons/)

- **Relational operators** are operators that let you compare two values

| Operator               | Symbol | Form   | Operation                                                |
| ---------------------- | ------ | ------ | -------------------------------------------------------- |
| Greater than           | >      | x > y  | true if x is greater than y, false otherwise             |
| Less than              | <      | x < y  | true if x is less than y, false otherwise                |
| Greater than or equals | >=     | x >= y | true if x is greater than or equal to y, false otherwise |
| Less than or equals    | <=     | x <= y | true if x is less than or equal to y, false otherwise    |
| Equality               | ==     | x == y | true if x equals y, false otherwise                      |
| Inequality             | !=     | x != y | true if x does not equal y, false otherwise              |

### Boolean conditional values

- <span style="color:green">**BEST PRACTICE**</span>: Don’t add unnecessary `==` or `!=` to conditions. It makes them harder to read without offering any additional value.

### Comparison of calculated floating point values can be problematic

```C++
#include <iostream>

int main()
{
    constexpr double d1{ 100.0 - 99.99 }; // should equal 0.01 mathematically
    constexpr double d2{ 10.0 - 9.99 }; // should equal 0.01 mathematically

    if (d1 == d2)
        std::cout << "d1 == d2" << '\n';
    else if (d1 > d2)
        std::cout << "d1 > d2" << '\n';
    else if (d1 < d2)
        std::cout << "d1 < d2" << '\n';

    return 0;
}
// d1 = 0.010000000000005116
// d2 = 0.0099999999999997868
```

### Floating point less-than and greater-than

- When the less-than `<`, greater-than `>`, less-than-equals `<=`, and greater-than-equals `>=` operators are used with floating point values, they will produce a reliable answer in most cases (when the value of the operands is not similar).
- However, if the operands are almost identical, these operators should be considered unreliable.

### Floating point equality and inequality

```C++
#include <iostream>

int main()
{
    std::cout << std::boolalpha << (0.3 == 0.2 + 0.1); // prints false

    return 0;
}
```

- <span style="color:red">**WARNING**</span>: Avoid using `operator==` and `operator!=` to compare floating point values if there is any chance those values have been calculated.

- <span style="color:green">**TIP**</span>: It is safe to compare a floating point literal with a variable of the same type that has been initialized with a literal of the same type, so long as the number of significant digits in each literal does not exceed the minimum precision for that type. Float has a minimum precision of 6 significant digits, and double has a minimum precision of 15 significant digits. It is generally not safe to compare floating point literals of different types.

### Comparing floating point numbers (advanced / optional reading)

- The most common method of doing floating point equality involves using a function that looks to see if two numbers are almost the same. If they are “close enough”, then we *call them equal*. 
- The value used to represent “close enough” is traditionally called **epsilon** - generally defined as a small positive number (e.g. 0.00000001, sometimes written 1e-8).

```C++
#include <cmath> // for std::abs()

// absEpsilon is an absolute value
bool approximatelyEqualAbs(double a, double b, double absEpsilon)
{
    // if the distance between a and b is less than or equal to absEpsilon, then a and b are "close enough"
    return std::abs(a - b) <= absEpsilon;
}
```

```C++
#include <algorithm> // for std::max
#include <cmath>     // for std::abs

// Return true if the difference between a and b is within epsilon percent of the larger of a and b
bool approximatelyEqualRel(double a, double b, double relEpsilon)
{
	return (std::abs(a - b) <= (std::max(std::abs(a), std::abs(b)) * relEpsilon));
}
```

```C++
// Return true if the difference between a and b is less than or equal to absEpsilon, or within relEpsilon percent of the larger of a and b
bool approximatelyEqualAbsRel(double a, double b, double absEpsilon, double relEpsilon)
{
    // Check if the numbers are really close -- needed when comparing numbers near zero.
    if (std::abs(a - b) <= absEpsilon)
        return true;

    // Otherwise fall back to Knuth's algorithm
    return approximatelyEqualRel(a, b, relEpsilon);
}
```

### Making the `approximatelyEqual` functions constexpr

```C++
// C++23 version
#include <algorithm> // for std::max
#include <cmath>     // for std::abs (constexpr in C++23)

// Return true if the difference between a and b is within epsilon percent of the larger of a and b
constexpr bool approximatelyEqualRel(double a, double b, double relEpsilon)
{
	return (std::abs(a - b) <= (std::max(std::abs(a), std::abs(b)) * relEpsilon));
}

// Return true if the difference between a and b is less than or equal to absEpsilon, or within relEpsilon percent of the larger of a and b
constexpr bool approximatelyEqualAbsRel(double a, double b, double absEpsilon, double relEpsilon)
{
    // Check if the numbers are really close -- needed when comparing numbers near zero.
    if (std::abs(a - b) <= absEpsilon)
        return true;

    // Otherwise fall back to Knuth's algorithm
    return approximatelyEqualRel(a, b, relEpsilon);
}
```

C++23 version:

```C++
// C++14/17/20 version
#include <algorithm> // for std::max
#include <iostream>

// Our own constexpr implementation of std::abs (for use in C++14/17/20)
// In C++23, use std::abs
// constAbs() can be called like a normal function, but can handle different types of values (e.g. int, double, etc...)
template <typename T>
constexpr T constAbs(T x)
{
    return (x < 0 ? -x : x);
}

// Return true if the difference between a and b is within epsilon percent of the larger of a and b
constexpr bool approximatelyEqualRel(double a, double b, double relEpsilon)
{
    return (constAbs(a - b) <= (std::max(constAbs(a), constAbs(b)) * relEpsilon));
}

// Return true if the difference between a and b is less than or equal to absEpsilon, or within relEpsilon percent of the larger of a and b
constexpr bool approximatelyEqualAbsRel(double a, double b, double absEpsilon, double relEpsilon)
{
    // Check if the numbers are really close -- needed when comparing numbers near zero.
    if (constAbs(a - b) <= absEpsilon)
        return true;

    // Otherwise fall back to Knuth's algorithm
    return approximatelyEqualRel(a, b, relEpsilon);
}

int main()
{
    // a is really close to 1.0, but has rounding errors
    constexpr double a{ 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 };

    constexpr double relEps { 1e-8 };
    constexpr double absEps { 1e-12 };

    std::cout << std::boolalpha; // print true or false instead of 1 or 0

    constexpr bool same { approximatelyEqualAbsRel(a, 1.0, absEps, relEps) };
    std::cout << same << '\n';

    return 0;
}
```

## [6.8 Logical operators](https://www.learncpp.com/cpp-tutorial/logical-operators/)

| Operator    | Symbol | Example Usage | Operation                                                 |
| ----------- | ------ | ------------- | --------------------------------------------------------- |
| Logical NOT | !      | !x            | true if x is false, or false if x is true                 |
| Logical AND | &&     | x && y        | true if x and y are both true, false otherwise            |
| Logical OR  | \|\|   | x \|\| y      | true if either (or both) x or y are true, false otherwise |

| Logical NOT (operator `!`) | Result |
| -------------------------- | ------ |
| `!true`                    | false  |
| `!false`                   | true   |

- <span style="color:green">**BEST PRACTICE**</span>: If *logical NOT* is intended to operate on the result of other operators, the other operators and their operands need to be enclosed in parentheses.

### Logical OR (operator ||)

| Left operand | Right operand | Result |
| ------------ | ------------- | ------ |
| false        | false         | false  |
| false        | true          | true   |
| true         | false         | true   |
| true         | true          | true   |

### Logical AND (operator &&)

| Left operand | Right operand | Result |
| ------------ | ------------- | ------ |
| false        | false         | false  |
| false        | true          | false  |
| true         | false         | false  |
| true         | true          | true   |

### Short circuit evaluation

- In order for logical AND to return true, both operands must evaluate to true. If the left operand evaluates to false, logical AND knows it must return false regardless of whether the right operand evaluates to true or false. In this case, the logical AND operator will go ahead and return false immediately without even evaluating the right operand! This is known as short **circuit evaluation**, and it is done primarily for *optimization purposes*.

- <span style="color:red">**WARNING**</span>: Short circuit evaluation may cause *Logical OR* and *Logical AND* to not evaluate the right operand. Avoid using expressions with side effects in conjunction with these operators.

- <span style="color:yellow">**KEY INSIGHT**</span>: The Logical OR and logical AND operators are an exception to the rule that the operands may evaluate in any order, as the standard explicitly states that the left operand must evaluate first.

### Mixing ANDs and ORs

- <span style="color:green">**BEST PRACTICE**</span>: When *mixing logical AND and logical OR* in a single expression, *explicitly parenthesize* each operation to ensure they evaluate how you intend.

### De Morgan’s laws

| x     | y     | !x    | !y    | !(x && y) | !x \|\| !y |
| ----- | ----- | ----- | ----- | --------- | -------- |
| false | false | true  | true  | true      | true     |
| false | true  | true  | false | true      | true     |
| true  | false | false | true  | true      | true     |
| true  | true  | false | false | false     | false    |

| x     | y     | !x    | !y    | !(x \|\| y) | !x && !y |
| ----- | ----- | ----- | ----- | --------- | -------- |
| false | false | true  | true  | true      | true     |
| false | true  | true  | false | false     | false    |
| true  | false | false | true  | false     | false    |
| true  | true  | false | false | false     | false    |

### Where’s the logical exclusive or (XOR) operator?

| Left operand | Right operand | Result |
| ------------ | ------------- | ------ |
| false        | false         | false  |
| false        | true          | true   |
| true         | false         | true   |
| true         | true          | false  |

| Left operand | Right operand | logical XOR | operator != |
| ------------ | ------------- | ----------- | ----------- |
| false        | false         | false       | false       |
| false        | true          | true        | true        |
| true         | false         | true        | true        |
| true         | true          | false       | false       |

### Alternative operator representations

| Operator | Keyword alternate name |
| -------- | ---------------------- |
| &&       | and                    |
| \|\|       | or                     |
| !        | not                    |

## [6.x Chapter 6 summary and quiz](https://www.learncpp.com/cpp-tutorial/chapter-6-summary-and-quiz/)