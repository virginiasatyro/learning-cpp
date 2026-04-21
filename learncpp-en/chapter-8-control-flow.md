# Chapter 8 - Control Flow

## [8.1 Control flow introduction](https://www.learncpp.com/cpp-tutorial/control-flow-introduction/)

- When a program is run, the CPU begins execution at the top of `main()`, executes some number of statements (in sequential order by default), and then the program terminates at the end of `main()`. The specific sequence of statements that the CPU executes is called the program’s **execution path**.
- **control flow statements** / **flow control statements**: allow the programmer to change the normal path of execution through the program.

### Categories of flow control statements

- **Conditional statements**:	Causes a sequence of code to execute only if some condition is met.	`if`, `else`, `switch`;
- **Jumps**: Tells the CPU to start executing the statements at some other location.	`goto`, `break`, `continue`.
- **Function calls**:	Jump to some other location and back.	function `calls`, `return`.
- **Loops**:	Repeatedly execute some sequence of code zero or more times, until some condition is met.	`while`, `do-while`, `for`, `ranged-for`.
- **Halts**: Terminate the program.	`std::exit()`, `std::abort()`.
- **Exceptions**:	A special kind of flow control structure designed for error handling.

## [8.2 If statements and blocks](https://www.learncpp.com/cpp-tutorial/if-statements-and-blocks/)

- A **conditional statement** is a statement that specifies whether some associated statement(s) should be executed or not. 

### Implicit blocks

If the programmer does not declare a **block** in the statement portion of an if statement or else statement, the compiler will implicitly declare one. Thus:

```
if (condition)
    true_statement;
else
    false_statement;
```

```
// COMPILER
if (condition)
{
    true_statement;
}
else
{
    false_statement;
}
```

- <span style="color:green">**BEST PRACTICE**</span>: Consider putting single statements associated with an `if` or `else` in blocks (particularly while you are learning). More experienced C++ developers sometimes disregard this practice in favor of tighter vertical spacing.

## [8.3 Common if statement problems](https://www.learncpp.com/cpp-tutorial/common-if-statement-problems/)

### Nested if-statements and the dangling else problem

```C++
#include <iostream>

int main()
{
    std::cout << "Enter a number: ";
    int x{};
    std::cin >> x;

    if (x >= 0) // outer if-statement
        // it is bad coding style to nest if statements this way
        if (x <= 20) // inner if-statement
            std::cout << x << " is between 0 and 20\n";

    // which if statement does this else belong to?
    else
        std::cout << x << " is negative\n";

    return 0;
}
```

- The above program introduces a source of potential ambiguity called a **dangling else problem**.

### Null statements

A **null statement** is an expression statement that consists of just a semicolon:

```C++
// Null statements do nothing (pass in Python)
if (x > 10)
    ; // this is a null statement
```

- <span style="color:red">**WARNING**</span>: Be careful not to “terminate” your if-statement with a semicolon, otherwise the statement(s) you wanted to execute conditionally will execute unconditionally instead (even if they are inside a block).

- In C++, we can mimic pass by using the preprocessor:

```C++
#define PASS

void foo(int x, int y)
{
    if (x > y)
        PASS;
    else
        PASS;
}

int main()
{
    foo(4, 7);

    return 0;
}
```

## [8.4 Constexpr if statements](https://www.learncpp.com/cpp-tutorial/constexpr-if-statements/)

### Constexpr if statements - C++17

- C++17 introduces the **constexpr if statement**, which requires the conditional to be a constant expression. The conditional of a constexpr-if-statement will be evaluated at compile-time.
- If the `constexpr` conditional evaluates to `true`, the entire if-else will be replaced by the true-statement. If the constexpr conditional evaluates to `false`, the entire if-else will be replaced by the false-statement (if it exists) or nothing (if there is no else).

```C++
#include <iostream>

int main()
{
	constexpr double gravity{ 9.8 };

  // To use a constexpr-if-statement, we add the constexpr keyword after the if:
	if constexpr (gravity == 9.8) // now using constexpr if
		std::cout << "Gravity is normal.\n";
	else
		std::cout << "We are not on Earth.\n";

	return 0;
}
```

Will be compiled to this:

