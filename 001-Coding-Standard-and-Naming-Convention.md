# Introduction

These coding standards and the naming convention are to be used at all time during the development of AVLFEM. The code should be validated against it during code reviews in order to be valid and for a coding task to be considered reviewed.

# Coding Standard

The two official development languages to be used are C++ and Python. Any other language must be approved by the whole team and must only be used if absolutely necessary.

In order to help referencing to this standard during reviews, the standard will be numerated.

## C++ Standard

### 1.001 All functions should be separated into 4 sections.
All function have to be separated in the following sections :
* Declaration
* Input
* Process
* Output

Every section should be preceded by a comment block defining it. The comments should be the following.
```
/* Section Title (Input, Process or Output) - Function Name
Description
*/
```
### 1.002 Local variable declaration must always be done in the Declaration section.
No function local variable should be done outside the declaration section. This include nested declaration like the following :
`for(int i = 0; i<x; ++i)`

### 1.003 Variables should always be defined when declared.
This is done in order to prevent instability as some compiler do not clear a variable if no value have been entered. If the initial value is not known, a variable should be declared as `0`.

### 1.004 Pointers should always be defined when declared.
This is extremely important as this could cause unexpected behaviour that could lead to crashes. If the pointer value is not known at declaration, the value should be `nullptr`.

### 1.005 Prefer using for loops over while loops.
As classic for loop have a fixed number of iteration, the performance of the application will be more stable. This will also simplify readability and re-usability of the code.

### 1.006 Curly braces should always be on their own line.
In order to keep the code as clear as possible and to keep a consistency through the whole code, the curly braces will always be alone on an individual line, like the following example :
```
void Function()
{
  Foo;
}
```

### 1.007 Indentation will be of 2 spaces.
This will allow the code to not be too far on the right of the screen. Make sure the tabulation are made of space characters and not tabulation characters.

In order to change the indentation in Code::Blocks, go to Settings->Editor...
Then, make sure you have the `Use TAB character` uncheck. Change the TAB size in spaces to 2.
![Code::Blocks Editor Menu](https://raw.githubusercontent.com/wiki/louischarlespelletier/AVLFEM/Attachments/001-Coding-Standard-and-Naming-Convention/Avlfem00Wiki001Img000.png)

### 1.008 Every local function and variable should be declared in an associated header file.
It is important that every declaration made outside of a function should be made in a header file to make sure that everything is declared first to the compiler to be available for further instructions.

### 1.009 Every function should have a block description above it's signature in the header file.
A description block should be included under every function prototype to describe the expected inputs and the expected output, as well as a brief overview of the process used.

### 1.010 Constant value should be created via define statement in the header folder.
Constant value should be implemented as follow : `#define CONST_VALUE_OF_5 5`

## Python Standard

_To be completed by visim3._

# Naming Convention

A name may have to include a component number. Those numbers are listed in the table below :

| Number        | Component                  |
| :-----------: |:--------------------------:|
| 00            | General/Project Management |
| 01            | Data Management            |
| 02            | Mesher                     |
| 03            | General Physics            |
| 04            | Finite Element Solver      |
| 05            | User Interface             |

A name may also include a data type. Those types are identified according the table below :

| Identifier | Type          | Size (byte) |
| :--------: |:-------------:| :---------: |
| 00         | void          | 0           |
| I4         | int           | 4           |
| F4         | float         | 4           |
| F8         | double        | 8           |
| C1         | char          | 1           |
| L1         | unsigned char | 1           |
| L4         | unsigned long | 4           |

## Class and Function name

### 3.001 Every class or function name should be in Camel-Case.
Note that no underscore are allowed.

### 3.002 No special characters are allowed.
The only characters allowed are alphanumerical characters.

### 3.003 Public function must respect the general format.
The general format goes as follow.
`AvlfemCoordTable01CreateTableI4`

| Avlfem       | CoordTable | 01               | CreateTable   | I4            |
| :----------: | :--------: | :--------------: | :-----------: | :-----------: |
| Product Name | Asset Name | Component Number | Function Name | Function type |

## Variable name

### 4.001 Every variable name should be in lowercase, separated by underscore.
Note that underscores are mandatory to separate each word.

### 4.002 No special characters are allowed.
The only characters allowed are alphanumerical characters.

### 4.003 Public variable must respect the general format.
The general format goes as follow.
`int avlfem_coord_table_01_index_i4`

| avlfem       | coord_table | 01               | index         | i4            |
| :----------: | :---------: | :--------------: | :-----------: | :-----------: |
| Product Name | Asset Name  | Component Number | Variable Name | Variable type |

## Constant name

### 5.001 Every constant name should be in uppercase, separated by underscore.
Note that underscores are mandatory to separate each word.

### 5.002 No special characters are allowed.
The only characters allowed are alphanumerical characters.