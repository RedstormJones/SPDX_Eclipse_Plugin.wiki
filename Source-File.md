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