```C++
int main()
{
	constexpr double gravity{ 9.8 };

	std::cout << "Gravity is normal.\n";

	return 0;
}
```

- <span style="color:green">**BEST PRACTICE**</span>: Favor `constexpr` if statements over non-constexpr if statements when the conditional is a constant expression.

## [8.5 Switch statement basics](https://www.learncpp.com/cpp-tutorial/switch-statement-basics/)

```C++
#include <iostream>

void printDigitName(int x)
{
    switch (x)
    {
    case 1:
        std::cout << "One";
        return;
    case 2:
        std::cout << "Two";
        return;
    case 3:
        std::cout << "Three";
        return;
    default:
        std::cout << "Unknown";
        return;
    }
}

int main()
{
    printDigitName(2);
    std::cout << '\n';

    return 0;
}
```

- <span style="color:green">**BEST PRACTICE**</span>: Place the default case last in the switch block.

- <span style="color:green">**BEST PRACTICE**</span>: Each set of statements underneath a label should end in a break-statement or a return-statement. This includes the statements underneath the last label in the switch.

- <span style="color:green">**BEST PRACTICE**</span>: Prefer not to indent labels. This allows them to stand out from the surrounding code without implying that they are defining a nested scope region.

- <span style="color:green">**BEST PRACTICE**</span>: Prefer a switch-statement over if-else statements when testing a single expression (with a non-boolean integral type or an enumerated type) for equality against a small set of values.

## [8.6 Switch fallthrough and scoping](https://www.learncpp.com/cpp-tutorial/switch-fallthrough-and-scoping/)

### Fallthrough

```C++
#include <iostream>

int main()
{
    switch (2)
    {
    case 1: // Does not match
        std::cout << 1 << '\n'; // Skipped
    case 2: // Match!
        std::cout << 2 << '\n'; // Execution begins here
    case 3:
        std::cout << 3 << '\n'; // This is also executed
    case 4:
        std::cout << 4 << '\n'; // This is also executed
    default:
        std::cout << 5 << '\n'; // This is also executed
    }

    return 0;
}
/* 
This program outputs the following:
2
3
4
5
*/
```

- <span style="color:red">**WARNING**</span>: Once the statements underneath a case or default label have started executing, they will overflow (fallthrough) into subsequent cases. break or return statements are typically used to prevent this.

### The `[[fallthrough]]` attribute

Commenting intentional **fallthrough** is a common convention to tell other developers that fallthrough is intended. 

```C++
#include <iostream>

int main()
{
    switch (2)
    {
    case 1:
        std::cout << 1 << '\n';
        break;
    case 2:
        std::cout << 2 << '\n'; // Execution begins here
        [[fallthrough]]; // intentional fallthrough -- note the semicolon to indicate the null statement
    case 3:
        std::cout << 3 << '\n'; // This is also executed
        break;
    }

    return 0;
}
```

- <span style="color:green">**BEST PRACTICE**</span>: Use the `[[fallthrough]]` attribute (along with a null statement) to indicate intentional fallthrough.

### Sequential case labels

```C++
bool isVowel(char c)
{
    switch (c)
    {
    case 'a': // if c is 'a'
    case 'e': // or if c is 'e'
    case 'i': // or if c is 'i'
    case 'o': // or if c is 'o'
    case 'u': // or if c is 'u'
    case 'A': // or if c is 'A'
    case 'E': // or if c is 'E'
    case 'I': // or if c is 'I'
    case 'O': // or if c is 'O'
    case 'U': // or if c is 'U'
        return true;
    default:
        return false;
    }
}
```

### Labels do not define a new scope

```C++
if (x > 10)
  std::cout << x << " is greater than 10\n"; // this line implicitly considered to be inside a block
```

```C++
switch (1)
{
case 1: // does not create an implicit block
    foo(); // this is part of the switch scope, not an implicit block to case 1
    break; // this is part of the switch scope, not an implicit block to case 1
default:
    std::cout << "default case\n";
    break;
}
```

### Variable declaration and initialization inside case statements

