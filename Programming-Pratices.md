# 1.0 Programming Practices 

## 1.1 @Override: always used 

A method is marked with the @Override annotation whenever it is legal. This includes:  
* A class method overriding a super-class method.
* A class method implementing an interface method.
* An interface method re-specifying a super-interface method.

## 1.2 Caught exceptions: not ignored 

Except as noted below, it is very rarely correct to do nothing in response to a caught exception. Typical responses are to log it, or if it is considered "impossible", re-throw it as an AssertionError.
When it truly is appropriate to take no action whatsoever in a catch block, the reason this is justified is explained in a comment.  
`try {`  
  `int i = Integer.parseInt(response);`  
  `return handleNumericResponse(i);`  
`} catch (NumberFormatException ok) {`  
  `// it's not numeric; that's fine, just continue`  
`}`  
`return handleTextResponse(response);`  
**Exception**: In tests, a caught exception may be ignored without comment if it is named expected. The following is a very common idiom for ensuring that the method under test does throw an exception of the expected type, so a comment is unnecessary here.  
`try {`  
  `emptyStack.pop();`  
  `fail();`  
`} catch (NoSuchElementException expected) {`  
`}`  

## 1.3 Static members: qualified using class 

When a reference to a static class member must be qualified, it is qualified with that class's name, not with a reference or expression of that class's type.  
`Foo aFoo = ...;`  
`Foo.aStaticMethod(); // good`  
`aFoo.aStaticMethod(); // bad`  
`somethingThatYieldsAFoo().aStaticMethod(); // very bad`  

## 1.4 Clean Code

* Keep code where it belongs.
* Keep methods short. Consider anything over 20 lines a suspect.
* A class should be a small batch of code, with only a few variables, a couple of dozen methods.
* Eliminate duplication in your code; use abstraction.
* Give public methods short names, but use long descriptive names for private methods.
* Improve code slightly every time you touch it.
* Make comprehensive tests. Test code should be of the same quality as production code.
* Don't initialize variables to 0 or null where it's not required (redundant).
* Keep the public API simple. If the method doesn't need to be public.

## 1.5 Code Design

* Always construct objects in valid state.
* Use nested constructors to eliminate redundant code.
* Avoid multiple exits from loops and introducing boolean "flag" variables.
* Try to have exactly one return at the end of functions.
* Do not use System.exit().
* One class per file is a tip (inner classes excluded).
* Use packages to modularlize complex programs.
* Report errors and handle I/O in the main program.
* Avoid OS depedent behavior, e.g., Unix-centric constants "\n", "/", etc.
* Never declare implementation types.