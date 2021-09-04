# Content Order

Content order is important, and if done well can lead to code being insanely easy to navigate, and comprehend.

## Universal Rules:

* Alphabetic Order is assumed. (**This can be overridden but must be declared in the file summary that it is, and for what)**
* Namespace Usings (Namespaced symbol exposure to another scope): should be done in the most limiting scope necessary, or where deemed fit, they should never occur in global scope unless its within a Object file (Cpp).

## Header (Hpp)

*Headers are the main unit of definition shared functionality across a compilation scope. They can act as a “blueprint” for what object files (usually one object file) will have the implementation for, thus providing a proper overview if done correctly. The header should be the red carpet to understanding the interface of moving parts for a projec*t.

### **Comment: File Summary**

*Provide some contextual information, should be brief with some notes on things to look out for or know ahead of time, most of the information should be in documentation instead.*

### **Pragma once or Header Guard**

*Should be at the top of every header.*

### **Includes, or module imports**

*Includes section can have macros to manipulate what the includes provide.*

### Global ‘C’ Symbol Scope

*The global scope should be avoided and should be considered a necessary evil for dealing with C polluted implementation from either the platform or third-party content. The only thing that should exist here is stuff from other sources, not a project you make internally for Metavoke.*

#### **Macros**

*While macros can be defined later on near their usage, they should be defined if possible before anything else is done.*

#### **Enumerations**

1. enums
2. namespaced enums
3. enum classes

*If using bare enums, please consider using a namespaced enum instead. No new implementation should really use enums, not even in Unreal for example.*

#### **Templates**

*Templates are a special case, because after enumerations, they can be used to generate any sort of supported language feature declared after. They should be declared bunched with their assoicated non-generated version of what they will generate (templated using, struct, class, etc). The order should take into consideration for the context of what other non-templated content will be nearby definition wise.*

***Exception: Trait or Constraint defining templates should be defined before the first object implementing said trait, or in their own dedicated header for defining traits.***

#### **Type Declares/Aliases:**

1. typedefs (*Don’t do this)*
2. usings (Except namespace usings)
3. forward declares (symbol signatures)

#### **Structs**

1. PODs (Plain Old DataType)
2. structs with some member functionality, or extra goodies.

#### **Classes**

1. Object-Oriented
2. Singletons

#### **Compile-Time Constants (constexpr or constinit)**

#### **External Linkage**

1. **Static Data (DON’T DO THIS, SERIOUSLY)**
2. **C Linkage**

#### **Functions**

*Functions that self-organize to interfacing with common static objects or functionality should become a singleton pattern instead.*

For singleton patterns use a namespace wrap first if you don’t need it to be templated, or use classes if you want a more explicit singleton that allows for protected members.

1. Module Specific
2. Singleton / Feature Specific
3. Operators

#### Literals

### Namespace Scope

#### Follows the same rules as the global ‘C’ symbol namespace scope.

Exceptions:

* Namespace Usings are fine but should be avoided ussually, keep in mind that any other file with this header will have the namespace with this namespace’s member symbols exposed.

### Template Header Includes:

Template Headers must be included in the header, they should be included after all other implementation or forward declares are complete. (Or they can actually be done I think the object file right after the header include…)

## Object Implementation (Cpp)

### Comment: File Summary

*Provide some contextual information, should be brief with some notes on things to look out for or know ahead of time, most of the information should be in documentation instead.*

### Parent Header

**Single Parent Rule:** No Object file is allowed to implement for more than one header’s definitions.

### Includes, or module imports

### Global ‘C’ Symbol Scope

**Note for the following declarations that were not previously declared in a header:**

Since the following symbols are only being declared in an object file, it should be noted that the object file will only be able use symbols defined here. Keep mind the same issue with defining any sort of symbol here applies, once the symbol hits the linker its going to name-clash with other symbols, so keep that in mind if its not predeclared in a header the name should most likely be wrapped in a Object File namespace at minimum or better a module namespace.

#### Macros

*While macros can be defined later on near their usage, they should be defined if possible before anything else is done.*