```C++
switch (1)
{
    int a; // okay: definition is allowed before the case labels
    int b{ 5 }; // illegal: initialization is not allowed before the case labels

case 1:
    int y; // okay but bad practice: definition is allowed within a case
    y = 4; // okay: assignment is allowed
    break;

case 2:
    int z{ 4 }; // illegal: initialization is not allowed if subsequent cases exist
    y = 5; // okay: y was declared above, so we can use it here too
    break;

case 3:
    break;
}
```

- <span style="color:green">**BEST PRACTICE**</span>: If defining variables used in a case statement, do so in a block inside the case.

```C++
switch (1)
{
case 1:
{ // note addition of explicit block here
    int x{ 4 }; // okay, variables can be initialized inside a block inside a case
    std::cout << x;
    break;
}

default:
    std::cout << "default case\n";
    break;
}
```

## [8.7 Goto statements](https://www.learncpp.com/cpp-tutorial/goto-statements/)

- In C++, unconditional jumps are implemented via a **goto statement**, and the spot to jump to is identified through use of a **statement label**. 

```C++
#include <iostream>
#include <cmath> // for sqrt() function

int main()
{
    double x{};
tryAgain: // this is a statement label
    std::cout << "Enter a non-negative number: ";
    std::cin >> x;

    if (x < 0.0)
        goto tryAgain; // this is the goto statement

    std::cout << "The square root of " << x << " is " << std::sqrt(x) << '\n';
    return 0;
}
/*
Enter a non-negative number: -4
Enter a non-negative number: 4
The square root of 4 is 2
*/
```

### Statement labels have function scope

```C++
#include <iostream>

void printCats(bool skip)
{
    if (skip)
        goto end; // jump forward; statement label 'end' is visible here due to it having function scope

    std::cout << "cats\n";
end:
    ; // statement labels must be associated with a statement
}

int main()
{
    printCats(true);  // jumps over the print statement and doesn't print anything
    printCats(false); // prints "cats"

    return 0;
}
```

### Avoid using goto

- **Spaghetti code** is code that has a path of execution that resembles a bowl of spaghetti (all tangled and twisted), making it extremely difficult to follow the logic of such code.

- <span style="color:green">**BEST PRACTICE**</span>: Avoid goto statements (unless the alternatives are significantly worse for code readability).

## [8.8 Introduction to loops and while statements](https://www.learncpp.com/cpp-tutorial/introduction-to-loops-and-while-statements/)

### While statements

```
while (condition)
    statement;
```

- Note that if the condition *initially evaluates* to `false`, the associated statement will not execute at all.

### Infinite loops

- On the other hand, if the expression always evaluates to true, the while loop will execute forever. This is called an **infinite loop**. 

### Intentional infinite loops

```C++
while (true)
{
  // this loop will execute forever
}
```

- <span style="color:green">**BEST PRACTICE**</span>: Favor `while(true)` for intentional infinite loops.

- <span style="color:red">**WARNING**</span>: Be careful about placing a semicolon after the condition of a while-statement, as it will result in an infinite loop unless the condition some way to evaluate to `false`.

### Integral loop variables should be signed

- A **loop variable** is a variable that is used to control how many times a loop executes. 

- <span style="color:green">**BEST PRACTICE**</span>: Integral loop variables should generally be a signed integral type.

### Doing something every N iterations

- Each time a loop executes, it is called an **iteration**.

### Nested loops

## [8.9 Do while statements](https://www.learncpp.com/cpp-tutorial/do-while-statements/)

### Do while statements

```
do
    statement; // can be a single statement or a compound statement
while (condition);
```

- A **do while statement** is a looping construct that works just like a while loop, except the statement always executes at least once.

```C++
#include <iostream>

int main()
{
    // selection must be declared outside of the do-while-loop, so we can use it later
    int selection {};

    do
    {
        std::cout << "Please make a selection: \n";
        std::cout << "1) Addition\n";
        std::cout << "2) Subtraction\n";
        std::cout << "3) Multiplication\n";
        std::cout << "4) Division\n";
        std::cin >> selection;
    }
    while (selection < 1 || selection > 4);

    // do something with selection here
    // such as a switch statement

    std::cout << "You selected option #" << selection << '\n';

    return 0;
}
```

- <span style="color:green">**BEST PRACTICE**</span>: Favor while loops over do-while when given an equal choice.

