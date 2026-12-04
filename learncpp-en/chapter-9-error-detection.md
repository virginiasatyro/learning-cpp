# Chapter 9 - Error Detection and Handling

## [9.1 Introduction to testing your code](https://www.learncpp.com/cpp-tutorial/introduction-to-testing-your-code/)

- **Software testing** (also called **software validation**) is the process of determining whether or not the software actually works as expected.

### The testing challenge

### Test your programs in small pieces

- Testing a small part of your code in isolation to ensure that “unit” of code is correct is called **unit testing**. Each **unit test** is designed to ensure that a particular behavior of the unit is correct.

- <span style="color:green">**BEST PRACTICE**</span>: Write your program in small, well defined units (functions or classes), compile often, and test your code as you go.

### Informal testing

- One way you can test code is to do informal testing as you write the program. After writing a unit of code (a function, a class, or some other discrete “package” of code), you can write some code to test the unit that was just added, and then erase the test once the test passes:

```C++
// We want to test the following function
// For simplicity, we'll ignore that 'y' is sometimes counted as a vowel
bool isLowerVowel(char c)
{
    switch (c)
    {
    case 'a':
    case 'e':
    case 'i':
    case 'o':
    case 'u':
        return true;
    default:
        return false;
    }
}

int main()
{
    // So here's our temporary tests to validate it works
    std::cout << isLowerVowel('a') << '\n'; // temporary test code, should produce 1
    std::cout << isLowerVowel('q') << '\n'; // temporary test code, should produce 0

    return 0;
}
```

### Preserving your tests

- Although writing temporary tests is a quick and easy way to test some code, it doesn’t account for the fact that at some point, you may want to test that same code again later. For example, instead of erasing your temporary test code, you could move the tests into a testVowel() function:

```C++
bool isLowerVowel(char c)
{
    switch (c)
    {
    case 'a':
    case 'e':
    case 'i':
    case 'o':
    case 'u':
        return true;
    default:
        return false;
    }
}

// Not called from anywhere right now
// But here if you want to retest things later
void testVowel()
{
    std::cout << isLowerVowel('a') << '\n'; // temporary test code, should produce 1
    std::cout << isLowerVowel('q') << '\n'; // temporary test code, should produce 0
}

int main()
{
    return 0;
}
```

### Automating your test functions

- One problem with the above test function is that it relies on you to manually verify the results when you run it. This requires you to remember what the expected answer was at worst (assuming you didn’t document it), and manually compare the actual results to the expected results.
- We can do better by writing a test function that contains both the tests AND the expected answers and compares them so we don’t have to:

```C++
bool isLowerVowel(char c)
{
    switch (c)
    {
    case 'a':
    case 'e':
    case 'i':
    case 'o':
    case 'u':
        return true;
    default:
        return false;
    }
}

// returns the number of the test that failed, or 0 if all tests passed
int testVowel()
{
    if (!isLowerVowel('a')) return 1;
    if (isLowerVowel('q')) return 2;

    return 0;
}

int main()
{
    int result { testVowel() };
    if (result != 0)
        std::cout << "testVowel() test " << result << " failed.\n";
    else
        std::cout << "testVowel() tests passed.\n";

    return 0;
}
```

- A better method is to use `assert`, which will cause the program to abort with an error message if any test fails:

```C++
// Program will halt on any failed test case
int testVowel()
{
#ifdef NDEBUG
    // If NDEBUG is defined, asserts are compiled out.
    // Since this function requires asserts to not be compiled out, we'll terminate the program if this function is called when NDEBUG is defined.
    std::cerr << "Tests run with NDEBUG defined (asserts compiled out)";
    std::abort();
#endif

    assert(isLowerVowel('a'));
    assert(isLowerVowel('e'));
    assert(isLowerVowel('i'));
    assert(isLowerVowel('o'));
    assert(isLowerVowel('u'));
    assert(!isLowerVowel('b'));
    assert(!isLowerVowel('q'));
    assert(!isLowerVowel('y'));
    assert(!isLowerVowel('z'));

    return 0;
}
```

### Unit testing frameworks

- Because writing functions to exercise other functions is so common and useful, there are entire frameworks (called **unit testing frameworks**) that are designed to help simplify the process of writing, maintaining, and executing unit tests. 

