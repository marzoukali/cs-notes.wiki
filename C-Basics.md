# General Notes:
* Todo: How to use CMake and makefile to build the project.
*  switch to C99 mode in CodeBlocks:
   To switch to C99 mode in CodeBlocks, follow the next steps:
      1. Click Project/Build options, then in tab Compiler Settings choose subtab Other options, and place -std=c99 in the text area, and click Ok.
      2. This will turn C99 mode on for your Compiler.

# Arrays:
## One-dimensional:

* code: [One-dimensional Arrays](https://github.com/marzoukali/cs-notes/blob/dev/C/src/basics-c/arrays_basics.c).

# Structures:
* A structure is a user-defined data type in C/C++. A structure creates a data type that can be used to group items of possibly different types into a single type.
* Note: In C++, the struct keyword is optional before in declaration of a variable. In C, it is mandatory.
* What is designated Initialization in C99?
* Struct array:
```
struct Point 
{ 
   int x, y; 
}; 
  
int main() 
{ 
   // Create an array of structures 
   struct Point arr[10]; 
  
   // Access array members 
   arr[0].x = 10; 
   arr[0].y = 20; 
  
   printf("%d %d", arr[0].x, arr[0].y); 
   return 0; 
} 
```
* Struct Pointer:
```
struct Point 
{ 
   int x, y; 
}; 
  
int main() 
{ 
   struct Point p1 = {1, 2}; 
  
   // p2 is a pointer to structure p1 
   struct Point *p2 = &p1; 
  
   // Accessing structure members using structure pointer 
   printf("%d %d", p2->x, p2->y); 
   return 0; 
}
```

* [code](https://github.com/marzoukali/cs-notes/blob/dev/C/src/basics-c/structures-basics.c).

# Important links:
* https://github.com/rby90/Project-Based-Tutorials-in-C

# Well designed projects:
* https://github.com/microsoft/lagscope