## [8.10 For statements](https://www.learncpp.com/cpp-tutorial/for-statements/)

``` 
for (init-statement; condition; end-expression)
   statement;
```

- <span style="color:yellow">**KEY INSIGHT**</span>: The order of execution for the different parts of a for-statement is as follows:
    - Init-statement
    - Condition (if this is false, the loop terminates here).
    - Loop body
    - End-expression (then jumps back to condition)

Note that the end-expression executes after the loop statement, and then the condition is re-evaluated.

```C++
#include <iostream>

int main()
{
    for (int i{ 1 }; i <= 10; ++i)
        std::cout << i << ' ';

    std::cout << '\n';

    return 0;
}
```

- <span style="color:green">**BEST PRACTICE**</span>: Avoid `operator!=` when doing numeric comparisons in the for-loop condition. Prefer `operator<` or `operator<=` where possible.

### Omitted expressions

```C++
#include <iostream>

int main()
{
    int i{ 0 };
    for ( ; i < 10; ) // no init-statement or end-expression
    {
        std::cout << i << ' ';
        ++i;
    }

    std::cout << '\n';

    return 0;
}
```

```C++
// infinite loop
for ( ; ; )
for (;;)
    statement;
```

### For-loops with multiple counters

```C++
#include <iostream>

int main()
{
    for (int x{ 0 }, y{ 9 }; x < 10; ++x, --y)
        std::cout << x << ' ' << y << '\n';

    return 0;
}
```

- <span style="color:green">**BEST PRACTICE**</span>: Defining multiple variables (in the init-statement) and using the comma operator (in the end-expression) is acceptable inside a for-statement.

### Variables used only inside a loop should be defined inside the loop

```C++
#include <iostream>

int main()
{
    int i {}; // i defined outside loop
    for (i = 0; i < 10; ++i) // i assigned value
    {
        std::cout << i << ' ';
    }

    // i can still be accessed here

    std::cout << '\n';

    return 0;
}
```

- <span style="color:green">**BEST PRACTICE**</span>: Variables used only inside a loop should be defined inside the scope of the loop.

### Conclusion

- <span style="color:green">**BEST PRACTICE**</span>: Prefer for-loops over while-loops when there is an obvious loop variable. Prefer while-loops over for-loops when there is no obvious loop variable.

## [8.11 Break and continue](https://www.learncpp.com/cpp-tutorial/break-and-continue/)

### Break

- The **break statement** causes a while loop, do-while loop, for loop, or switch statement to end, with execution continuing with the next statement after the loop or switch being broken out of.

### Breaking a loop

```C++
#include <iostream>

int main()
{
    int sum{ 0 };

    // Allow the user to enter up to 10 numbers
    for (int count{ 0 }; count < 10; ++count)
    {
        std::cout << "Enter a number to add, or 0 to exit: ";
        int num{};
        std::cin >> num;

        // exit loop if user enters 0
        if (num == 0)
            break; // exit the loop now <<<<<------

        // otherwise add number to our sum
        sum += num;
    }

    // execution will continue here after the break
    std::cout << "The sum of all the numbers you entered is: " << sum << '\n';

    return 0;
}
/*
Enter a number to add, or 0 to exit: 5
Enter a number to add, or 0 to exit: 2
Enter a number to add, or 0 to exit: 1
Enter a number to add, or 0 to exit: 0
The sum of all the numbers you entered is: 8
*/
```

### Break vs return

- A `break` statement terminates the switch or loop, and execution continues at the first statement beyond the switch or loop. 
- A `return` statement terminates the entire function that the loop is within, and execution continues at point where the function was called.

### Continue

- The **continue statement** provides a convenient way to end the current iteration of a loop without terminating the entire loop.

```C++
#include <iostream>

int main()
{
    for (int count{ 0 }; count < 10; ++count)
    {
        // if the number is divisible by 4, skip this iteration
        if ((count % 4) == 0)
            continue; // go to next iteration

        // If the number is not divisible by 4, keep going
        std::cout << count << '\n';

        // The continue statement jumps to here
    }

    return 0;
}
/*
1
2
3
5
6
7
9
*/
```