### Integration testing

- Once each of your units has been tested in isolation, they can be integrated into your program and retested to make sure they were integrated properly. This is called an **integration test**.

## [9.2 Code coverage](https://www.learncpp.com/cpp-tutorial/code-coverage/)

### Code coverage

- The term **code coverage** is used to describe how much of the source code of a program is executed while testing. 
- There are many different metrics used for code coverage. We’ll cover a few of the more useful and popular ones in the following sections.

### Statement coverage

- The term **statement coverage** refers to the percentage of statements in your code that have been exercised by your testing routines. Consider the following function:

```C++
// Calling this function as foo(1, 0) will give you complete statement coverage for this function, 
// as every statement in the function will execute.
int foo(int x, int y)
{
    int z{ y };
    if (x > y)
    {
        z = x;
    }
    return z;
}
```

```C++
// This function will require two calls to test all of the statements, 
// as there is no way to reach statement 2 and 3 in the same function call.
bool isLowerVowel(char c)
{
    switch (c) // statement 1
    {
    case 'a':
    case 'e':
    case 'i':
    case 'o':
    case 'u':
        return true; // statement 2
    default:
        return false; // statement 3
    }
}
```

- While aiming for 100% statement coverage is good, it’s often not enough to ensure correctness.

### Branch coverage

- **Branch coverage** refers to the percentage of branches that have been executed, each possible branch counted separately. 
- An `if` statement has two branches -- a branch that executes when the condition is `true`, and a branch that executes when the condition is `false` (even if there is no corresponding `else` statement to execute). 
- A switch statement can have many branches.

```C++
// 3 calls are needed to get 100% branch coverage here.
void compare(int x, int y)
{
	if (x > y)
		std::cout << x << " is greater than " << y << '\n'; // case 1
	else if (x < y)
		std::cout << x << " is less than " << y << '\n'; // case 2
	else
		std::cout << x << " is equal to " << y << '\n'; // case 3
}
```

- <span style="color:green">**BEST PRACTICE**</span>: Aim for 100% branch coverage of your code. 

### Loop coverage

- **Loop coverage** (informally called **the 0, 1, 2 test**) says that if you have a loop in your code, you should ensure it works properly when it iterates 0 times, 1 time, and 2 times. If it works correctly for the 2-iteration case, it should work correctly for all iterations greater than 2. 

```C++
#include <iostream>

void spam(int timesToPrint)
{
    for (int count{ 0 }; count < timesToPrint; ++count)
         std::cout << "Spam! ";
}

// test
// spam(0)
// spam(1)
// spam(2)
```

- <span style="color:green">**BEST PRACTICE**</span>: Use the `0, 1, 2 test` to ensure your loops work correctly with different number of iterations.

### Testing different categories of input

- <span style="color:green">**BEST PRACTICE**</span>: Test different categories of input values to make sure your unit handles them properly.


## [9.3 Common semantic errors in C++](https://www.learncpp.com/cpp-tutorial/common-semantic-errors-in-c/)

- **syntax errors** - occur when you write code that is not valid according to the grammar of the C++ language. The compiler will notify you of such errors.
- **semantic errors** - occur when you write code that does not do what you intended. The compiler generally will not catch semantic errors (though in some cases, smart compilers may be able to generate a warning).

### Conditional logic errors

- A **conditional logic** error occurs when the programmer incorrectly codes the logic of a conditional statement or loop condition.

```C++
int main()
{
    std::cout << "Enter an integer: ";
    int x{};
    std::cin >> x;

    if (x >= 5) // oops, we used operator>= instead of operator>
        std::cout << x << " is greater than 5\n";

    return 0;
}
```

```C++
int main()
{
    std::cout << "Enter an integer: ";
    int x{};
    std::cin >> x;

    // oops, we used operator> instead of operator<
    for (int count{ 1 }; count > x; ++count)
    {
        std::cout << count << ' ';
    }

    std::cout << '\n';

    return 0;
}
```

### Infinite loops

```C++
int main()
{
    int count{ 1 };
    while (count <= 10) // this condition will never be false
    {
        std::cout << count << ' '; // so this line will repeatedly execute
    }

    std::cout << '\n'; // this line will never execute

    return 0; // this line will never execute
}
```

