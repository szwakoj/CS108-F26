# Structures: Custom Types!

Have you run into the problem of wanting a variable to store multiple sets of values at once? Requiring each type to be isolated is a bit restricting and makes organizing sets of related values up to the programmer and their naming scheme. Structs offer a way of grouping multiple related variables of different types under a single name.

## What are Structs?

Structs, short for `struct` in C, are a user-defined data type that groups together multiple variables of different data types under a single name. The power of this comes in that it can store values of multiple data types in the same object, unlike arrays which need to have all of their elements be the same type, which led to situations like this:

```c
int student_ids[] = {1, 2, 3};
char* student_names[] = {"Jim", "Carlo", "Susan"};
float student_grades[] = {97.5, 68.9, 87.5};
```

Where each attribute of the student is stored in its own array and in order to get the values for "Carlo", we would need to get values of index 1 of each of the arrays like this:

```c
int current_student = 1;
printf("Information on %s\n", student_names[current_student]);
printf("Current grade: %f\n", student_grades[current_student]);
```

And removing/changing values is tedious in this format. This would get even worse if you started keeping track of the classes they are taking, advisor information, or grades for individual classes. This is the perfect place for a `struct` to be used.

## Defining Structs

Structs, like functions, need to be defined before using them. You use the `struct` keyword to begin defining the struct, followed by the name for the struct and a block of code defining the variables that will be stored in each struct:

```c
struct Student{
	int id;
	char name[50];
	float gpa;
};
```

Here, I am making a `Student` `struct` that contains an id, a name, and their current gpa.

The above is the basic way of defining a new struct. If defined like above, you would use it like so:

```c
#include <stdio.h>

struct Student{
	int id;
	char name[50];
	float gpa;
};

int main(void)
{
	struct Student first_student;

	return 0;
}
```

This however is slightly annoying to use since that `struct` keyword is needed every time you want to use a struct. An easier way to declare and use structs is to use the `typedef` keyword in order to define a new type that is called `Student`. `typedef` is a way of allowing one to create new data types so that you can use composite data types easier:

```c
#include <stdio.h>

typedef struct Student{
	int id;
	char name[50];
	float gpa;
} Student;

int main(void){
	Student first_student;

	return 0;
}
```

Declaring it like so is the best way that saves on some typing.

## Creating Structs

Now that our `struct` has been defined, we can use it to create variables and fill them with values for real use:

```c
#include <stdio.h>

typedef struct Student{
	int id;
	char name[50];
	float gpa;
} Student;

int main(void){
	Student first_student;

	return 0;
}
```

This will create an empty `Student` that contains uninitialized variables. In order to fill a struct, there are a few options.

The first is the traditional route, by setting each struct member individually:

```c
#include <stdio.h>
#include <string.h>

typedef struct Student{
	int id;
	char name[50];
	float gpa;
} Student;

int main(void){
	Student first_student;

	first_student.id = 0;
	// Use strcpy() for strings
	strcpy(first_student.name, "Jim");
	first_student.gpa = 97.5;
	
	return 0;
}
```

However, in modern C versions (C99 and later), we can fill the members when we create the variable:

```c
Student second_student = {
	.id = 1,
	.name = "Some Guy",
	.gpa = 86.4
};
```

You can also do it via positional information:

```c
Student third_student = {2, "Susan", 90.5};
```

## Accessing Members

You access members similarly to how you initialized them originally, they are essentially just variables so you can treat them as such:

```c
#include <stdio.h>
#include <string.h>

typedef struct Student{
	int id;
	char name[50];
	float gpa;
} Student;

int main(void){
	Student s1 = {0, "Jim", 97.5};

	printf("Student ID: %d\n", s1.id);
	printf("Student Name: %s\n", s1.name);
	printf("Student GPA: %f\n", s1.gpa);

	// can update them in the same way
	s1.gpa = 87.8;

	return 0;
}
```

### Pointers and Structs

You can create a `struct` pointer and use it in a similar way:

```c
Student s1 = {0, "Jim", 97.5};

Student* s_ptr = &s1;

// These are equivalent statements
printf("Student's Name: %s", (*s_ptr).name);
printf("Student's Name: %s", s_ptr->name);

s_ptr->gpa = 87.8;
```

In the above, I use a new operator, `->` all this does is de-reference the pointer and then access the member we want. It makes it easier when dealing with pointers to structs.

## Structs and Functions

### Passing by Value

Like everything in C, structures are passed by value by default, which means that if you pass a `struct` into a function it makes a copy of the values stored inside of it, without having access to the original structure itself:

```c
void print_student(Student s){
	printf("Student ID: %d\n", s.id);
	printf("Student Name: %s\n", s.name);
	printf("Student GPA: %f\n", s.gpa);
}

Student s1 = {0, "Jim", 97.5};

print_student(s1);
```

### Passing by Reference

So if you wanted the function to make changes to the struct object and to make them permanent, you would need to pass a struct pointer into the function:

```c
// This function will clear all of the student's information
void clear_student(Student* s){
	s->id = -1;
	s->name[0] = '\0';
	s->gpa = -1.0;
}
```