```C++
#include <iostream>

int main()
{
    int count{ 0 };
    while (count < 10)
    {
        if (count == 5)
            continue; // jump to end of loop body

        std::cout << count << '\n';

        ++count; // this statement is never executed after count reaches 5

        // The continue statement jumps to here
    }

    return 0;
}
```

### The debate over use of break and continue

- <span style="color:green">**BEST PRACTICE**</span>: Use break and continue when they simplify your loop logic.

## [8.12 Halts (exiting your program early)](https://www.learncpp.com/cpp-tutorial/halts-exiting-your-program-early/)

- A **halt** is a flow control statement that terminates the program. In C++, halts are implemented as functions (rather than keywords), so our halt statements will be function calls.

### The `std::exit()` function

- `std::exit()` is a function that causes the program to terminate normally. 
- **Normal termination** means the program has exited in an expected way.

### Calling `std::exit()` explicitly

- Although `std::exit()` is called implicitly after function `main()` returns, `std::exit()` can also be called explicitly to halt the program before it would normally terminate.  

- <span style="color:yellow">**KEY INSIGHT**</span>: `std::exit` is called implicitly when `main()` returns.

```C++
#include <cstdlib> // for std::exit()
#include <iostream>

void cleanup()
{
    // code here to do any kind of cleanup required
    std::cout << "cleanup!\n";
}

int main()
{
    std::cout << 1 << '\n';
    cleanup();

    std::exit(0); // terminate and return status code 0 to operating system

    // The following statements never execute
    std::cout << 2 << '\n';

    return 0;
}
```

### `std::exit()` does not clean up local variables

- <span style="color:red">**WARNING**</span>: The `std::exit()` function does not clean up local variables in the current function or up the call stack.

### `std::atexit`

- C++ offers the `std::atexit()` function, which allows you to specify a function that will automatically be called on program termination via `std::exit()`.

```C++
#include <cstdlib> // for std::exit()
#include <iostream>

void cleanup()
{
    // code here to do any kind of cleanup required
    std::cout << "cleanup!\n";
}

int main()
{
    // register cleanup() to be called automatically when std::exit() is called
    std::atexit(cleanup); // note: we use cleanup rather than cleanup() since we're not making a function call to cleanup() right now

    std::cout << 1 << '\n';

    std::exit(0); // terminate and return status code 0 to operating system

    // The following statements never execute
    std::cout << 2 << '\n';

    return 0;
}
```

### `std::abort` and `std::terminate`

- The `std::abort()` function causes your program to terminate abnormally. 
- **Abnormal termination** means the program had some kind of unusual runtime error and the program couldn’t continue to run. 

```C++
#include <cstdlib> // for std::abort()
#include <iostream>

int main()
{
    std::cout << 1 << '\n';
    std::abort(); // std::abort() does not do any cleanup

    // The following statements never execute
    std::cout << 2 << '\n';

    return 0;
}
```

- The `std::terminate()` function is typically used in conjunction with `exceptions`.
- By default, `std::terminate()` calls `std::abort()`. 

### When should you use a halt?

- <span style="color:green">**BEST PRACTICE**</span>: Only use a halt if there is no safe or reasonable way to return normally from the main function. If you haven’t disabled exceptions, prefer using exceptions for handling errors safely.

## [8.13 Introduction to random number generation](https://www.learncpp.com/cpp-tutorial/introduction-to-random-number-generation/)

### Algorithms and state

- An **algorithm** is a finite sequence of instructions that can be followed to solve some problem or produce some useful result.
- An algorithm is considered to be **stateful** if it retains some information across calls. 
- Conversely, a **stateless** algorithm does not store any information (and must be given all the information it needs to work with whenever it is called). 

```C++
#include <iostream>

int plusOne()
{
    static int s_state { 3 }; // only initialized the first time this function is called

    // Generate the next number

    ++s_state;      // first we modify the state
    return s_state; // then we use the new state to generate the next number in the sequence
}

int main()
{
    std::cout << plusOne() << '\n';
    std::cout << plusOne() << '\n';
    std::cout << plusOne() << '\n';

    return 0;
}
/*
4
5
6
*/
```

