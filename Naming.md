# 1.0 Naming 

## 1.1 Rules common to all identifiers 

Identifiers use only ASCII letters and digits, and in two cases noted below, underscores. Thus each valid identifier name is matched by the regular expression `\w+ `.

## 1.2 Rules by identifier type 

### 1.2.1 Package names 

Package names are all _lowercase_, with consecutive words simply concatenated together (no underscores).  
Examples:    
com.example.deepspacenot  
com.example.deepSpace  
com.example.deep_space  

### 1.2.2 Class names

Class names are written in _UpperCamelCase_. Class names are typically nouns or noun phrases.   
For example, _Character_ or _ImmutableList_. Interface names may also be nouns or noun phrases, but may sometimes be adjectives or adjective phrases instead.  
Test classes are named starting with the name of the class they are testing, and ending with Test.  

### 1.2.3 Method names 

Method names are written in _lowerCamelCase_. Method names are typically verbs or verb phrases. Underscores may appear in JUnit test method names to separate logical components of the name. One typical pattern is test<MethodUnderTest>_<state>, for example testPop_emptyStack. There is no One Correct Way to name test methods.

### 1.2.4 Constant names 

Constant names use CONSTANT_CASE: all uppercase letters, with words separated by underscores.  
Examples:  
`// Constants`  
`static final int NUMBER = 5;`  
`static final ImmutableList<String> NAMES = ImmutableList.of("Ed", "Ann");`  
`static final Joiner COMMA_JOINER = Joiner.on(',');  // because Joiner is immutable`  
`static final SomeMutableType[] EMPTY_ARRAY = {};`  
`enum SomeEnum { ENUM_CONSTANT }`  

`// Not constants`  
`static String nonFinal = "non-final";`  
`final String nonStatic = "non-static";`  
`static final Set<String> mutableCollection = new HashSet<String>();`  
`static final ImmutableSet<SomeMutableType> mutableElements = ImmutableSet.of(mutable);`  
`static final Logger logger = Logger.getLogger(MyClass.getName());`  
`static final String[] nonEmptyArray = {"these", "can", "change"};`  
`These names are typically nouns or noun phrases;`  

### 1.2.5 Non-constant field names 

Non-constant field names are written in _lowerCamelCase_. These names are typically nouns or noun phrases. For example, computedValues or index.

### 1.2.6 Parameter names 

Parameter names are written in _lowerCamelCase_. One-character parameter names should be avoided.

### 1.2.7 Local variable names 

Local variable names are written in _lowerCamelCase_, and can be abbreviated more liberally than other types of names. However, one-character names should be avoided, except for temporary and looping variables.  
Even when final and immutable, local variables are not considered to be constants, and should not be styled as constants.

### 1.2.8 Type variable names 

Each type variable is named in one of two styles:
* A single capital letter, optionally followed by a single numeral (Ex.: E, T, X, T2) 
* A name in the form used for classes, followed by the capital letter T (Ex.: RequestT, FooBarT) 