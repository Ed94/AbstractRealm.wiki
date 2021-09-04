(This is still a wip)

# Style Formatting

Content Regions in code should use the pragma specifier generously.

## File Scope:

Different regions of content should have 2 lines between each other.

## Enumerations

Entries should be column aligned with their assignment operator.

## Forward declares

Related declares have column alignment for each declaration in relation to each other, and should have no empty lines between each other.

## Struct & Class Scope:

Exposure specifiers should be on the same indent as the braces.


PODs should have column alignment for each member variable, if the listing is more than 4 members.

## Templates

### Specification should always be done on a separate set of lines before the main signature specification

Example:

```clike
template<typename Type>
SymbolSignatureLine
```

Exceptions:

* Forward declarations that are small (\~<80 characters)

### Instance Declaration

Nested Declarations: leave a spaces in the formatting to help make the symbol break down. (Just make it easier to distinguish.

Example:

```clike
Type< ptr<u32>>
Type< OtherType<AnotherType>, SomethingType< ptr<f32>> >
```

If it becomes difficult to see what’s going on, use a type alias before hand for a nested template to make the declaration of the templated type instance more digestible for immediate comprehension.

## Specifiers before identifier symbol should be on a separate line for the following:

* Templates
* Functions

Example:

```javascript
constexpr
ReturnType Symbol();

template<typename SomeType>
constexpr
SomeType FunctionName() noexcept;
```

*Exceptions:*

* Forward declarations that are small. (\~<80 characters)
* `static` specifier for member functions

## Function Scope:

Unrelated information should have a line between each statement

Keep related data assignments aligned  by their operator symbol.

## Built-in Indirection Types

Pointers indirection operator should be with the type declaration:

```clike
Type* Identifier
```

Reference indirection operator should be with the type declaration:

```clike
Type& Identifier
```


# Anything else should be done by feel. Please treat your code that you share with others like you would a polished report you share with colleagues. It should as digestible in the smallest amount of time possible.

Any other reason is laziness. Hopefully Dion or some editor frontend will eventually save us from this bullshit. 