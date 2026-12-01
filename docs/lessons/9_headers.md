
# Header Files: Personal Libraries

Ever wonder what those `.h` files are at the top of our programs that magically give us the ability to do things like print to the console? Or are you tired of copying and pasting your code? Maybe your main files are getting too long to deal with efficiently? This is where header files come in to help you organize larger projects.

## What are Header Files?

Header files are the `.h` files that we `#include` in the beginning of our programs, for example:

```c
#include <stdio.h> // Standard I/O Functions
#include <stdlib.h> // Standard Library Functions

int main(){
// Rest of program
```

These files gave us the capability to use pre-written functions, like `scanf()`, `printf()`, and the rest.

Header files are files that contain predefined function declarations, `#define`'s, structs, and constant variable definitions. By including them at the top of our programs, it allows us to use those functions by interfacing with another program/library.

You can include header files in two ways:

- `#include <filename.h>` - compiler searches for the file in the system's include folder
    - If you are on Windows, you can find your C include folder inside "C:\mingw64\x86_64-w64-mingw32\include"
- `#include "filename.h"` - compiler searches the current directory for the header file you are attempting to include

If you were to go to any of the standard header files that we have been using up until now, you will find that they contain only function declarations and do not contain the code that is run when those functions are called. This is because the header file is an interface between the current program and another pre-written `.c` file. Usually when we code in C, we split our code up into:

- Header Files (`.h`) - Containing declarations
- Source Files (`.c`) - Containing definitions/actual code

## Creating Header Files

For this lesson, we will be developing a header file that will house a set of functions for generating random numbers using `stdlib.h` and `rand()`. I will create a new file named `random.h` and fill it with the DECLARATIONS of the functions that the library will hold:

```c
// random.h - An easy to use random number library

// Will seed randomness with the input value, if 0 is given
// seed will be based on the time
void seed_rand(int seed);

// Will return a random integer between min and max
int rand_int(int min, int max);

// Will return a floating point number between 0 and 1
float rand_float();

// Will return a floating point number between min and max
float rand_float_range(float min, float max);

// Will randomly return either a 0 or 1
int rand_bool();
```

As you can see the `.h` file contains ONLY the function declarations. In order to use these functions we need to create a new file that will hold the definitions of the functions. This will be a source file named `random.c` and it will look like this:

```c
// random.c - The implementation of random.h functions

#include <stdlib.h>
#include <time.h>

// Will seed randomness with the input value, if 0 is given
// seed will be based on the time
void seed_rand(int seed)
{
	if(seed == 0){
		srand(time(NULL));
		return;
	}

	srand(seed);
}

// Will return a random integer between min and max
int rand_int(int min, int max)
{
	return (rand() % (max - min + 1)) + min;
}

// Will return a floating point number between 0 and 1
float rand_float()
{
	return (float)rand() / (float)RAND_MAX;
}

// Will return a floating point number between min and max
float rand_float_range(float min, float max)
{
	return (rand_float() * (max - min)) + min;
}

// Will randomly return either a 0 or 1
int rand_bool()
{
	return rand() % 2;
}
```

Here we actually define the function's code. The reason we have the two files in this way is because all source files (`.c`) need to be compiled to be run. In order to interface with these compiled programs, we use `.h` files that our program can use without needing to compile all of the functions each time we compile the main file.

## Using Header Files

Now that the header file and its associated source file have been created and written, we can now use the header file in another program. Create a new `.c` file named `main.c` in the same folder as both `random.h` and `random.c`. At the top we will include the new file we just created:

```c
// main.c - Program that runs the functions in random.h

#include <stdio.h>

#include "random.h"

int main(int argc, char const *argv[])
{
	printf("Seeding randomness!\n");
	seed_rand(0);

	printf("Random int between 15 and 37: %d\n", rand_int(15, 37));

	printf("Random float: %f\n", rand_float());

	printf("Random float between 50.0 and 100.0: %f\n", rand_float_range(50.0, 100.0));

	printf("Random bool: %d\n", rand_bool());

	return 0;
}
```

Now, if you tried to compile `main.c` like we normally have been doing, you will see an error:

```
$ gcc main.c
/usr/bin/ld: /tmp/ccCPxk0E.o: in function `main':
main.c:(.text+0x28): undefined reference to `seed_rand'
/usr/bin/ld: main.c:(.text+0x37): undefined reference to `rand_int'
/usr/bin/ld: main.c:(.text+0x57): undefined reference to `rand_float'
/usr/bin/ld: main.c:(.text+0x94): undefined reference to `rand_float_range'
/usr/bin/ld: main.c:(.text+0xc4): undefined reference to `rand_bool'
collect2: error: ld returned 1 exit status
```

This is because the compiler knows that there are functions in `random.h` but they have not been compiled yet, so the compiler doesn't know what code needs to be run.

There are two ways to do this, the correct way and an easy/lazy way:

- The Correct Way
    - The standard way to compile the header source files is to compile them first before the main program into "object files" ending in a `.o` and then link them to the main program when you compile it
    - `gcc -c random.c -o random.o`
        - This will compile random.c and name the binary file random.o
    - `gcc main.c random.o -o main_prog.exe`
        - This will compile main.c with random.o's compiled functions naming the final executable main_prog.exe
- The Easy/Lazy Way
    - The Lazy Way has you never creating `.o` files, instead you compile everything together in one go
    - `gcc main.c random.c -o main_prog.exe`

If you are not changing the header files much you should use the object file method since it allows you to compile it once and then use it at your leisure without needing to recompile it each time.

## Header Guards

If you look at any header files in the wild or in the compiler's folder, you will notice lines like this:

```c
#ifndef STDIO_H
#define STDIO_H

// Code

#endif
```

These are lines that the C pre-processor reads in order to make sure that the code that we are including in our code is only included once. For our `random.h` example, we make a small update to the code to ensure proper formatting and efficient compilation:

```c
// random.h - An easy to use random number library

#ifndef RANDOM_H
#define RANDOM_H

// Will seed randomness with the input value, if 0 is given
// seed will be based on the time
void seed_rand(int seed);

// Will return a random integer between min and max
int rand_int(int min, int max);

// Will return a floating point number between 0 and 1
float rand_float();

// Will return a floating point number between min and max
float rand_float_range(float min, float max);

// Will randomly return either a 0 or 1
int rand_bool();

#endif
```

## Basic Project Organization

Now that our programs can be split up between multiple files, organization schemes become more important. The standard way of formatting C projects is as follows:

```
project/
├── include/   # Public header files 
│   └── random.h 
├── src/       # Source files 
│   └── random.c 
└── main.c     # Main program
```

This would change the include statement in our main file to make sure the full path is specified:

```c
// main.c - Program that runs the functions in random.h

#include <stdio.h>

#include "include/random.h"

int main(int argc, char const *argv[])
{
...
```