### Off-by-one errors

- An **off-by-one error** is an error that occurs when a loop executes one too many or one too few times. 

### Incorrect operator precedence

```C++
int main()
{
    int x{ 5 };
    int y{ 7 };

    // Because logical NOT has higher precedence than operator>, 
    // the conditional evaluates as if it was written (!x) > y, 
    // which isn’t what the programmer intended.
    if (!x > y) // oops: operator precedence issue
        std::cout << x << " is not greater than " << y << '\n';
    else
        std::cout << x << " is greater than " << y << '\n';

    return 0;
}
```

### Precision issues with floating point types

```C++
// The following floating point variable doesn’t have enough precision to store the entire number:
int main()
{
    float f{ 0.123456789f };
    std::cout << f << '\n';

    return 0;
}
// Because of this lack of precision, the number is rounded slightly:
// 0.123457
```

### Integer division

```C++
int main()
{
    int x{ 5 };
    int y{ 3 };

    // we mean to do a floating point division, but because both operands are integers, we end up doing an integer division instead:
    std::cout << x << " divided by " << y << " is: " << x / y << '\n'; // integer division
    // 5 divided by 3 is: 1

    return 0;
}
```

### Accidental null statements

```C++
void blowUpWorld()
{
    std::cout << "Kaboom!\n";
}

int main()
{
    std::cout << "Should we blow up the world again? (y/n): ";
    char c{};
    std::cin >> c;

    if (c == 'y');     // accidental null statement here
        blowUpWorld(); // so this will always execute since it's not part of the if-statement

    return 0;
}
```

### Not using a compound statement when one is required

```C++
void blowUpWorld()
{
    std::cout << "Kaboom!\n";
}

int main()
{
    std::cout << "Should we blow up the world again? (y/n): ";
    char c{};
    std::cin >> c;

    if (c == 'y')
        std::cout << "Okay, here we go...\n";
        blowUpWorld(); // Will always execute.  Should be inside compound statement.

    return 0;
}
```

### Using assignment instead of equality inside a conditional

```C++
void blowUpWorld()
{
    std::cout << "Kaboom!\n";
}

int main()
{
    std::cout << "Should we blow up the world again? (y/n): ";
    char c{};
    std::cin >> c;

    if (c = 'y') // uses assignment operator instead of equality operator
        blowUpWorld();

    return 0;
}
```

### Forgetting to use the function call operator when calling a function

```C++
int getValue()
{
    return 5;
}

int main()
{
    std::cout << getValue << '\n'; // should be getValue()

    return 0;
}
```

- Using a function’s name without calling it generally yields a function pointer holding the address of the function. Such a function pointer will implicitly convert to a `bool` value. And since this pointer should never have address `0`, that `bool` value will always be `true`.

## [9.4 Detecting and handling errors](https://www.learncpp.com/cpp-tutorial/detecting-and-handling-errors/)

- Many new programmers write code and then only test the **happy path**: only the cases where there are no errors. But you should also be planning for and testing your **sad paths**, where things can and will go wrong.
- Finding issues before they become problems, we defined **defensive programming** as the practice of trying to anticipate all of the ways software can be misused, either by end-users, or by developers (either the programmer themselves, or others). 

### Handling errors in functions

- There is no best way to handle an error -- it really depends on the nature of the problem and whether the problem can be fixed or not. But are 4 general strategies that can be used:

  - Handle the error within the function
  - Pass the error back to the caller to deal with
  - Halt the program
  - Throw an exception

### Handling the error within the function

```C++
void printIntDivision(int x, int y)
{
    if (y != 0) // check for invalid value
        std::cout << x / y;
    else
        std::cout << "Error: Could not divide by zero\n";
}
```

### Passing errors back to the caller

```C++
bool printIntDivision(int x, int y)
{
    if (y == 0)
    {
        std::cout << "Error: could not divide by zero\n";
        // That way, the caller can check the return value to see if the function failed for some reason.
        return false;
    }

    std::cout << x / y;

    return true;
}
```

```C++
// The reciprocal of x is 1/x, returns 0.0 if x=0
constexpr double error_no_reciprocal { 0.0 }; // could also be placed in namespace

double reciprocal(double x)
{
    if (x == 0.0)
       return error_no_reciprocal;

    return 1.0 / x;
}
```

