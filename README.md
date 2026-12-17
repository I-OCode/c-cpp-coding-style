# I/O Code's C/C++ Coding Style

(c) 2026 I/O Code. This document is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The changelog adheres to
[Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).

Version of this coding style: `1.1.0`.

## 1. Rationale behind this entire coding style

One of the main forces that determined the style of this coding style was
`consistency`. This is the force that drove me to use `snake_case` for all
identifiers (except macros), keep the opening brace on the same line, etc.

The rest of the time I just did what felt right to me (after much internal
conflict and careful evaluation and yet further re-evaluation). Anyways, here
goes:

## 2. What about C?

For C code, the rules are slightly different. The main differences are in the
naming:

- All public identifiers should be prefixed appropriately, such as
  `myproject_foo`, since C has no namespaces.
- `struct` and `enum` tags should be used as-is instead of `typedef`ing them:

  ```c
  // Right:
  struct point {
          int x;
          int y;
  };

  // Wrong:
  typedef struct {
          int x;
          int y;
  } Point;

  // Right:
  struct point point;
  // Wrong:
  Point point;
  ```

## 2.1. Rationale for avoiding `typedef struct`

The rationale is that you better do it or else Linus will come after you.

## 3. Naming

- For types (including `class`es, `struct`s, `enum`s, `union`s, etc.),
  functions, variables, enumerators, and `namespace`s, `snake_case` should be
  used.
- For macros (including macro functions and macro parameters),
  `SCREAMING_SNAKE_CASE` should be used, with an appropriate prefix to
  disambiguate it (such as `MYPROJECT_MACRO`), since there are no macro
  namespaces. However, this prefix is optional for source files because their
  contents are private, not public like headers.

For short names, some `flatcase` is reasonable, even for public identifiers
(especially namespaces). For example, naming a namespace `myproject` or `myproj`
is perfectly reasonable, if it's not too long.

Also, it's okay to (partially) ignore the naming rules if you're working with
another API. For example:

```cpp
// This is OK:
VKAPI_ATTR PFN_vkVoidFunction VKAPI_CALL my_vkGetInstanceProcAddr(
        VkInstance instance, char const* pName
);
```

It's okay to cut corners and make things short when naming variables, although
less so for type names. Never upset Linus by writing things like
`int loop_counter;` instead of just `int i;`. You need to be a real programmer.

Use `_` as the name of implementation detail namespaces.

### 3.1. Rationale for `snake_case` types, functions, variables, et cetera

This is one of the questions that I used to struggle most with, but for now, I'm
a `snake_case`-er. I decided that for `consistency`, types should be
`snake_case`, just like variables. Now, this has the issue of causing conflicts
with variable names since they have the same naming style:

```cpp
class server {
        // ...
};

// Technically valid but questionable; breaks when you try to make another
// `server` object.
server server;

// Compile error because the variable `server` trumps (shadows) the type name
// `server`.
server foobarbazqux;
```

The solution to this is to simply have more elaborated names:

```cpp
// Better:
class web_server {
        // ...
};

web_server server;
```

If you're writing a library, there's no need to worry about conflicts with your
library users' variables because they'd be accessing your library through a
namespace anyway:

```cpp
// Library code:
namespace mylib {
        class web_server {
                // ...
        };

        web_server server; // You, as the library creator, know your own conflicts.
}

// Application code:
mylib::web_server web_server;

// Even if the user uses elaborate variable names, it wouldn't conflict because
// of the namespace.
```

And if you're writing an application, well, you know your own conflicts.

As for why I chose `snake_case` in the first place, it's because I thought that
it looked the prettiest. Some people (like Python programmers) use `snake_case`
for variables and functions and `PascalCase` for types, but as I said, I decided
that `consistency` was king.

### 3.2. It's okay to use the `_t` suffix

The `_t` suffix is *reserved* by POSIX. This means that if you have a type like
`myflags_t`, it's technically on POSIX's territory, so it (might) collide with
new `typedef`s introduced by POSIX in the future. But I don't think this is that
serious, because uh, as I said, you know your own conflicts. And if you have a
library, there are no worries either, since again, you're protected by a
namespace.

### 3.3. Rationale for `SCREAMING_SNAKE_CASE` macros

Because macros are confusing! To avoid this confusion, they should stand out. Of
course ideally you shouldn't have macros, but sometimes you might need them.

