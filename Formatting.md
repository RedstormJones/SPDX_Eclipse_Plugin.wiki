# 1.0 Formatting 

## 1.1 Braces 

### 1.1.1 Braces are used where optional 

Braces are used with `if`, `else`, `for`, `do` and `while` statements, even when the body is empty or contains only a single statement.

### 1.1.2 Nonempty blocks

Braces follow the Kernighan and Ritchie style ("Egyptian brackets") for nonempty blocks and block-like constructs:

* No line break before the opening brace.  
* Line break after the opening brace.  
* Line break before the closing brace.  
* Line break after the closing brace (if that brace terminates a statement or the body of a method, constructor or named class). For example, there is no line break after the brace if it is followed by else or a comma.  
Example:  
`return new MyClass() {`  
  `@Override public void method() {`  
    `if (condition()) {`  
      `try {`  
        `something();`  
      `} catch (ProblemException e) {`  
        `recover();`  
      `}`  
    `}`  
  `}`  
`};`  

### 1.1.3 Empty blocks: may be concise 

An empty block or block-like construct may be closed immediately after it is opened, with no characters or line break in between ({}), unless it is part of a multi-block statement.  
Example:  
`  void doNothing() {}`  

## 1.2 One statement per line 

Each statement is followed by a line-break.

## 1.3 Column limit 100 

Projects are free to choose a column limit of 100 characters. Except as noted below, any line that would exceed this limit must be line-wrapped.  
Exceptions:  
* Lines where obeying the column limit is not possible.  
* package and import statements.  
* Command lines in a comment that may be cut-and-pasted into a shell.  

## 1.4 Line-wrapping 

Terminology Note:  
> When code that might otherwise legally occupy a single line is divided into multiple lines, typically to avoid overflowing the column limit, this activity is called line-wrapping.  
> There is no comprehensive, deterministic formula showing exactly how to line-wrap in every situation. Very often there are several valid ways to line-wrap the same piece of code.  
> The prime directive of line-wrapping is: prefer to break at a higher syntactic level.  

## 1.5 Whitespace 

### 1.5.1 Vertical Whitespace 

A single blank line appears:  

* Between consecutive members (or initializers) of a class:  
fields, constructors, methods, nested classes, static initializers, instance initializers.  
* Within method bodies, as needed to create logical groupings of statements.  
* As required by other sections of this document.  
* Multiple consecutive blank lines are permitted, but never required (or encouraged).  

### 1.5.2 Horizontal whitespace 

A single ASCII space also appears in the following places only:  

* Separating any reserved word, such as if, for or catch, from an open parenthesis (() that follows it on that line  
* Separating any reserved word, such as else or catch, from a closing curly brace (}) that precedes it on that line  
* After ,:; or the closing parenthesis ()) of a cast  
* On both sides of the double slash (//) that begins an end-of-line comment. Multiple spaces are allowed, but not required.  
* Between the type and variable of a declaration: List<String> list  

### 1.5.3 Horizontal alignment: never required 

Terminology Note:  
> Horizontal alignment is the practice of adding a variable number of additional spaces in the code with the goal of making certain tokens appear directly below certain other tokens on previous lines.  

## 1.6 Grouping parentheses: recommended 

Optional grouping parentheses are omitted only when author and reviewer agree that there is no reasonable chance the code will be misinterpreted without them, nor would they have made the code easier to read. It is not reasonable to assume that every reader has the entire Java operator precedence table memorized.  

## 1.7 Specific constructs 

### 1.7.1 Enum classes 

After each comma that follows an enum constant, a line-break is optional.  
Example:  
`private enum Suit { CLUBS, HEARTS, SPADES, DIAMONDS }`  
Since enum classes are classes, all other rules for formatting classes apply.  

### 1.7.2 Variable declarations 

Every variable declaration (field or local) declares only one variable: declarations such as int a, b; are not used. Local variables are not habitually declared at the start of their containing block or block-like construct.   

### 1.7.3 Arrays

Any array initializer may optionally be formatted as if it were a "block-like construct."  
Example:  
new int[]  
    {0, 1, 2, 3}  

### 1.7.4 Switch statements 

Terminology Note:  
> Inside the braces of a switch block are one or more statement groups. Each statement group consists of one or more switch labels, followed by one or more statements.  

### 1.7.5 Annotations 

* Annotations applying to a class, method or constructor appear immediately after the documentation block.  
* Each annotation is listed on a line of its own (that is, one annotation per line).  
* Line breaks do not constitute line-wrapping, so the indentation level is not increased.  
Example:  
`@Override`  
`@Nullable`  
`public String getNameIfPresent() { ... }`  

### 1.7.6 Comments 

Block comments are indented at the same level as the surrounding code. They may be in `/* ... */` style or `// ...` style. For multi-line `/* ... */` comments, subsequent lines must start with `*` aligned with the `*` on the previous line.  
`/*`  
 `* This is          // And so           /* Or you can`  
 `* okay.            // is this.          * even do this. */`  
 `*/`  
Comments are not enclosed in boxes drawn with asterisks or other characters.  

### 1.7.7 Modifiers 

Class and member modifiers, when present, appear in the order recommended by the Java Language Specification:  
01. public  
02. protected  
03. private  
04. abstract  
05. static  
06. final  
07. transient  
08. volatile  
09. synchronized  
10. native  
11. strictfp  

### 1.7.8 Numeric Literals 

long-valued integer literals use an uppercase L suffix, never lowercase (to avoid confusion with the digit 1). For example, 3000000000L rather than 3000000000l.