- A **sentinel value** is a value that has some special meaning in the context of a function or algorithm. In our `reciprocal()` function above, `0.0` is a sentinel value indicating that the function failed.

### Fatal errors

- If the error is so bad that the program can not continue to operate properly, this is called a **non-recoverable error** (also called a **fatal error**). In such cases, the best thing to do is terminate the program.

```C++
double doIntDivision(int x, int y)
{
    if (y == 0)
    {
        std::cout << "Error: Could not divide by zero\n";
        // halt statement - terminate program
        std::exit(1);
    }
    return x / y;
}
```

### Exceptions

- Because returning an error from a function back to the caller is complicated (and the many different ways to do so leads to inconsistency, and inconsistency leads to mistakes), C++ offers an entirely separate way to pass errors back to the caller: **exceptions**.
- The basic idea is that when an error occurs, an exception is “thrown”. 

### When to use `std::cout` vs `std::cerr` vs logging

- By default, both `std::cout` and `std::cerr` print text to the console. However, modern OSes provide a way to redirect output streams to files, so that the output can be captured for review or automated processing later.
- For this discussion, it is useful to differentiate two types of applications:
  - **Interactive applications** are those that the user will interact with after running. Most standalone applications, like games and music apps, fall into this category.
  - **Non-interactive applications** are applications that do not require user interaction to operate. The output of these programs may be used as input for another application

- Within non-interactive applications, there are two types:
  - **Tools** are non-interactive applications that are typically launched in order to produce some immediate result, and then terminate after producing such a result. An example of this is Unix’s grep command, which is a utility that searches text for lines that match some pattern.
  - **Services** are non-interactive applications that typically run silently in the background to perform some ongoing function. An example of this would be a virus scanner.

- Here’s some rules of thumb:

  - Use `std::cout` for all conventional, user-facing text.
  - For an interactive program, use `std::cout` for normal user-facing error messages (e.g. “Your input was invalid”). Use `std::cerr` or a logfile for status and diagnostic information that may be helpful for diagnosing issues but probably isn’t interesting for normal users. This can include technical warnings and errors (e.g. bad input to function x), status updates (e.g. successfully opened file x, failed to connect to internet service x), percentage completion of long tasks (e.g. encoding 50% complete), etc…
  - For a non-interactive program (tool or service), use `std::cerr` for error output only (e.g. could not open file x). This allows errors to be displayed or parsed separately from normal output.
  - For any application type that is transactional in nature (e.g. one that processes specific events, such as an interactive web browser or non-interactive web server), use a logfile to produce a transactional log of events that can be reviewed later. This can include outputting to the logfile which file is being processed, updates on the percentage complete, timestamps of when it started certain stages of computing, warning and error messages, etc…

## [9.5 `std::cin` and handling invalid input](https://www.learncpp.com/cpp-tutorial/stdcin-and-handling-invalid-input/)

- As you write programs, you should always consider how users will (unintentionally or otherwise) misuse your programs. A well-written program will anticipate how users will misuse it, and either handle those cases gracefully or prevent them from happening in the first place (if possible). A program that handles error cases well is said to be **robust**.

### Validating input

- The process of checking whether user input conforms to what the program is expecting is called **input validation**.
- There are three basic ways to do input validation:
    - Inline (as the user types):
        1. Prevent the user from typing invalid input in the first place.
    - Post-entry (after the user types):
        2. Let the user enter whatever they want into a string, then validate whether the string is correct, and if so, convert the string to the final variable format.
        3. Let the user enter whatever they want, let `std::cin` and `operator>>` try to extract it, and handle the error cases.

- Most often, we let `std::cin` and the extraction operator do the hard work. Under this method, we let the user enter whatever they want, have `std::cin` and `operator>>` try to extract it, and deal with the fallout if it fails. 

### A sample program

### Types of invalid text input

- Input extraction succeeds but the input is meaningless to the program (e.g. entering ‘k’ as your mathematical operator).
- Input extraction succeeds but the user enters additional input (e.g. entering ‘*q hello’ as your mathematical operator).
- Input extraction fails (e.g. trying to enter ‘q’ into a numeric input).
- Input extraction succeeds but the user overflows a numeric value.