#### Enumerations

1. enums
2. namespaced enums
3. enum classes

*If using bare enums, please consider using a namespaced enum instead. No new implementation should really use enums, not even in Unreal for example. Even though its an object file, any globally defined enums can still have name clashing during linking.*

#### **Templates**

*Templates are a special case, because after enum classes, they can be used to generate any sort of supported language feature declared after. They should be declared bunched with their assoicated non-generated version of what they will generate (templated using, struct, class, etc). The order should take into consideration for the context of what other non-templated content will be nearby definition wise.*

***Exception: Trait or Constraint defining templates should be defined before the first object implementing said trait, or in their own dedicated header for defining traits.***

#### **Type Declares/Aliases:**

1. typedefs (*Don’t do this)*
2. usings (Namespace usings are fine since its just for the object file scope)
3. forward declares (symbol signatures) : For symbols that are defined later in the object file.

#### **Structs**

1. PODs (Plain Old DataType)
2. structs with some member functionality, or extra goodies.

#### **Classes**

1. Object-Oriented
2. Singletons

#### **Compile-Time Constants (constexpr or constinit)**

#### Static Data

1. Struct Member Data
2. Class Member Data
3. Object File Data

#### Struct  Member Function Implementation

1. Members
2. Interface Members
3. Base Override Members
4. Operators

#### Class  Member Function Implementation

1. Members
2. Interface Members
3. Base Override Members
4. Operators

#### **Function Implementation**

*Functions that self-organize to interfacing with common static objects or functionality should become a singleton pattern instead.*

For singleton patterns use a namespace wrap first if you don’t need it to be templated, or use classes if you want a more explicit singleton that allows for protected members.

1. Header Declared (Public)
   1. Module Specific
   2. Singleton / Feature Specific
   3. Operators
2. Object Declared (Private)
   1. Module Specific
   2. Singleton / Feature Specific
   3. Operators

### Namespace Scope

The same as global ‘C’ symbol scope.

## Template Header (Tpp)

Template headers are included right after the parent header in a Object File (Cpp) or at the end of a header file (Hpp).


**At the top of every file there should be the parent header declared but commented out.**

```clike
// Parent Header
//#include "NameOfParentHeader.hpp"
```


They follow the same layout as Object Implementation file, however they can **ONLY** have template implementation, and no template file can have the following:

* Enumerations
* Static Data

## Function Scope (Any File Type)

All function scope member symbols must be declared immediately before their scope usage. *If its global its done before any execution flow is declared within the scope.*

### Macros

**MUST BE UNDEFINED RIGHT AFTER LAST USAGE SCOPE. No Macro intended for a function only should leak out to the the rest of the file definitions, even its the very last function implementation in a file.**

### Compile-Time Constants (constexpr, constinit)

### Static Scoped Data

### Stack Data

### Execution Implementation

### Control flow execution

1. Compile-Time Flow
2. Run-Time Flow

## Struct/Class Member Scope

### Exposure order:

1. public
2. protected
3. private (Do not use this unless you are exporting the project for use by other teams or the public)

*This is just the default order, however this easily not be followed depending on what occurs with implementation organization, especially with larger implementation.*

### Namespace Exposure (Usings)

*This is perfectly fine as its a very safe implicit exposure only for the members of the class.*

### **Member Type Declares/Aliases:**

1. typedefs (*Don’t do this)*
2. usings (Non Namespace)
3. forward declares (symbol signatures)

### Member Enums:

1. enums (These are fine, especially if you wanted to make a custom enum class using the regular class specifier)
2. enum class

### **Static Compile-Time Constants (constexpr or constinit)**

### Friend Declarations

### **Member structs**

1. PODs (Plain Old DataType)
2. structs with some member functionality, or extra goodies.

### **Member classes**

1. Object-Oriented
2. Singletons

### Scope Lifetime

1. Constructors
2. Destructors

### Member Functions

1. Static
2. Object
3. Interface Implementation
4. Base Class Overrides

### Operators

### Member Variables

### Static Member Variables