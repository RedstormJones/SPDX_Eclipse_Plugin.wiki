# 1.0 Basics

## 1.1 Filenames 

The source file name consists of the case-sensitive name of the top-level class it contains, plus the .java extension.  
Examples: `ClassName.java; CreateLicense.java`

### 1.1.1

All source files should begin with a c-style comment that lists the class name, version information, date, and copyright notice:

`/*`  
 `* Classname`  
 `* `  
 `* Version information`  
 `*`  
 `* Date`  
 `* `  
 `* Copyright notice`  
 `*/`  

## 1.2 File encoding

All the source files must be encoded in UTF-8 format.

## 1.3 Working with special characters 

### 1.3.1 Whitespace characters 

The space character must always be used instead of the tab character.  
Aside from the line terminator sequence, the ASCII horizontal space character (0x20) is the only whitespace character that appears anywhere in a source file. This implies that:
> All other whitespace characters in string and character literals are escaped.
> Tab characters are not used for indentation.

4 space indents for blocks. Never use tabs. When in doubt, be consistent with the code.  
8 space indents for line wraps, including function calls and assignments.  
Correct example:  
`Instrument i =`  
        `someLongExpression(that, wouldNotFit, on, one, line);`  
Wrong example:  
`Instrument i =`  
    `someLongExpression(that, wouldNotFit, on, one, line);`  

1.3.3 Non-ASCII characters 

For the remaining non-ASCII characters, either the actual Unicode character (e.g. ∞) or the equivalent Unicode escape (e.g. \u221e) is used, depending only on which makes the code easier to read and understand.
In the Unicode escape case, and occasionally even when actual Unicode characters are used, an explanatory comment can be used for future identifications.
Examples:  
`String unitAbbrev = "μs";`  
`return "\ufeff" + content; // byte order mark`   

# 2.0 Structure

A source file consists of, respectively:

* 2.1 License or copyright information, if present
* 2.2 Package statement
* 2.3 Import statements
* 2.4 Exactly one top-level class
* 2.5 Exactly one blank line separating each section that is present.

## 2.1 License or copyright information

If license or copyright information belongs in a file, it belongs before all.

## 2.2 Package statement 

The package statement is not line-wrapped. The column limit does not apply to package statements.

## 2.3 Import statements 

### 2.3.1 No wildcard imports 

Wildcard imports, static or otherwise, are not used.

### 2.3.2 No line-wrapping 

Import statements are not line-wrapped. The column limit does not apply to import statements.

### 2.3.3 Ordering and spacing 

Import statements are divided into the following groups, in this order, with each group separated by a single blank line:

* All static imports in a single group
* com.google imports (only if this source file is in the com.google package space)
* Third-party imports, one group per top-level package, in ASCII sort order
* for example: android, com, junit, org, sun
* java imports
* javax imports

## 2.4 Class declaration 

### 2.4.1 Exactly one top-level class declaration 

Each top-level class resides in a source file of its own.

### 2.4.2 Class member ordering 

The ordering of the members of a class can have a great effect on learnability, but there is no single correct recipe for how to do it.
Each class should order its members in some logical order, which its maintainer could explain if asked. The logical order can be referred as the language processing order.

### 2.4.3 Overloads: never split 

When a class has multiple constructors, or multiple methods with the same name, these appear sequentially, with no intervening members.