### Returning structs

If you don't want to deal with pointers or want a method of returning structs, this is a possibility as well. Below is an example of creating a new student and returning it:

```c
Student create_student(int id, char name[], float gpa){
	Student new_s;

	new_s.id = id;
	strcpy(new_s.name, name);
	new_s.gpa = gpa;

	return new_s;
}

// Usage
Student s = create_student(45, "Tom", 67.7);
```

You could also use this to grab user info to fill the new student:

```c
Student user_create_student(){
	Student new_s;

	scanf("%d", &new_s.id);
	scanf("%s", new_s.name);
	scanf("%f", &new_s.gpa);

	return new_s;
}

// Usage
Student s = user_create_student();
```

## Arrays of Structs

Like other data types we can store multiple of the same type inside an array. Arrays of structs are pretty much the same as arrays of any type, just that each entry can contain multiple variables under the same entry.

Below is a simple example where I set up each student individually, and then put them into an array manually:

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Student{
	int id;
	char name[50];
	float gpa;
} Student;

void print_student(Student s){
	printf("Student ID: %d\n", s.id);
	printf("Student Name: %s\n", s.name);
	printf("Student GPA: %f\n", s.gpa);
}

int main(void){
	Student class[3];

	class[0] = (Student){1001, "Kyle Johnson", 92.5};
	class[1] = (Student){1002, "Carmine Smith", 87.8};
	class[2] = (Student){1003, "Charlie Sinclair", 95.3};


	for(int i = 0; i < 3; i++){
		print_student(class[i]);
	}

	return 0;
}
```

You could also set up the main function like this in order to make it a little easier:

```c
int main(void){
	Student class[3] = {
		{1001, "Alice Johnson", 92.5},
		{1002, "Bob Smith", 87.8},
		{1003, "Carlos Rodriguez", 95.3}
	};

	for(int i = 0; i < 3; i++){
		print_student(class[i]);
	}

	return 0;
}
```

Here I am making a random student generator that will fill an array with random names and GPA numbers:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

typedef struct Student{
	int id;
	char name[50];
	float gpa;
} Student;

void print_student(Student s){
	printf("Student ID: %d\n", s.id);
	printf("Student Name: %s\n", s.name);
	printf("Student GPA: %f\n", s.gpa);
}

char* names[20] = {
    "Emma",      "Noah",      "Olivia",    "Liam",
    "Sophia",    "Jackson",   "Ava",       "Lucas",
    "Isabella",  "Ethan",     "Mia",       "Mason",
    "Charlotte", "James",     "Amelia",    "Benjamin",
    "Harper",    "Daniel",    "Evelyn",    "Alexander"
};

int main(void)
{
    // Seed randomness with current time
    srand(time(NULL));
    
    Student class[10];
    
    for(int i = 0; i < 10; i++){
        // generate random floating number between 0 and 100
        float rand_gpa = ((float)rand() / (float)RAND_MAX) * 100.0;
        // generate random int to index the names list (max 20 names)
        int rand_name = rand() % 20;
        
        
        // the array of empty Students has already been made
        // we just need to fill each entry with information
        class[i].id = i;
        strcpy(class[i].name, names[rand_name]);
        class[i].gpa = rand_gpa;
    }
    
    for(int i = 0; i < 10; i++){
        // print resulting class
        print_student(class[i]);
    }
    
    return 0;
}
```

While the above code may seem complex, it is building on everything we have built on.

## Nested Structs

Like everything that contains other things in C (conditionals, loops, functions, and arrays), we can have nested structs i.e. structs inside of structs. This is extremely useful for when you want to make more complex programs and need to store complex, multi-typed data in order to solve a problem.

Here I create a new Date struct to store calendar dates. I then use that to make a new member in the Student struct, that represents their birthday:

```c
#include <stdio.h>
#include <stdlib.h>

// Date struct
// contains everything needed for a date in time
typedef struct Date{
    int year;
    int month;
    int day;
} Date;

// I add the Date variable to store the DoB
typedef struct Student{
	int id;
	char name[50];
	float gpa;
	Date date_of_birth;
} Student;

// A new print date function
// Here I use month-day-year format
void print_date_mdy(Date d){
    printf("%d-%d-%d\n", d.month, d.day, d.year);
}

// I had to change my print_student() code
// because each student now has a date member that needs
// to be printed
void print_student(Student s){
	printf("Student ID: %d\n", s.id);
	printf("Student Name: %s\n", s.name);
	printf("Student GPA: %f\n", s.gpa);
	
	printf("Date of Birth: ");
	print_date_mdy(s.date_of_birth);
}

int main()
{
	// I added the dates of birth for each student within
	// the same set of curly brackets so each student has
	// one. This can be done with a loop like before
	Student class[3] = {
		{1, "Alice Johnson", 92.5, (Date){2000, 11, 8}},
		{2, "Bob Smith", 87.8, (Date){2001, 3, 13}},
		{3, "Carlos Rodriguez", 95.3, (Date){2003, 8, 25}}
	};

	for(int i = 0; i < 3; i++){
		print_student(class[i]);
	}

    return 0;
}
```