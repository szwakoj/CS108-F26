# File IO

Our programs have been increasing in their complexity at a steady pace, so much so that having a place to store persistent information that will remain consistent between runs of our program, would be useful. Files give us this ability since, up until this point, any information that we could use in our programs had to either be defined when we wrote the program or be input by the user manually. A simple text document can store weather information, video game level info, or anything that you may want store, read, add to, or change between runs. 

## The File Pointer

Files are interfaced mainly via a file pointer, which is a new data type. The `FILE` data type is information that is in the form of a file. This is different from out normal data types, in that information in a `FILE` can be formatted into anything (chars, ints, binary, hex, etc..) because a file can store any kind of information, it is how you read it that matters. It is much like how we deal with user input, when we read user input, it dictate how it will be read into the program using the format specifiers and scanf():

```c
// Reads arbitrary data from user and formats it into an int
int x;
scanf("%d", &x);

// fgets works similarly execpt it always expects a string
// interesting note here, we need to tell fgets where to get 
// the info from, here standard input (stdin) aka console
char input_buffer[100];
fgets(input_buffer, 100, stdin);
```

The nature of files also means we do not know how big the file is or what kind of info is stored on it. As such we primarily deal in pointers to files and not files directly as variables. This also has the added benefit of being able to pass the `FILE*` variable directly into functions.

In order to create a function pointer you use the `fopen()` function. The function works like so:

```c
FILE* fopen(char* file_name, char* mode);
```

- `char* file_name` - this is the name of the file, represented as a [[Strings|string]]. This can be given as a constant like `fopen("filename.txt", "r")` or like, `fopen(string, "r")`, where string is a char array or char pointer
- `char* mode` - this is the way that the program will open the file. It is usually a single character stored as a string. The basic modes are:
	- `"w"` - Write - Opens the file in write mode. If a file does not exist with the name provided, one will be created under the name. If a file does exist under the provided name, the contents of the file are cleared. The pointer cannot read information.
	- `"a"` - Append - Opens the the file in append mode. In append mode, all writes are added at the end of the file, if it exists. If the file does not exist, it will be created. The pointer cannot read information.
	- `"r"` - Read - Opens the file in read mode. The pointer can only read data from the file, starting from the very beginning of the file. 

Example use of creating a file named `test.txt`:

```c
#include <stdio.h>

int main(void){
	// Create a FILE pointer
	FILE* f_ptr;

	// Create test.txt and make f_ptr point to the start of it
	f_ptr = fopen("test.txt", "w");

	// Check to make sure file is opened, if not print error and return 1
	if(f_ptr == NULL){
		printf("ERROR: File not opened properly!\n");
		return 1;
	}

	// Close file
	fclose(f_ptr);

	return 0;
}
```

Now if you compile and run this, and then check the folder it is in, you will see a file names `test.txt`. If you open it, you will see it is empty.