### Error case 1: Extraction succeeds but input is meaningless

- The solution here is simple: do input validation. This usually consists of 3 steps:
    1. Check whether the user’s input was what you were expecting.
    2. If so, return the value to the caller.
    3. If not, tell the user something went wrong and have them try again.

```C++
char getOperator()
{
    while (true) // Loop until user enters a valid input
    {
        std::cout << "Enter one of the following: +, -, *, or /: ";
        char operation{};
        std::cin >> operation;

        // Check whether the user entered meaningful input
        switch (operation)
        {
        case '+':
        case '-':
        case '*':
        case '/':
            return operation; // return it to the caller
        default: // otherwise tell the user what went wrong
            std::cout << "Oops, that input is invalid.  Please try again.\n";
        }
    } // and try again
}
```

### Error case 2: Extraction succeeds but with extraneous input

Consider the following execution of the above program:
```
Enter a decimal number: 5*7
```

What do you think happens next?
```
Enter a decimal number: 5*7
Enter one of the following: +, -, *, or /: Enter a decimal number: 5 * 7 is 35
```

The program prints the right answer, but the formatting is all messed up.

When the user enters `5*7` as input, that input goes into the buffer. Then `operator>>` extracts the 5 to variable x, leaving `*7\n` in the buffer. Next, the program prints “Enter one of the following: +, -, *, or /:”. However, when the extraction operator was called, it sees `*7\n` waiting in the buffer to be extracted, so it uses that instead of asking the user for more input. Consequently, it extracts the ‘*’ character, leaving `7\n` in the buffer.

Although the above program works, the execution is messy. It would be better if any extraneous characters entered were simply ignored. Fortunately, it’s easy to ignore characters:

```C++
std::cin.ignore(100, '\n');  // clear up to 100 characters out of the buffer, or until a '\n' character is removed
// This call would remove up to 100 characters, but if the user entered more than 100 characters we’ll get messy output again.
```

- To ignore all characters up to the next ‘\n’, we can pass `std::numeric_limits<std::streamsize>::max()` to `>std::cin.ignore()`. `std::numeric_limits<std::streamsize>::max()` returns the largest value that can be stored in a variable of type `std::streamsize`. Passing this value to `std::cin.ignore()` causes it to disable the count check.

```C++
std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
```

```C++
// returns true if std::cin has unextracted input on the current line, false otherwise
bool hasUnextractedInput()
{
    // The std::cin.eof() function returns true if the last input operation (in this case the extraction to x) reached the end of the input stream.
    // The std::cin.peek() function allows us to peek at the next character in the input stream without extracting it.
    return !std::cin.eof() && std::cin.peek() != '\n';
}

double getDouble()
{
    while (true) // Loop until user enters a valid input
    {
        std::cout << "Enter a decimal number: ";
        double x{};
        std::cin >> x;

        // NOTE: YOU SHOULD CHECK FOR A FAILED EXTRACTION HERE (see section below)

        // If there is extraneous input, treat as failure case
        if (hasUnextractedInput())
        {
            ignoreLine(); // remove extraneous input
            continue;
        }

        return x;
    }
}
```

### Error case 3: Extraction fails

```C++
if (!std::cin) // If the previous extraction failed
{
    // Let's handle the failure
    std::cin.clear(); // Put us back in 'normal' operation mode
    ignoreLine();     // And remove the bad input
}
```

- <span style="color:yellow">**KEY INSIGHT**</span>: Once an extraction has failed, future requests for input extraction (including calls to `ignore()`) will silently fail until the `clear()` function is called. Thus, after detecting a failed extraction, calling `clear()` is usually the first thing you should do.

```C++
double getDouble()
{
    while (true) // Loop until user enters a valid input
    {
        std::cout << "Enter a decimal number: ";
        double x{};
        std::cin >> x;

        bool success { std::cin }; // Remember whether we had a successful extraction
        std::cin.clear();          // Put us back in 'normal' operation mode (in case we failed)
        ignoreLine();              // Ignore any additional input on this line (regardless)

        if (success)               // If we actually extracted a value
            return x;              // Return it (otherwise, we go back to top of loop)
    }
}
```

#### Checking for EOF

