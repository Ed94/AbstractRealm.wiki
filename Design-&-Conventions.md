## Design:

Abstract Realm uses an ideal approach conceptually to its design. The desire is to make the most clear cut case of an implementation for a robust scalable real-time engine. No constant, variable, class/struct or function is place in a random area for whatever reason. It is heavily inspired but does not follow the implementation of current open source engines and the engine design outlines provided by the book: "Game Engine Architecture" by Jason Gregory. 


## The convention focuses on the following:
- Clear and concise naming: Mnemonics are avoided unless the names get outrageously long. 
- Liberal use of contextual identifiers: The engine is designed to be understandable by just reading the name / scope of objects to get full context of their definition.
- To be used in a modern environment: The implementation is not designed to be read on paper. It expects proper syntax highlighting and is designed to be used with code completion/content assist/code hinting.
- Library Abstraction done in the LAL(Language Abstraction Layer) Module: The standard library is aliased from there and may have sections of it replaced with a third-party library that implements the same feature.
- Ideal Visual Alignment of information: If related symbolic information within the implementation can be aligned for ease of legibility it will be.

## Language Abstraction:

### The indirection asterisk and ampersand notations as a specifier or operator in C/C++ is an interface I don't personally like.

They come from formal language and mathematical notation, and even in those subjects, they are confusing. 
Unfortunately its not possible to preserve the same compiler behavior if the reference declaration `Type& Identifier` is wrapped with a typedef or a macro. So it will be used as usual.

### Pointers: 
Pointers are not used using the traditional specifier or operators. Instead the following wrap of the specifier and operations are used:
- `ptr<Type>: Type*`
- `getPtr(object): &Obj`
- `dref(pointer): *pointer`

### References
`Type&` must be used.

The template specification restores the standard order of const declaration on the symbols. 

## Naming

### Basic

| Context | Exposure | Style |
|----|----|----|
| Macros |    | Context_Name_Of_Macro |
| Macro Argument |    | __UPPERCASE |
| Namespaces |    | UpperCamel |
| Enums |    | ENameOfEnum |
| Constants (CT) or Static Data | Global (Cpp, Object Linkage) | UpperCamel |
|    | Global (Everywhere), Banned tho | LinkageExposed_UpperCamel |
| Language Provided Type |    | lowerCamel |
| POD |    | lowerCamel |
| Class or Structs |    | UpperCamel |
| Member Data | public | UpperCamel |
|    | protected | lowerCamel |
|    | private | lowerCamel |
| Member Functions | public | UpperCamel_Upper_Snake |
|    | protected | UpperCamel_lower_snake |
|    | private | lowerCamel_lower_snake |
| Functions | Global (Everywhere) | UpperCamel_Upper_Snake |
|    | Object Linkage (Cpp Private) | UpperCamel_lower_snake |
| Type Aliasing (Class / Struct) |    | UpperCamel |
| Type Aliasing (Langauge Provided or POD) |    | lowerCamel |
| Templates (Class and Struct) |    | TUpperCamel |
| Function Parameter (Pass by copy or readonly) |    | _lowerCamel |
| Function Parameter(Pass by reference, non-readonly, expected to mutate, already exists) |    | _lowerCamel_in |
| Function Parameter(Expected to format/write to/allocate) |    | _lowerCamel_out |
| Function Stack Variables |    | lowerCamel |
| Function Static Variable |    | _UpperCamel |
| Literals |    | _lowerCamel |

Note: There are cases where I don't follow this although I try to make that infrequent (its mostly in the LAL, or in outside cases mostly due to not realizing I did not)

# Best Practices

# Compile-Time Deduction Preferred over Preprocessor deduction:

If its possible to use constant expressions or templates in place of preprocessor macros they will be used.

Exceptions:

* Defining library use options that would "uglify" the implementation if Macros were not used. (Example: Omitting entire sections of implementation from being defined, this is quite egregious in template implementation as compared to macros)

# Referencing Preferred

If possible, a reference will be used over a pointer indirection. The only case for using pointer indirection is for parameters or members that are intended to hold optional data or arrays of data.

# Function parameters should not exceed more than 6 members

Sometimes its useful to have more, but in most cases your better off considering a pod struct reference at minimum for sending over parameters beyond this number.

# Singleton interfaces should start out as namespace function members

Or derived from related functions that produce an interface for a set of features or functionality.

Refactoring them into a static class is easy.


Platform abstraction should be done using a Template Interface Maker Pattern. (See abstract realm’s PAL module to see many cases of this being used.

# Templates = Compiler make a linkable symbol and its implementation for me or determine if you can make it for me

If you mentally keep this in mind, all templated code should make sense to you.


# Different execution contexts should use different function scopes or implementations.