### 3.4. Rationale for `_` detail namespaces

Because it's the shortest name possible and it isn't a reserved identifier (if
it's not in global scope).

## 4. Indentation

Indents **MUST** be in the form of 8 column wide tabs. If you disobey this, you
are a heretic.

(Unfortunately, I'm using 8 spaces for indentation and not tabs in this document
because markdownlint complains that tabs are evil. Grr.)

Labels, case labels, and access modifiers should not be treated like they
introduce a new level of scope, because well, they don't. Also, such labels/case
labels/access modifiers should be indented one indent to the left and not to the
right. Visually, this means:

```cpp
class foobar {
public:
        int i;

private:
        float f;

protected:
        long l;
};

void quuuuux() {
        if (fooquux()) {
                goto somelabel;
        }

        bar();
somelabel:
        baz();
}

void quuuuuuuuuuux(int x) {
        switch (x) {
        case 0:
                barqux();
                break;
        case 1:
                bazqux();
                break;
        case 2:
                barbaz();
                break;
        default:
                bazbaz();
        }
}
```

Some coding styles get rid of indentation for namespaces, to save an indentation
level, like this:

```cpp
// Some coding styles do this (wrong):
namespace quxqux {
void foofoo();
void barbar();
}
```

However, you should not do this. Namespaces *do* introduce a new level of scope
unlike labels, and so they should be indented:

```cpp
// Right:
namespace quxqux {
        void foofoo();
        void barbar();
}
```

### 4.1. Rationale for 8-wide tabs

Do it or else
[Linus will get you](https://docs.kernel.org/process/coding-style.html#indentation)
(again). Well technically Linus would probably get *me* for using C++ in the
first place, but I'll cheerfully ignore that. I mean this coding style applies
to C too so if you want to be hardcore, you can still follow this coding style.

### 4.2. Rationale for outdented labels, case labels, and access modifiers

Because it looks better. Take a look at this piece of code for instance:

```cpp
void quuuuuuuuuuux(int x) {
        switch (x) {
                case 0:
                        barqux();
                        break;
                case 1:
                        bazqux();
                        break;
                case 2:
                        barbaz();
                        break;
                default:
                        bazbaz();
        }
}
```

As I already said eariler, this makes no sense because case labels don't
introduce any new scope. So what if we just naively remove the indentation?

```cpp
void quuuuuuuuuuux(int x) {
        switch (x) {
                case 0:
                barqux();
                break;
                case 1:
                bazqux();
                break;
                case 2:
                barbaz();
                break;
                default:
                bazbaz();
        }
}
```

Now, does anybody think that this looks readable? The answer is no. So we
outdent the labels.

```cpp
// Right:
void quuuuuuuuuuux(int x) {
        switch (x) {
        case 0:
                barqux();
                break;
        case 1:
                bazqux();
                break;
        case 2:
                barbaz();
                break;
        default:
                bazbaz();
        }
}
```

Now sometimes we need to add braces on a case label to have local variables in
them without having a compile error. The preferred method for that is this:

```cpp
// Right:
void quuuuuuuuuuux(int x) {
        switch (x) {
        case 0: {
                barqux();
                break;
        } case 1: {
                bazqux();
                break;
        } case 2: {
                barbaz();
                break;
        } default: {
                bazbaz();
        }}
}
```

Technically it should be like this because the braces introduce new scope, but
uh, I'll just cheerfully ignore that.

```cpp
// Technically right, but you're a heretic if you do this.
void quuuuuuuuuuux(int x) {
        switch (x) {
        case 0:
                {
                        barqux();
                        break;
                }
        case 1:
                {
                        bazqux();
                        break;
                }
        case 2:
                {
                        barbaz();
                        break;
                }
        default:
                {
                        bazbaz();
                }
        }
}
```

### 4.3. Rationale for normally indented namespaces

Some might argue that indenting namespaces normally would make indentation too
deep, like this:

```cpp
namespace quxqux {
        class exampleclass {
        public:
                void fooquxbar() {
                        std::vector<int> vec{1, 2, 3, 4, 5};
                        for (auto x: vec) {
                                if (x == 3) {
                                        // Already 5 indents!
                                        std::println("found 3 in the vector");
                                } else {
                                        std::println("no 3 found yet");
                                }
                        }
                }
        };
}
```

But if you just used your brain a little bit more, you'd realize that the deep
indentation is a signal to fix your code, as Linus would put it.

```cpp
// HEADER FILE:
namespace quxqux {
        class exampleclass {
        public:
                // Just 2 indents.
                void fooquxbar();
        };
}

// SOURCE FILE:
void quxqux::exampleclass::fooquxbar() {
        std::vector<int> vec{1, 2, 3, 4, 5};
        for (auto x: vec) {
                if (x == 3) {
                        // Just 3 indents. If you need more logic then delegate
                        // to helper functions.
                        std::println("found 3 in the vector");
                } else {
                        std::println("no 3 found yet");
                }
        }
}
```

## 5. Braces

For brace placement, use this style where the opening brace is placed on the
same line for everything, including functions:

```cpp
// Right:
void foo() {
        for (int i{}; i < 10; ++i) {
                if (i == 3) {
                        bar();
                } else {
                        baz();
                }
        }
}
```

Braces should never be omitted for single-statement blocks. Things like these
are bad:

```cpp
// Bad:
while (42)
        foo();

// Bad:
if (foobar() == "quux")
        baz();
else
        quuuuux();
```

### 5.1. Rationale for opening brace on same line and no omission of braces

`consistency`.

## 6. Alignment

You should generally avoid aligning things with opening parentheses, brackets,
or braces using spaces. Use indentation instead.

The column limit for code is 80. When something exceeds that, break it up. Why
80 columns? Because Linus.

```cpp
// Wrong:
void foo() {
        some_very_loooong_function(looong_variable_1, looong_variable_2,
                                   looong_variable_3, looong_variable_4);

        if (loong_condition_1
            && loong_condition_2
            && loong_condition_3) {
                quxquxqux();
        }
}

// Right:
void foo() {
        some_very_loooong_function(
                looong_variable_1, looong_variable_2, looong_variable_3,
                looong_variable_4
        );

        if (loong_condition_1
                && loong_condition_2
                && loong_condition_3) {
                quxquxqux();
        }
}
```

For long arrays or lists, you can align the elements (but you don't have to). If
you do want to align them, align them to the right, like this (although this is
really clang-format's job). There's no particular reason for this style.

```cpp
// As you can see, all the commas are aligned, which means the array is
// right-aligned.
std::array arr{
         1234,   3423, 123, 673,    173,  12313,     8392,    12376,   2732,
        11221, 123345, 933, 932, 123121, 373737, 21323123, 39393939, 654356, 29,
          123,    392, 584,  32
};
```

Backslashes should be aligned like this. I'd say this is the best-looking style.

```cpp
// Both are right.

#define MYMACRO some_long_thing_1 some_long_thing_2 some_long_thing_3     \
        some_long_thing_4 some_long_thing_5 some_long_thing_6             \
        some_long_thing_7 some_long_thing_8 some_long_thing_9             \
        some_loooong_thing_10 some_loooong_thing_11 some_loooong_thing_12

#define MYMACRO                                                     \
        some_long_thing_1 some_long_thing_2 some_long_thing_3       \
        some_long_thing_4 some_long_thing_5 some_long_thing_6       \
        some_long_thing_7 some_long_thing_8 some_long_thing_9       \
        some_loong_thing_10 some_loong_thing_11 some_loong_thing_12
```

Finally, the asterisks in pointer types should be aligned to the left and not to
the right:

```cpp
// Right:
int* p;

// Wrong:
int *p;
```

The same applies to references for `consistency`.

### 6.1. Rationale for avoiding aligning things with spaces

This is a snippet of code from the Khronos Vulkan tutorial:

```cpp
// Check if all required physicalDevice extensions are available
auto availableDeviceExtensions = physicalDevice.enumerateDeviceExtensionProperties();
bool supportsAllRequiredExtensions =
        std::ranges::all_of(requiredDeviceExtension,
                        [&availableDeviceExtensions](auto const &requiredDeviceExtension) {
                                return std::ranges::any_of(availableDeviceExtensions,
                                                                [requiredDeviceExtension](auto const &availableDeviceExtension) { return strcmp(availableDeviceExtension.extensionName, requiredDeviceExtension) == 0; });
                        });
```

Okay, maybe that's an extreme case, but seriously, space-alignment is just one
big massive waste. Half your code's filled up with spaces and not actual
substance.

### 6.2. Rationale for left-aligned `*`s and `&`s in pointer and reference types

If pointers were the only qualifiers of their kind to exist in C++, just like C,
then I'd probably accept the `int *p;` syntax. But unfortunately, there are also
things called references. When I was considering this problem I thought of this
example code:

```cpp
int &some_function();
```

This looked weird to me. Unlike pointers, using `&` on the result of
`some_function()` does *not* give you an `int` (declaration mimics use fails
here). So references made more sense being `int& r;` and not `int &r;`. And for
`consistency`, this left-alignedness had to apply to pointers too. Now, I'm
aware of the fact that `*` is not actually part of the type in
*variable declarations* (it's a qualifier), and also `int *p1, *p2;`, but I
decided it was worth it to sacrifice the semantic purity of `int *p1, *p2;`. So
I chose `int* p;` (and `int& r;`).

## 7. Breaking

You should also break before operators and not after them. Like this:

```cpp
// Both of these are right.

auto looooooong_variable{some_example_bitflags_1 | some_example_bitflags_2
        | some_example_bitflags_3};

auto looooooong_variable{
        some_example_bitflags_1 | some_example_bitflags_2
        | some_example_bitflags_3
};
```

If you have some long function with some long function parameters, break them up
in this fashion:

```cpp
// Right:
void loooooooooooong_function(
        loooooong_type loooong_parameter_1, loooooong_type loooong_parameter_2,
        loooooong_type loooong_parameter_3
) {
        // Rest of the function...
}
```

### 7.1. Rationale for breaking before operators

Because I thought that

```cpp
int foobar{123};
int barbaz{456};
int bazqux{500};
int lalala{42};
if (foobar == 123
        || barbaz == 456
        || bazqux == 500) {
        lalala = 37;
}
```

would be clearer than

```cpp
int foobar{123};
int barbaz{456};
int bazqux{500};
int lalala{42};
if (foobar == 123 ||
        barbaz == 456 ||
        bazqux == 500) {
        lalala = 37;
}
```

because in the latter code snippet, there isn't a clear distinction between
`bazqux == 500` and `lalala = 37;`.

### 7.2. Rationale for that particular function parameter breaking style

Here's the problem. If I have something like:

```cpp
void loooooooooooong_function(
        loooooong_type loooong_parameter_1, loooooong_type loooong_parameter_2,
        loooooong_type loooong_parameter_3) {
        loooooong_type loooong_variable{42};
}
```

then `loooong_variable` could be confused with the parameters. One easy fix
would be to put the opening brace on its own line:

```cpp
void loooooooooooong_function(
        loooooong_type loooong_parameter_1, loooooong_type loooong_parameter_2,
        loooooong_type loooong_parameter_3)
{
        loooooong_type loooong_variable{42};
}
```

But I couldn't bear the `inconsistency` of having opening braces on their own
lines for functions and not for everything else. So I made this compromise:

```cpp
void loooooooooooong_function(
        loooooong_type loooong_parameter_1, loooooong_type loooong_parameter_2,
        loooooong_type loooong_parameter_3
) {
        loooooong_type loooong_variable{42};
}
```

This separates `loooong_variable` from the parameters, is more `consistent`
because you're breaking before the closing parenthesis like in function calls,
and the opening brace isn't technically the only thing on its own line. And it
actually looks pretty good (to me, anyway).

## 8. Spacing

Bit fields, range-based `for` loops, constructor initializers, inheritance
lists, `enum class` underlying types, labels, case labels, and access modifiers
should all have their colons on the left side. There's no strong reason for
this, but I thought that it was `consistent` with label syntax (nobody puts
spaces in between label names and the `:`, after all).

```cpp
// Right:
enum class uselessenum: int {
        deadbeef = 0xDEADBEEF
};

class uselessclass {
public:
        uselessenum deadbeef{uselessenum::deadbeef};
};

class exampleclass: public uselessclass {
private:
        bool foobit: 1;

protected:
        bool barbit: 1;

public:
        bool bazbit: 1;

        exampleclass(): foobit{}, barbit{}, bazbit{} {}
};

void foo() {
        std::vector vec{1, 2, 0, 3};
        for (auto x: vec) {
                if (x == 0) {
                        goto somelabel;
                }
        }

        std::println("didn't find any 0 in the vector");
somelabel:
        switch (vec.front()) {
        case 0:
                std::println("impossible...");
                break;
        case 1:
                std::println("first element is a 1");
                break;
        case 2:
                std::println("first element is a 2");
                break;
        default:
                std::println("first element isn't 0, 1, or 2");
        }
}
```

Also, there should be no space between the `template` keyword and its parameter
list, because... because... yeah, there's no reason. Just do it or else.

You should put spaces around the `=` in function default paremeters. This is for
`consistency` with how spaces are put around `=` literally everywere else in
code.

```cpp
// Right:
void foooo(int xyz = 42);

// Wrong:
void foooo(int xyz=42);
```

Finally, you should also keep spaces around comparisons in `for`-loop
conditions. Many people do things like:

```cpp
// Wrong:
for (int i{}; i<10; ++i) {
        // ...
}
```

But for `consistency` with the fact that most people put spaces around the `<`
in every other scenario, you should do it this way:

```cpp
// Right:
for (int i{}; i < 10; ++i) {
        // ...
}
```

## 9. Classes

You should (but don't strictly have to) put `this->` before all class member
accesses. You should also always use the `class` keyword and not `struct`.
Always use `class` and not `typename` for template parameters as well.

```cpp
// Encouraged:
class asd {
public:
        int xyz;

        void foo() {
                this->xyz = 123;
        }

        void bar() {
                this->foo();
        }
};

// Discouraged:
class asd {
public:
        int xyz;

        void foo() {
                xyz = 123;
        }

        void bar() {
                foo();
        }
};

// Good:
class a {};

// Bad:
struct a {};
```

You should (but again, not strictly) add a `_` before private class members, and
getters should have the same name as the class member they are getting,
excluding the `_`. The `_` prefix requirement is mainly because functions can't
actually have the same name as a class member, so the `_` workaround is needed.

```cpp
// Encouraged:
class asd {
private:
        int _xyz;

public:
        int xyz() const noexcept { return this->_xyz };
};
```

Finally, if you have a situation where a class method has a parameter with the
same name as a member, add `_` to the end of the parameter name.

```cpp
// Encouraged:
class asd {
public:
        int xyz;

        asd(int xyz_): xyz{xyz_} {}
};
```

### 9.1. Rationale for always using `class`

`consistency`.

### 9.2. Rationale for the `_` prefix and getters and vars. having the same name

Because `someobj.xyz()` is shorter than `someobj.get_xyz()`. A `_` prefix is
used instead of `m_` for private class members because again, `_` is shorter.

## 10. Miscellaneous best practices

You should use braces for variable initialization unless you have to use
something else, because `C++ Core Guidelines`.

```cpp
// Right:
void foo() {
        int x{42};

        // Sometimes you need to use parentheses for disambiguation. Here, this
        // means "initialize with 10 default-constructed integers" and not
        // "initialize with a single element with the value 10".
        std::vector<int> vec(10);
}
```

Use `NULL` for null pointers in C and `nullptr` for null pointers in C++,
because `C++ Core Guidelines`.

Prefer the C++-style cast operators instead of the C-style cast operator if
you're using C++, because `C++ Core Guidelines`. You can use C-style casts for
cast-to-`void`s though. For example:

```cpp
// Right:
void foo() {
        (void)some_function_thats_nodiscard_but_you_know_its_safe_to_discard();
}

// Verbose, but still OK:
void foo() {
        static_cast<void>(
                some_function_thats_nodiscard_but_you_know_its_safe_to_discard()
        );
}
```

Avoid explicitly using `new` and `delete` because `C++ Core`...
[you get the point](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines).

You should put `const`, `volatile`, and `restrict` after the type name and not
before. I used to put `const` before the type and not after, but now I've
changed my mind.

```cpp
// Right:
int const x{42};
```

Use `\` and not `@` for Doxygen commands.

### 10.1. Rationale for putting `const`, `volatile`, etc. on the right side

For `consistency` with pointer syntax. I considered

```cpp
int const* const* p;
```

to be more readable than

```cpp
const int* const* p;
```

because the former reads smoothly right-to-left, as
`pointer to const pointer to const int`. On the other hand, the latter reads as
`pointer to const pointer to int const`. As you can see, when reading from
right-to-left, the former is more readable. After all, pointer syntax is
right-to-left anyway so might as well make it `consistently` right-to-left.

And of course, for `consistency`, this east `const` style applies to regular
variables like `int const x{42};` as well.

### 10.2. Rationale for `\` Doxygen commands

Because it looks cleaner than `@`.

## 11. Versioning

Your code should be versioned using the
[Semantic Versioning](https://semver.org/) system. For applications and not
libraries, it's more murky since there isn't really an "API" (maybe command line
interface? just general features?), so the rules are looser for applications.

You should also use [Keep a Changelog](https://keepachangelog.com/) for
changelogs.

### 11.1. Rationale for using SemVer and Keep a Changelog

You should. If you're lazy then use [ZeroVer](https://0ver.org/).

## 12. `.cmake-format` file for this coding style

Note: clang-format 22 or later is required.

```yaml
---
AlignAfterOpenBracket: false
AccessModifierOffset: -8
AlignArrayOfStructures: Right
AlignEscapedNewlines: LeftWithLastLine
AlignOperands: DontAlign
AlignTrailingComments:
  AlignPPAndNotPP: false
AllowShortBlocksOnASingleLine: Always
AllowShortCaseLabelsOnASingleLine: true
AllowShortIfStatementsOnASingleLine: WithoutElse
AllowShortLoopsOnASingleLine: true
AllowShortNamespacesOnASingleLine: true
BitFieldColonSpacing: After
BraceWrapping:
  SplitEmptyFunction: false
  SplitEmptyRecord: false
  SplitEmptyNamespace: false
BreakAfterAttributes: Never
BreakAfterOpenBracketBracedList: true
BreakAfterOpenBracketFunction: true
BreakAfterOpenBracketIf: true
BreakAfterOpenBracketLoop: true
BreakAfterOpenBracketSwitch: true
BreakAfterReturnType: Automatic
BreakBeforeBinaryOperators: All
BreakBeforeCloseBracketBracedList: true
BreakBeforeCloseBracketFunction: true
BreakBeforeCloseBracketIf: true
BreakBeforeCloseBracketLoop: true
BreakBeforeCloseBracketSwitch: true
BreakBeforeBraces: Custom
BreakBeforeTemplateCloser: true
BreakBinaryOperations: RespectPrecedence
BreakConstructorInitializers: AfterColon
BreakInheritanceList: AfterColon
BreakTemplateDeclarations: Yes
ConstructorInitializerIndentWidth: 8
ContinuationIndentWidth: 8
Cpp11BracedListStyle: FunctionCall
EnumTrailingComma: Remove
FixNamespaceComments: false
IncludeBlocks: Merge
IndentExternBlock: Indent
IndentGotoLabels: false
IndentPPDirectives: BeforeHash
IndentWidth: 8
InsertBraces: true
InsertNewlineAtEOF: true
KeepEmptyLines:
  AtStartOfBlock: false
  AtStartOfFile: false
LineEnding: LF
NamespaceIndentation: All
PenaltyExcessCharacter: 1000000000
PenaltyIndentedWhitespace: 1000000
PointerAlignment: Left
QualifierAlignment: Custom
QualifierOrder: [static, inline, constexpr, friend, type, const, volatile, restrict]
RemoveEmptyLinesInUnwrappedLines: true
RemoveParentheses: ReturnStatement
RemoveSemicolon: true
SkipMacroDefinitionBody: true
SpaceAfterTemplateKeyword: false
SpaceBeforeCtorInitializerColon: false
SpaceBeforeInheritanceColon: false
SpaceBeforeParens: Custom
SpaceBeforeParensOptions:
  AfterForeachMacros: false
  AfterIfMacros: false
  AfterPlacementOperator: false
SpaceBeforeRangeBasedForLoopColon: false
UseTab: Always
WrapNamespaceBodyWithEmptyLines: Never
...
```

[](_) **Tabs v. Spaces**

Ah, tabs versus spaces. The holy war of programming. As for the reason why I
chose tabs in the first place, it's because of the semantic `purity` of tabs.
One tab equals one indent. It was too good to let down.

I didn't use variable-width tabs because they would conflict with line length
limits. The same code could look fine to someone using 2-wide tabs but look long
to someone else using 4-wide or 8-wide tabs. I chose 8-column fixed-width tabs
because that felt the most conventional (and also Linus).

The line length limit is there so that you have a line to break code at. It is
80 columns because Linus. Spaces are not used for alignment because I don't like
the idea of mixing tabs and spaces.