- An end-of-file (EOF) is a special error state that means “No more data available”. This is normally generated **after** an input operation fails due to no data being available. 

- <span style="color:yellow">**KEY INSIGHT**</span>: In C++, EOF is an error state, not a character. Different OSes have special character combinations that are treated as a “user-entered EOF request”. These are sometimes called “EOF characters”.

```C++
#include <limits> // for std::numeric_limits

void ignoreLine()
{
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}

// returns true if extraction failed, false otherwise
bool clearFailedExtraction()
{
    // Check for failed extraction
    if (!std::cin) // If the previous extraction failed
    {
        if (std::cin.eof()) // If the user entered an EOF
        {
            std::exit(0); // Shut down the program now
        }

        // Let's handle the failure
        std::cin.clear(); // Put us back in 'normal' operation mode
        ignoreLine();     // And remove the bad input

        return true;
    }

    return false;
}
```

### Error case 4: Extraction succeeds but the user overflows a numeric value

#### Putting it all together

```C++
#include <cstdlib> // for std::exit
#include <iostream>
#include <limits> // for std::numeric_limits

void ignoreLine()
{
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}

// returns true if extraction failed, false otherwise
bool clearFailedExtraction()
{
    // Check for failed extraction
    if (!std::cin) // If the previous extraction failed
    {
        if (std::cin.eof()) // If the stream was closed
        {
            std::exit(0); // Shut down the program now
        }

        // Let's handle the failure
        std::cin.clear(); // Put us back in 'normal' operation mode
        ignoreLine();     // And remove the bad input

        return true;
    }

    return false;
}

double getDouble()
{
    while (true) // Loop until user enters a valid input
    {
        std::cout << "Enter a decimal number: ";
        double x{};
        std::cin >> x;

        if (clearFailedExtraction())
        {
            std::cout << "Oops, that input is invalid.  Please try again.\n";
            continue;
        }

        ignoreLine(); // Remove any extraneous input
        return x;     // Return the value we extracted
    }
}

char getOperator()
{
    while (true) // Loop until user enters a valid input
    {
        std::cout << "Enter one of the following: +, -, *, or /: ";
        char operation{};
        std::cin >> operation;

        if (!clearFailedExtraction()) // we'll handle error messaging if extraction failed below
             ignoreLine(); // remove any extraneous input (only if extraction succeded)

        // Check whether the user entered meaningful input
        switch (operation)
        {
        case '+':
        case '-':
        case '*':
        case '/':
            return operation; // Return the entered char to the caller
        default: // Otherwise tell the user what went wrong
            std::cout << "Oops, that input is invalid.  Please try again.\n";
        }
    }
}

void printResult(double x, char operation, double y)
{
    std::cout << x << ' ' << operation << ' ' << y << " is ";

    switch (operation)
    {
    case '+':
        std::cout << x + y << '\n';
        return;
    case '-':
        std::cout << x - y << '\n';
        return;
    case '*':
        std::cout << x * y << '\n';
        return;
    case '/':
        if (y == 0.0)
            break;

        std::cout << x / y << '\n';
        return;
    }

    std::cout << "???";  // Being robust means handling unexpected parameters as well, even though getOperator() guarantees operation is valid in this particular program
}

int main()
{
    double x{ getDouble() };
    char operation{ getOperator() };
    double y{ getDouble() };

    // Handle division by 0
    while (operation == '/' && y == 0.0)
    {
        std::cout << "The denominator cannot be zero.  Try again.\n";
        y = getDouble();
    }

    printResult(x, operation, y);

    return 0;
}
```

### Conclusion

As you write your programs, consider how users will misuse your program, especially around text input. For each point of text input, consider:

    - Could extraction fail?
    - Could the user enter more input than expected?
    - Could the user enter meaningless input?
    - Could the user overflow an input?

```C++
// The following code will clear any extraneous input:

#include <limits> // for std::numeric_limits

void ignoreLine()
{
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}
```

```C++
// The following code will test for and fix failed extractions or overflow (and remove extraneous input):

// returns true if extraction failed, false otherwise
bool clearFailedExtraction()
{
    // Check for failed extraction
    if (!std::cin) // If the previous extraction failed
    {
        if (std::cin.eof()) // If the stream was closed
        {
            std::exit(0); // Shut down the program now
        }

        // Let's handle the failure
        std::cin.clear(); // Put us back in 'normal' operation mode
        ignoreLine();     // And remove the bad input

        return true;
    }

    return false;
}
```