- Our algorithm is considered **deterministic**, meaning that for a given input, it will always produce the same output sequence.

### Pseudo-random number generators (PRNGs)

- A **pseudo-random number generator (PRNG)** is an algorithm that generates a sequence of numbers whose properties simulate a sequence of random numbers.

### Seeding a PRNG

- When the initial state of a PRNG has been set using a seed, we say it has been **seeded**.

- <span style="color:yellow">**KEY INSIGHT**</span>: Because the initial state of the PRNG is set from the seed value(s), all of the values that a PRNG will produce are deterministically calculated from the seed value(s).

### Seed quality and underseeding

- If a PRNG is not provided with enough bits of quality seed data, we say that it is **underseeded**.
- Atention: seed quality might be important depending on its purpose.

## [8.14 Generating random numbers using Mersenne Twister](https://www.learncpp.com/cpp-tutorial/generating-random-numbers-using-mersenne-twister/)

### Generating random numbers in C++ using Mersenne Twister

```C++
#include <iostream>
#include <random> // for std::mt19937

int main()
{
	std::mt19937 mt{}; // Instantiate a 32-bit Mersenne Twister

	// Print a bunch of random numbers
	for (int count{ 1 }; count <= 40; ++count)
	{
		std::cout << mt() << '\t'; // generate a random number

		// If we've printed 5 numbers, start a new row
		if (count % 5 == 0)
			std::cout << '\n';
	}

	return 0;
}
/* PRNGs can only generate numbers that use the full range.
3499211612      581869302       3890346734      3586334585      545404204
4161255391      3922919429      949333985       2715962298      1323567403
418932835       2350294565      1196140740      809094426       2348838239
*/
```

### Rolling a dice using Mersenne Twister

- A **random number distribution** converts the output of a PRNG into some other *distribution of numbers*.

```C++
#include <iostream>
#include <random> // for std::mt19937 and std::uniform_int_distribution

int main()
{
	std::mt19937 mt{};

	// Create a reusable random number generator that generates uniform numbers between 1 and 6
	std::uniform_int_distribution die6{ 1, 6 }; // for C++14, use std::uniform_int_distribution<> die6{ 1, 6 };

	// Print a bunch of random numbers
	for (int count{ 1 }; count <= 40; ++count)
	{
		std::cout << die6(mt) << '\t'; // generate a roll of the die here

		// If we've printed 10 numbers, start a new row
		if (count % 10 == 0)
			std::cout << '\n';
	}

	return 0;
}
// !!! prints the same numbers every time, not random at all!
```

- IMPORTANT: Each run of our program produces the exact same result. Not random at all!

### Seeding with the system clock

```C++
	// Seed our Mersenne Twister using steady_clock
	std::mt19937 mt{ static_cast<std::mt19937::result_type>(
		std::chrono::steady_clock::now().time_since_epoch().count()
		) };
```

- <span style="color:green">**TIP**</span>: `std::chrono::high_resolution_clock` is a popular choice instead of `std::chrono::steady_clock`. `std::chrono::high_resolution_clock` is the clock that uses the most granular unit of time, but it may use the system clock for the current time, which can be changed or rolled back by users. `std::chrono::steady_clock` may have a less granular tick time, but is the only clock with a guarantee that users cannot adjust it.

### Seeding with the random device

- Typically `std::random_device` will ask the OS for a pseudo-random number (how it does this depends on the OS).

```C++
std::mt19937 mt{ std::random_device{}() };
```

- <span style="color:green">**BEST PRACTICE**</span>: Use `std::random_device` to seed your PRNGs (unless it’s not implemented properly for your target compiler/architecture).

### Only seed a PRNG once

- <span style="color:green">**BEST PRACTICE**</span>: Only seed a given pseudo-random number generator once, and do not reseed it.

### Debugging programs that use random numbers

- Ehen debugging, it’s a useful technique to seed your PRNG with a specific fixed value (e.g. `5`) that causes the erroneous behavior to occur. 

## [8.15 Global random numbers (Random.h)](https://www.learncpp.com/cpp-tutorial/global-random-numbers-random-h/)

Random.h:

