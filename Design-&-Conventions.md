## Design:

Abstract Realm uses an ideal approach conceptually to its design. The desire is to make the most clear cut case of an implementation for a robust scalable real-time engine. No constant, variable, class/struct or function is place in a random area for whatever reason. It is heavily inspired but does not follow the implementation of current open source engines and the engine design outlines provided by the book: "Game Engine Architecture" by Jason Gregory. 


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
- `getPtr(object): &Obj`
- `dref(pointer): *pointer`

The template specification restores the standard order of const declaration on the symbols. 

## Naming

Macros: Context_Name_Of_Macro

Enums: ENameOfEnum

Global Constants or Variables: UpperCamel

Struct Members: UpperCamel

Class Members:
- Public: UpperCamel
- Protected: lowerCamel
- Private: lowerCamel

Functions names: (Currently UpperCamel)  
(In future update)  
public: UpperCamel_Upper_Snake  
private: UpperCamel_lower_snake  
(Where each starts with a verb and the "snake" is specifier)

Function Parameter names: _lowerCamel, if a reference out _lowerCamel_out

Function stack variable names: lowerCamel

Function static variable names: _UpperCamel  
(I need to fix this in a bunch of places, I didn't follow it I believe...)

Type Naming: UpperCamel

## Referencing Preferred

If possible, a reference will be used over a pointer indirection. The only case for using pointer indirection is for parameters or members that are intended to hold optional data or arrays of data.

## Compile-Time Deduction Preferred over Preprocessor deduction.

If its possible to use constant expressions or templates in place of preprocessor macros they will be used.

Exceptions:
- Defining library use options that would "uglify" the implementation if Macros were not used.
(Example: Omitting entire sections of implementation from being defined, this is quite egregious in template implementation as compared to macros)