```C++
// We can test to see if there is an unextracted input (other than a newline) as follows:

// returns true if std::cin has unextracted input on the current line, false otherwise
bool hasUnextractedInput()
{
    return !std::cin.eof() && std::cin.peek() != '\n';
}
```

## [9.6 Assert and static_assert](https://www.learncpp.com/cpp-tutorial/assert-and-static_assert/)

### Preconditions, invariants, and postconditions

- In programming, a **precondition** is any condition that must be true prior to the execution of some section of code (typically the body of a function). 

```C++
// Preconditions for a function are best placed at the top of a function, 
// using an early return to return back to the caller if the precondition isn’t met. For example:
void printDivision(int x, int y)
{
    if (y == 0) // handle
    {
        std::cerr << "Error: Could not divide by zero\n";
        return; // bounce the user back to the caller
    }

    // We now know that y != 0
    std::cout << static_cast<double>(x) / y;
}
```

- An **invariant** is a condition that must be true while some section of code is executing. This is often used with loops, where the loop body will only execute so long as the invariant is true.
- Similarly, a **postcondition** is something that must be true after the execution of some section of code.

### Assertions

- Using a conditional statement to detect an invalid parameter (or to validate some other kind of assumption), along with printing an error message and terminating the program, is such a common method of detecting problems that C++ provides a *shortcut method* for doing this.
- An **assertion** is an expression that will be true unless there is a bug in the program. If the expression evaluates to `true`, the assertion statement does nothing. If the conditional expression evaluates to `false`, an error message is displayed and the program is terminated (via `std::abort`).
- In C++, runtime assertions are implemented via the `assert` preprocessor macro, which lives in the `<cassert>` header.

```C++
#include <cassert> // for assert()
#include <cmath> // for std::sqrt
#include <iostream>

double calculateTimeUntilObjectHitsGround(double initialHeight, double gravity)
{
  assert(gravity > 0.0); // The object won't reach the ground unless there is positive gravity.

  if (initialHeight <= 0.0)
  {
    // The object is already on the ground. Or buried.
    return 0.0;
  }

  return std::sqrt((2.0 * initialHeight) / gravity);
}

int main()
{
  std::cout << "Took " << calculateTimeUntilObjectHitsGround(100.0, -9.8) << " second(s)\n";

  return 0;
}
```

- Although we told you previously to avoid **preprocessor macros**, asserts are one of the few preprocessor macros that are considered acceptable to use. We encourage you to use assert statements liberally throughout your code.

- <span style="color:yellow">**KEY INSIGHT**</span>: Asserts are better than comments because they have both document and enforce a condition. Comments can become stale when the code changes and the comment isn’t updated. An assert that has become out of date is a code correctness issue, so developers are less likely to let them languish.

### Making your assert statements more descriptive

```C++
// little trick you can use to make your assert statements more descriptive:
assert(found && "Car could not be found in database");

// Assertion failed: found && "Car could not be found in database", file C:\\VCProjects\\Test.cpp, line 34
```

### Using assertions for unimplemented features

Assertions are also sometimes used to document cases that were not implemented because they were not needed at the time the programmer wrote the code:

```C++
assert(moved && "Need to handle case where student was just moved to another classroom");
```

### NDEBUG

- The `assert` macro comes with a small performance cost that is incurred each time the assert condition is checked. Furthermore, asserts should (ideally) never be encountered in production code (because your code should already be thoroughly tested). Consequently, most developers prefer that asserts are only active in *debug builds*. C++ comes with a built-in way to **turn off asserts** in production code: if the preprocessor macro `NDEBUG` is defined, the assert macro gets disabled.

```C++
#define NDEBUG // disable asserts (must be placed before any #includes)
#include <cassert>
#include <iostream>

int main()
{
    assert(false); // won't trigger since asserts have been disabled in this translation unit
    std::cout << "Hello, world!\n";

    return 0;
}
```

### `static_assert`