```C++
#ifndef RANDOM_MT_H
#define RANDOM_MT_H

#include <chrono>
#include <random>

// This header-only Random namespace implements a self-seeding Mersenne Twister.
// Requires C++17 or newer.
// It can be #included into as many code files as needed (The inline keyword avoids ODR violations)
// Freely redistributable, courtesy of learncpp.com (https://www.learncpp.com/cpp-tutorial/global-random-numbers-random-h/)
namespace Random
{
	// Returns a seeded Mersenne Twister
	// Note: we'd prefer to return a std::seed_seq (to initialize a std::mt19937), but std::seed can't be copied, so it can't be returned by value.
	// Instead, we'll create a std::mt19937, seed it, and then return the std::mt19937 (which can be copied).
	inline std::mt19937 generate()
	{
		std::random_device rd{};

		// Create seed_seq with clock and 7 random numbers from std::random_device
		std::seed_seq ss{
			static_cast<std::seed_seq::result_type>(std::chrono::steady_clock::now().time_since_epoch().count()),
				rd(), rd(), rd(), rd(), rd(), rd(), rd() };

		return std::mt19937{ ss };
	}

	// Here's our global std::mt19937 object.
	// The inline keyword means we only have one global instance for our whole program.
	inline std::mt19937 mt{ generate() }; // generates a seeded std::mt19937 and copies it into our global object

	// Generate a random int between [min, max] (inclusive)
        // * also handles cases where the two arguments have different types but can be converted to int
	inline int get(int min, int max)
	{
		return std::uniform_int_distribution{min, max}(mt);
	}

	// The following function templates can be used to generate random numbers in other cases

	// See https://www.learncpp.com/cpp-tutorial/function-template-instantiation/
	// You can ignore these if you don't understand them

	// Generate a random value between [min, max] (inclusive)
	// * min and max must have the same type
	// * return value has same type as min and max
	// * Supported types:
	// *    short, int, long, long long
	// *    unsigned short, unsigned int, unsigned long, or unsigned long long
	// Sample call: Random::get(1L, 6L);             // returns long
	// Sample call: Random::get(1u, 6u);             // returns unsigned int
	template <typename T>
	T get(T min, T max)
	{
		return std::uniform_int_distribution<T>{min, max}(mt);
	}

	// Generate a random value between [min, max] (inclusive)
	// * min and max can have different types
        // * return type must be explicitly specified as a template argument
	// * min and max will be converted to the return type
	// Sample call: Random::get<std::size_t>(0, 6);  // returns std::size_t
	// Sample call: Random::get<std::size_t>(0, 6u); // returns std::size_t
	// Sample call: Random::get<std::int>(0, 6u);    // returns int
	template <typename R, typename S, typename T>
	R get(S min, T max)
	{
		return get<R>(static_cast<R>(min), static_cast<R>(max));
	}
}

#endif
```

### Using Random.h

```C++
#include "Random.h" // defines Random::mt, Random::get(), and Random::generate()
#include <cstddef> // for std::size_t
#include <iostream>

int main()
{
	// We can call Random::get() to generate random integral values
	// If the two arguments have the same type, the returned value will have that same type.
	std::cout << Random::get(1, 6) << '\n';   // returns int between 1 and 6
	std::cout << Random::get(1u, 6u) << '\n'; // returns unsigned int between 1 and 6

        // In cases where we have two arguments with different types
        // and/or if we want the return type to be different than the argument types
        // We must specify the return type using a template type argument (between the angled brackets)
	// See https://www.learncpp.com/cpp-tutorial/function-template-instantiation/
	std::cout << Random::get<std::size_t>(1, 6u) << '\n'; // returns std::size_t between 1 and 6

	// If we have our own distribution, we can access Random::mt directly

	// Let's create a reusable random number generator that generates uniform numbers between 1 and 6
	std::uniform_int_distribution die6{ 1, 6 }; // for C++14, use std::uniform_int_distribution<> die6{ 1, 6 };
	for (int count{ 1 }; count <= 10; ++count)
	{
		std::cout << die6(Random::mt) << '\t'; // generate a roll of the die here
	}

	std::cout << '\n';

	return 0;
}
``` 

## [8.x Chapter 8 summary and quiz](https://www.learncpp.com/cpp-tutorial/chapter-8-summary-and-quiz/)