!!! note "Checking NULL"
	In the above, after opening the file, I check to make sure the file is opened by making an if statement that sees if the file pointer is pointing to NULL, or nothing. If it is pointing to nothing, we print an error message for the user and then return in an error state.
	This is integral as it makes sure that the file exists now (if it didn't already), and that we are reading/writing to it properly. Without verifying it our code would crash un


### Closing the File

After we opened the file, you see I used the function `fclose()` on `f_ptr` to close the file. This is good practice and makes your programs safer from bugs, crashing, and hackers. The reason why we need to close the file after we are done with it is for a few reasons:

- Changes we make are saved correctly
	- By closing the pointer, we ensure that only the things we did to the file are finalized and cannot be changed by accident. 
- Sometimes files "remember" they are open
	- If a program uses a file and leaves it in an "opened" mode like read, you may run into problems attempting to open it in write mode.
	- Also, if another program tries to open the file you left open, unintended behavior can happen
- Hackers can exploit an opened file to expose all your other information on the computer
	- Because a we only deal in `FILE*` or file pointers, one could theoretically increment or decrement to read all of the information in the computer, not safe!
There are others, but this gets the idea of why its a bad idea to leave our file pointers open willy-nilly.  The analogy I hear most often is that you can think of it like a barn with expensive tools in it. When you are using the tools in the barn you leave it opened and unlocked so that you can have easy access while you work. But when you are done, you make sure that the door is closed and locked since you don't want them stolen. This is a little easier to understand and gets the idea across faster too.
## Creating Files

We already saw before that it is pretty easy to create files that do not exist. Simply by attempting to open a file with a name that does not already exist in either `"w"` or `"a"` mode, will create a file under that name.

Something to point out is that the file extension does not actually matter. File extensions are the series of characters that appear after the file name and after the `.`. For example, in the previous section I used the `.txt` file extension. This makes the file a "plain-text file". This will then easily be able to be opened by a simple text editor like Window's "Notepad", or even our "Sublime Text". However, the `.txt` doesn't do anything to the file itself, it only tells other software how to read the info on the file. 

For instance, if you recall back to the dumps of the binary and hexadecimal representations of the code and executables made by C. You will see that like everything else on the computer, our programs are really stored as 1's and 0's. The extensions `.c` and `.txt` don't do anything to the file contents. In fact if you renamed a `program.c` to a `program.txt` and opened it, you would see that there is no change in the text of the file. The only thing that would change is that you wouldn't be able to compile it via `gcc`. This is because it expects files that end in a `.c`. 

You can actually make files without any file extension, write and read into too and from the file as you wished inside of a C program, but if you tried to open it on Windows without a file extension, you have to pick what software can view it since it is unrecognized by default. 
## Writing to Files

Now that a file has been created let's write to it! Writing to a file is not hard, and you have been doing a flavor of it since the very beginning. You see, writing to a file is the exact same as writing to the console conceptually! 

Let's quickly jump into an example to see this in action:

```c
#include <stdio.h>

int main(void){
	// Create a FILE pointer
	FILE* f_ptr;

	// Create file.txt and make f_ptr point to the start of it
	f_ptr = fopen("file.txt", "w");

	if(f_ptr == NULL){
		printf("ERROR: File not opened properly!\n");
		return 1;
	}

	// Write "Hello File!" to the begining of the file
	fprintf(f_ptr, "Hello File!");

	// Close file
	fclose(f_ptr);

	return 0;
}
```

This will create a new file (if `file.txt` didn't already exist) and write "Hello File!" to the start of the file. As you can see it is exactly the same as using `printf()`. In fact, it works exactly like it, in that we can format outputs to the file the same way using format specifiers. In the code below I am writing some ints and floats to the file. Note that because I am using the same file name each time in write mode, the contents are cleared every time the file is opened:

```c
#include <stdio.h>

int main(void){
	// Make variables to print into the file
	int var1 = 1234567890;
	float var2 = 3.141519;

	// Create a FILE pointer
	FILE* f_ptr;

	// Create file.txt and make f_ptr point to the start of it
	f_ptr = fopen("file.txt", "w");

	if(f_ptr == NULL){
		printf("ERROR: File not opened properly!\n");
		return 1;
	}

	// Prints the var values to the file
	fprintf(f_ptr, "int: %d, int %f", var1, var2);
	
	// Close file
	fclose(f_ptr);

	return 0;
}
```

You can even print multiple lines using loops:

```c
#include <stdio.h>

int main(void){
	// Create a FILE pointer
	FILE* f_ptr;

	// Create file.txt and make f_ptr point to the start of it
	f_ptr = fopen("file.txt", "w");

	if(f_ptr == NULL){
		printf("ERROR: File not opened properly!\n");
		return 1;
	}

	// For loop to print 5 lines of Hello File! with the line
	// number printed before.
	for(int i = 0; i < 5; i++){
		fprintf(f_ptr, "%d Hello File!\n", i);
	}
	
	// Close file
	fclose(f_ptr);

	return 0;
}
```

### Appending to Files

Write mode is kind of harsh considering the fact that if `file.txt` exists, it clears its contents before writing to it. If you wanted to keep the file contents and simply add to the end of it, you would use append mode. Append mode comes in handy for things like adding information or log keeping since it automatically opens the file at the end of the file, respecting all original information. The below code will work in any of the following situations:

- If `file.txt` doesn't exist 
- If `file.txt` exists and is empty
- If `file.txt` exists and has content that is important

```c
#include <stdio.h>

int main(void){
	// Create a FILE pointer
	FILE* f_ptr;

	// Open/create file.txt and make f_ptr point to the end of it
	f_ptr = fopen("file.txt", "a");

	if(f_ptr == NULL){
		printf("ERROR: File not opened properly!\n");
		return 1;
	}

	// Write "Hello Existing File!\n" to the end if file.txt
	for(int i = 0; i < 5; i++){
		fprintf(f_ptr, "Hello Existing File!\n");
	}
	
	// Close file
	fclose(f_ptr);

	return 0;
}
```

## Reading From Files

Reading information from files, like writing, is similar to getting information from the user, except now the information comes from a file. In order to read a file, it must be opened in read mode using `"r"`. When the file pointer is made in read mode, it will automatically be at the beginning of the file, pointing to the first character. In this section we will be using a file that looks like this:

test_file.txt:

```
Hello World!
This is the second line :]
3 - The third line
10 20 30 40
```

Let's just dive into the code:

```c
#include <stdio.h>

int main(void){
	// Create a FILE pointer
	FILE* f_ptr;

	// Open/create file.txt and make f_ptr point to the end of it
	f_ptr = fopen("test_file.txt", "r");

	if(f_ptr == NULL){
		printf("ERROR: File not opened properly!\n");
		return 1;
	}

	// Create buffer to store the information on the file
	char buffer[1000];

	// Use fgets to get a string from the file
	fgets(buffer, 1000, f_ptr);

	// Print contents of buffer
	printf("%s", buffer);
	
	// Close file
	fclose(f_ptr);

	return 0;
}
```

Here we open the file in read mode (using `"r"`), check to make sure its open, make a string buffer object to be able to store the information, fill the buffer using fgets, and then print the buffers contents. If you run this program on the example `test_file.txt` you will see that it only prints the first line. You can use a loop to read all lines from the file, line-by-line by using while loop checking to see if the file is still pointing to valid information. This code will print everything out:

```c
#include <stdio.h>

int main(void){
	// Create a FILE pointer
	FILE* f_ptr;

	// Open/create file.txt and make f_ptr point to the end of it
	f_ptr = fopen("test_file.txt", "r");

	if(f_ptr == NULL){
		printf("ERROR: File not opened properly!\n");
		return 1;
	}

	// Create buffer to store the information on the file
	char buffer[1000];


	// Use fgets to get a string from the file until it returns false
	while(fgets(buffer, 1000, f_ptr)){
		// Print each new line
		printf("%s", buffer);
	}	
	
	// Close file
	fclose(f_ptr);

	return 0;
}
```