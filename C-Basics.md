# General Notes:
* Todo: How to use CMake and makefile to build the project.
*  switch to C99 mode in CodeBlocks:
   To switch to C99 mode in CodeBlocks, follow the next steps:
      1. Click Project/Build options, then in tab Compiler Settings choose subtab Other options, and place -std=c99 in the text area, and click Ok.
      2. This will turn C99 mode on for your Compiler.

# Arrays:
## One-dimensional:
### Code: [One-dimensional Arrays](https://github.com/marzoukali/cs-notes/blob/dev/C/src/basics-c/arrays_basics.c).
### Notes:
* We can define dynamic arrays with malloc or static arrays with new keyword in c.
* A very descriptive example to shows exactly where the arrays stored in memory (C++):

```
// C++ code -- non-vector parts are also true for C
 
int arr1[100000]; // BSS
vector<int> arr2; // HEAP
 
struct DumbStruct {
    int someArr[10000];
};
 
int main () {
    int arr3[100000]; // STACK
    vector<int> arr4; // HEAP
    int* arr5 = new int[100000]; // HEAP
    int* arr6 = (int*) malloc(100000 * sizeof(int)); // HEAP
    static int arr7[100000]; // BSS
    DumbStruct struct; // STACK
    DumbStruct* struct2 = new DumbStruct(); // HEAP
    vector<DumbStruct> structarr; // HEAP
    int n;
    scanf("%d", &n);
    int arr8[n]; // STACK (assuming C99 -- this does not compile in C++)
}
```

# Structures:
## Notes:
* A structure is a user-defined data type in C/C++. A structure creates a data type that can be used to group items of possibly different types into a single type.
* Note: In C++, the struct keyword is optional before in declaration of a variable. In C, it is mandatory.
* What is designated Initialization in C99?

## Struct array:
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

## Struct Pointer:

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
   // We can access the members this way too: (*p2).x but the above is much handy.
   return 0; 
}
```

## [code](https://github.com/marzoukali/cs-notes/blob/dev/C/src/basics-c/structures-basics.c).

# Pointers:

## What is a pointer?

   A pointer is a variable whose value is the address of another variable, i.e., direct address of the memory location.

## Why we are using pointers:
  1. Cary another location address even if it's in a stack or heap.
  2. Accessing Heap.
  3. Accessing Hard disk (File Type pointer).
  4. Parameter passing.

## A simple declaration and usage:

```
#include <stdio.h>

int main () {

   int  var = 20;   /* actual variable declaration */
   int  *ip;        /* pointer variable declaration */

   ip = &var;  /* store address of var in pointer variable*/

   printf("Address of var variable: %x\n", &var  );

   /* address stored in pointer variable */
   printf("Address stored in ip variable: %x\n", ip );

   /* access the value using the pointer */
   printf("Value of *ip variable: %d\n", *ip );

   return 0;
}
```

Output:

```
Address of var variable: bffd8b3c
Address stored in ip variable: bffd8b3c
Value of *ip variable: 20
```
## NULL Pointers:

 It is always a good practice to assign a NULL value to a pointer variable in case you do not have an exact address to be assigned.

```
#include <stdio.h>

int main () {

   int  *ptr = NULL;

   printf("The value of ptr is : %x\n", ptr  );
 
   return 0;
}

```

Output:

```
The value of ptr is 0
```

## Allocating space in heap using malloc:

 The function malloc is used to allocate a certain amount of memory during the execution of a program. The malloc function will request a block of memory from the heap. If the request is granted, the operating system will reserve the requested amount of memory.

When the amount of memory is not needed anymore, you must return it to the operating system by calling the function free.

```
#include<stdio.h>

	int main()
	{
		int *ptr_one;

		ptr_one = (int *)malloc(sizeof(int));

		if (ptr_one == 0)
		{
			printf("ERROR: Out of memory\n");
			return 1;
		}

		*ptr_one = 25;
		printf("%d\n", *ptr_one);

		free(ptr_one);

		return 0;
	}
```
### Note: In C++ It's easy to just allocate space in heap using new keyword like that:
```
int *p;
p = new int[5];
```

And this is similar to the below in C:

```
int *p;
p = (int *)malloc(5*sizeof(int));
```

### Allocating a struct to the heap:

```
    struct Point{int x; int y;};

int main()
{
     struct Point *p;
     p = (struct Point *)malloc(sizeof(struct Point));
     p->x = 1;
     free(p);
     return 0;
}

```

# Functions:

## Call by value:
```
void swap1(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
    assert(a == 17);
    assert(b == 42);
    // they're swapped!
}

int x = 42;
int y = 17;
swap1(x, y);
assert(x == 42);
assert(y == 17);
// no, they're not swapped!
```
## Call by pointer (extra memory):

```
void swap2(int* a, int* b) {
    int temp = *a;
    *a = *b;
    *b = temp;
    assert(*a == 17);
    assert(*b == 42);
    // they're swapped!
}

int x = 42;
int y = 17;
swap2(&x, &y); // give the function pointers to our variables
assert(x == 17);
assert(y == 42);
// yes, they're swapped!
```

For swapping something like char* which is the first pointer to a string in c we need to swap the addresses:

```
void swapStrings(char** a, char** b){
    char *temp = *a;
    *a = *b;
    *b = temp;
    assert(strcmp(*a, "world") == 0);
    assert(strcmp(*b, "Hello") == 0);
}

char* x = "Hello";
char* y = "world";
swapStrings(&x, &y);
assert(strcmp(x, "world") == 0);
assert(strcmp(y, "Hello") == 0);
``` 
## Call by ref (no extra memory as it's an alias) (C++ only). 

## Passing Arrays to funcs:
### Notes:
* Passing array is always passing the address.
* working with arrays in c can be dynamic like int * or static like int arr[]
* Examples:

```

void print_array(int *arr, int length)
{
    int i;
    for(i=0; i<length; ++i)
    {
        printf("%d ", arr[i]);
    }
}

int* Generate_array(int length)
{
    int *arr = (int *)malloc(length*sizeof(int));

    int i;
    for(i=0; i<length; ++i)
    {
        arr[i] = i*2;
    }
    return (arr);
}

```
And the usage:

```
int* arr = Generate_array(5);
print_array(arr, 5);
free(arr);
```


# Important links:
* https://github.com/rby90/Project-Based-Tutorials-in-C

# Well designed projects:
* https://github.com/microsoft/lagscope