### Chapter Review

- The specific sequence of statements that the CPU executes in a program is called the program’s **execution path**. A **straight-line program** takes the same path every time it is run.

- **Control flow statements** (also called **Flow control statements**) allow the programmer to change the normal path of execution. When a control flow statement causes the program to begin executing some non-sequential instruction sequence, this is called a **branch**.

- A **conditional statement** is a statement that specifies whether some associated statement(s) should be executed or not.

- **If statements** allow us to execute an associated statement based on whether some condition is `true`. **Else statements** execute if the associated condition is `false`. You can chain together multiple if and else statements.

- A **dangling else** occurs when it is ambiguous which `if statement` an `else statement` is connected to. `Dangling else` statements are matched up with the last unmatched `if statement` in the same block. Thus, we trivially avoid `dangling else` statements by ensuring the body of an `if statement` is placed in a block.

- A **null statement** is a statement that consists of just a semicolon. It does nothing, and is used when the language requires a statement to exist but the programmer does not need the statement to do anything.

- **Switch statements** provide a cleaner and faster method for selecting between a number of matching items. Switch statements only work with integral types. **Case labels** are used to identify the values for the evaluated condition to match. The statements beneath a **default label** are executed if no matching case label can be found.

- When execution flows from a statement underneath a label into statements underneath a subsequent label, this is called **fallthrough**. A `break statement` (or `return statement`) can be used to prevent fallthrough. The `[[fallthrough]]` attribute can be used to document intentional fallthrough.

- **Goto statements** allow the program to jump to somewhere else in the code, either forward or backwards. These should generally be avoided, as they can create **spaghetti code**, which occurs when a program has a path of execution that resembles a bowl of spaghetti.

- **While loops** allow the program to loop as long as a given condition evaluates to `true`. The condition is evaluated before the loop executes.

- An **infinite loop** is a loop that has a condition that always evaluates to `true`. These loops will loop forever unless another control flow statement is used to stop them.

- A **loop variable** (also called a **counter**) is an integer variable used to count how many times a loop has executed. Each execution of a loop is called an **iteration**.

- **Do while loops** are similar to while loops, but the condition is evaluated after the loop executes instead of before.

- **For loops** are the most used loop, and are ideal when you need to loop a specific number of times. An **off-by-one error** occurs when the loop iterates one too many or one too few times.

- **Break statements** allow us to break out of a switch, while, do while, or for loop (also `range-based for loops`, which we haven’t covered yet). **Continue statements** allow us to move immediately to the next loop iteration.

- **Halts** allow us to terminate our program. **Normal termination** means the program has exited in an expected way (and the `status code` will indicate whether it succeeded or not). **std::exit()** is automatically called at the end of `main`, or it can be called explicitly to terminate the program. It does some cleanup, but does not cleanup any local variables, or unwind the call stack.

- **Abnormal termination** occurs when the program encountered some kind of unexpected error and had to be shut down. **std::abort** can be called for an abnormal termination.

- An **algorithm** is a finite sequence of instructions that can be followed to solve some problem or produce some useful result. An algorithm is considered to be **stateful** if it retains some information across calls. Conversely, a **stateless** algorithm does not store any information (and must be given all the information it needs to work with when it is called). When applied to algorithms, the term **state** refers to the current values held in stateful variables.

- An algorithm is considered **deterministic** if for a given input (the value provided for `start`) it will always produce the same output sequence.

- A **pseudo-random number generator (PRNG)** is an algorithm that generates a sequence of numbers whose properties simulate a sequence of random numbers. When a PRNG is instantiated, an initial value (or set of values) called a **random seed** (or **seed** for short) can be provided to initialize the state of the PRNG. When a PRNG has been initialized with a seed, we say it has been **seeded**. The size of the seed value can be smaller than the size of the state of the PRNG. When this happens, we say the PRNG has been **underseeded**. The length of the sequence before a PRNG begins to repeat itself is known as the **period**.

- A **random number distribution** converts the output of a PRNG into some other distribution of numbers. A **uniform distribution** is a random number distribution that produces outputs between two numbers X and Y (inclusive) with equal probability.