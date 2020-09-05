## Design:

Abstract Realm uses an ideal approach conceptually to its design. There is extra scrutiny in how the different modules of the engines are organized. Where implementation was traditionally placed in conventional engines is not always followed but is heavily inspired by current open source engines and the engine design outlines provided by the book: "Game Engine Architecture" by Jason Gregory.

The desire is to make the most clear cut case of an implementation for a robust scalable real-time engine. 

## The convention focuses on the following:
- Clear and concise naming: Mnemonics are avoided unless the names get outrageously long. 
- Liberal use of contextual identifiers: The engine is designed to be understandable by just reading the name / scope of objects to get full context of their definition.
- To be used in a modern environment: The implementation is not designed to be read on paper. It expects proper syntax highlighting and is designed to be used with code completion/content assist/code hinting.
- Library Abstraction done in the LAL(Language Abstraction Layer) Module: The standard library is aliased from there and may have sections of it replaced with a third-party library that implements the same feature.
- Ideal Visual Alignment of information: If related symbolic information within the implementation can be aligned for ease of legibility it will be.

## Language Abstraction:

### Pointers: 
Pointers are not used using the traditional specifier or operators. Instead the following wrap of the specifier and operations are used:
- `ptr<Type>: Type*`
- `getAddress(object): &Obj`
- `dref(pointer): *pointer`

The template specification restores the standard order of const declaration on the symbols. 

## Naming

Macros: VT_Context_Name_Of_Macro

Enums: ENameOfEnum

Global Constants or Variables: UpperCamel

Struct Members: UpperCamel

Class Members:
- Public: UpperCamel
- Protected: lowerCamel
- Private: lowerCamel

Functions names: UpperCamel

Function Parameter names: _lowerCamel

Function stack variable names: lowerCamel

Function static variable names: _UpperCamel

Type Naming: UpperCamel

## Referencing Preferred

If possible, a reference will be used over a pointer indirection. The only case for using pointer indirection is for parameters or members that are intended to hold optional data or arrays of data.

## Compile-Time Deduction Preferred over Preprocessor deduction.

If its possible to use constant expressions or templates in place of preprocessor macros they will be used.

Exceptions:
- Defining library use options that would "uglify" the implementation if Macros were not used.
(Example: Omitting entire sections of implementation from being defined, this is quite egregious in template implementation as compared to macros)