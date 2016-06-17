# Table of contents
1. [SourceFile](#source-file)
 1. [File Name](#file-name)
 2. [Source file structure](#source-file-structure)
2. [Formatting](#formatting)
 1. [Braces](#braces)
 2. [Column Limit](#column-limit)
3. [Naming](#naming)
 1. [Package names](#package-names)
 2. [Class names](#class-names)
 3. [Method names ](#method-names)
 4. [Test methods](#test-methods)
 5. [Constant names](#constant-names)
 6. [Private members](#private-members)

# Source file
## File Name
The source file name consists of the case-sensitive name of the top-level class it contains, plus the ```.java``` extension.


## Source file structure

A source file consists of, in order:

1. License or copyright information, if present
2. Package statement
3. Import statements
4. Exactly **one** top-level class

# Formatting

## Braces
Write in K&R style

Example:
```java
return new MyClass() {
  @Override 
  public void method() {
    if (condition()) {
      try {
        something();
      } catch (ProblemException e) {
        recover();
      }
    }
  }
};
```

## Column Limit: 100


# Naming
## Package names
Package names are all lowercase, with consecutive words simply concatenated together (no underscores). For example, ```com.example.deepspace```, not ```com.example.deepSpace``` or ```com.example.deep_space```.



## Class names
Class names are written in UpperCamelCase.

Class names are typically nouns or noun phrases. For example, ```Character``` or ```ImmutableList```. Interface names may also be nouns or noun phrases (for example, ```List```), but may sometimes be adjectives or adjective phrases instead (for example, ```Readable```).

There are no specific rules or even well-established conventions for naming annotation types.

Test classes are named starting with the name of the class they are testing, and ending with ```Test```. For example, ```HashTest``` or ```HashIntegrationTest```.

## Method names
Method names are written in lowerCamelCase.
Method names are typically verbs or verb phrases. For example, ```sendMessage``` or ```stop```.

## Test methods
Underscores may appear in JUnit test method names to separate logical components of the name. One typical pattern is ```test<MethodUnderTest>_<inputData>_<expectedReult>```, for example ```testAdd_TwoNegativeNumbers_ShouldProduceNegativeNumber```.

## Constant names
Every constant is a static final field, but not all static final fields are constants. Before choosing constant case, consider whether the field really feels like a constant. For example, if any of that instance's observable state can change, it is almost certainly not a constant. Merely intending to never mutate the object is generally not enough. Examples:

```java
// Constants
static final int NUMBER = 5;
static final ImmutableList<String> NAMES = ImmutableList.of("Ed", "Ann");
static final Joiner COMMA_JOINER = Joiner.on(',');  // because Joiner is immutable
static final SomeMutableType[] EMPTY_ARRAY = {};
enum SomeEnum { ENUM_CONSTANT }

// Not constants
static String _nonFinal = "non-final";
final String _nonStatic = "non-static";
static final Set<String> _mutableCollection = new HashSet<String>();
static final ImmutableSet<SomeMutableType> _mutableElements = ImmutableSet.of(mutable);
static final Logger _logger = Logger.getLogger(MyClass.getName());
static final String[] _nonEmptyArray = {"these", "can", "change"};
```

## Private members
Private members should always start with an underscore. Examples:
```java
private int _counter = 0;
private float _randomNumber = 12.34;
```

# Reference
[Google Coding Conventions](https://google.github.io/styleguide/javaguide.html)

***
# Author
Peer David @csar8228  