- A `static_assert` is an assertion that is checked at compile-time rather than at runtime, with a failing static_assert causing a compile error. 
- Unlike assert, which is declared in the `<cassert>` header, `static_assert` is a keyword, so no header needs to be included to use it.

```C++
static_assert(sizeof(long) == 8, "long must be 8 bytes");
static_assert(sizeof(int) >= 4, "int must be at least 4 bytes");

int main()
{
	return 0;
}

// 1>c:\consoleapplication1\main.cpp(19): error C2338: long must be 8 bytes
```

- A few useful notes about `static_assert`:
    - Because `static_assert` is evaluated by the compiler, the condition must be a constant expression.
    - `static_assert` can be placed anywhere in the code file (even in the global namespace).
    - `static_assert` is not deactivated in release builds (like normal `assert` is).
    - Because the compiler does the evaluation, there is no runtime cost to a `static_assert`.

- <span style="color:green">**BEST PRACTICE**</span>: Favor `static_assert` over `assert()` whenever possible.

### Asserts vs error handling

- **Assertions** are used to detect programming errors during development by *documenting assumptions* about things that *should never happen*. And if they do happen, it’s the *fault of the programmer*. Assertions do not allow recovery from errors (after all, if something should never happen, there’s no need to recover from it). Because asserts are typically compiled-out in release builds, you can put a lot of them in without worrying about performance, so there’s little reason not to use them liberally.
- **Error handling** is used when we need to *gracefully* handle cases that could happen (however rarely) in a *release build*. These may either be recoverable issues (where the program can keep running), or unrecoverable issues (where the program has to shut down, but we can at least show a nice error message and ensure everything is cleaned up properly). Error detection and handling has both a runtime performance cost and a development time cost.

```C++
double getInverse(double x)
{
    assert(x != 0.0);
    if (x == 0.0)
       // handle error somehow (e.g. throw an exception)

    return 1.0 / x;
}
```

Tip: Given this, we suggest the following:

- Use assertions to detect programming errors, incorrect assumptions, or conditions that should never occur in correct code. It is the programmer’s responsibility to fix these, so we want to catch them early.
- Use error handling for issues that we expect will occur during the normal operation of your program.
- Use both in cases where something isn’t supposed to occur, but we want to fail gracefully if it does.

### Some assert limitations and warnings

## [9.x Chapter 9 summary and quiz](https://www.learncpp.com/cpp-tutorial/chapter-9-summary-and-quiz/)

### Chapter Review

- **Scope creep** occurs when a project’s capabilities grow beyond what was originally intended at the start of the project or project phase.

- **Software verification** is the process of testing whether or not the software works as expected in all cases. A **unit test** is a test designed to test a small portion of the code (typically a function or call) in isolation to ensure a particular behavior occurs as expected. **Unit test frameworks** can help you organize your unit tests. **Integration testing** tests the integration of a bunch of units together to ensure they work properly.

- **Code coverage** refers to how much of the source code is executed while testing. **Statement coverage** refers to the percentage of statements in a program that have been exercised by testing routines. **Branch coverage** refers to the percentage of branches that have been executed by testing routines. **Loop coverage** (also called the **0, 1, 2 test**) means that if you have a loop, you should ensure it works properly when it iterates 0 times, 1 time, and 2 times.

- The **happy path** is the path of execution that occurs when there are no errors encountered. A **sad path** is one where an error or failure state occurs. A **non-recoverable error** (also called a **fatal error**) is an error that is severe enough that the program can’t continue running. A program that handles error cases well is **robust**.

- A **buffer** is a piece of memory set aside for storing data temporarily while it is moved from one place to another.

- The process of checking whether user input conforms to what the program is expecting is called **input validation**.

- **std::cerr** is an output stream (like `std::cout`) designed to be used for error messages.

- A **precondition** is any condition that must always be true prior to the execution of some segment of code. An **invariant** is a condition that must be true while some component is executing. A **postcondition** is any condition that must always be true after the execution of some code.

- An **assertion** is an expression that will be true unless there is a bug in the program. In C++, runtime assertions are typically implemented using the **assert** preprocessor macro. Assertions are usually turned off in non-debug code. A **static_assert** is an assertion that is evaluated at compile-time.

Assertions should be used to document cases that should be logically impossible. Error handling should be used to handle cases that are possible.