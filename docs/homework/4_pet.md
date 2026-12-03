# Homework 4: Virtual Pet (Pointers, File I/O, and Structs)

## Due 12/17/26

## Description:

This homework is about pointers, file input/output, and structs. You will make a virtual pet game. Your program will load your pet's information and ASCII art from files, let you take care of your lil guy, and save its progress when you quit.

## How to Hand In

- Follow instructions to produce the following files:
```
/
└── CS108-HW4-Lastname/
    ├── virtual_pet.c
    ├── pet.txt
    └── art.txt
```

- With the files above in a folder, zip it and name it:
	- CS108-HW4-Lastname.zip
	- Replace "Lastname" with your last name
- Submit the zip file to Brightspace

## Section 1: Pet Files

### Choosing Your Pet

Select your pet's ASCII art from a website such as [ASCII Art Archive](https://www.asciiart.eu/animals). Copy it into `art.txt`. Choose art that is no more than 20 lines tall and 80 characters wide, and keep it appropriate for class.

### `pet.txt`

This file holds your pet's current information in this order:
```
Biscuit
art.txt
50 70 80 3
```

- Line 1: Pet name (one word, up to 20 characters)
- Line 2: Name of the art file (one word, up to 50 characters)
- Line 3: Fullness, happiness, energy, and age (integers)

Fullness, happiness, and energy range from 0 to 100. For all three, higher is better. A fullness of 100 means the pet is completely full.

## Section 2: The Pet Struct and Loading

Your program must store the pet in a struct:

```c
typedef struct Pet
{
    char name[21];
    char art_file[51];
    int fullness;
    int happiness;
    int energy;
    int age;
} Pet;
```

**Your program should:**

- Prompt the user for the name of the pet file (for example, `pet.txt`)
- Load the pet's information into the struct
- Close the pet file
- Open the art file named inside the pet file
- If either file cannot be opened, print `Error: Could not open file` and end the program

You may assume that files which open are formatted correctly. I will test your program with my own pet and art files, so do not hardcode any pet information.

**Grading criteria:** Does the program load any correctly formatted pet and art file? Does it handle a missing file?

## Section 3: Displaying Your Pet

After loading, and after every action, display:

1. The ASCII art, exactly as it appears in the file
2. The name, age, and all three stats
3. The pet's mood

Read the art file line by line with `fgets()`. The art stays the same no matter what the mood is.

### Moods

Check these in order and display only the first one that applies:

|Condition|Mood|
|---|---|
|Fullness below 30|Hungry|
|Energy below 30|Sleepy|
|Happiness below 30|Sad|
|None of the above|Happy|

**Grading criteria:** Does the art display correctly? Are the stats and mood accurate?

## Section 4: Taking Care of Your Pet

Display this menu and repeat until the user quits:
```
F - Feed
P - Play
S - Sleep
Q - Save and Quit
Enter F, P, S, or Q (uppercase only):
```

|Action|Fullness|Happiness|Energy|Age|
|---|---|---|---|---|
|Feed|+25|no change|-5|+1|
|Play|-10|+20|-15|+1|
|Sleep|-10|-5|+30|+1|

- Fullness, happiness, and energy must never go above 100 or below 0.
- Any other input prints `Invalid choice`, changes nothing, and shows the menu again.
- Use `fgets()` to read the user's input.

**Grading criteria:** Does each action change the correct stats? Do the stats stay between 0 and 100?

## Section 5: Saving

When the user chooses `Q`, write the pet's information back to the same pet file, using the format from Section 1. Then print a goodbye message and end the program.

Running the program again should continue where you left off.

**Grading criteria:** Is the file saved in the correct format, and can it be loaded again?

## Required Functions

Your program must include at least these functions (you may add more):

```c
int load_pet(char filename[], Pet* pet);
void save_pet(char filename[], Pet* pet);
void display_pet(Pet* pet);
void feed(Pet* pet);
void play(Pet* pet);
void sleep_pet(Pet* pet);
const char *get_mood(Pet* pet);
```

- `load_pet` returns 1 if the pet file was loaded and 0 if it could not be opened.
- `display_pet` opens and prints the art file, then the stats and mood.
- Inside functions that receive a `struct Pet *`, use `->` to access the struct.
- Do not use global variables for the pet.

## Example Run

Using the `pet.txt` shown in Section 1 (menu shortened here):

```
Enter the name of your pet file: pet.txt

     .-"""-.__     
    /      ' o'\
 ,-;  '.  :   _c
:_."\._ ) ::-"
       ""m "m

Name: Biscuit
Age: 3
Fullness: 50
Happiness: 70
Energy: 80
Mood: Happy

F - Feed
P - Play
S - Sleep
Q - Save and Quit

Enter F, P, S, or Q (uppercase only): F

     .-"""-.__     
    /      ' o'\
 ,-;  '.  :   _c
:_."\._ ) ::-"
       ""m "m

Name: Biscuit
Age: 4
Fullness: 75
Happiness: 70
Energy: 75
Mood: Happy

F - Feed
P - Play
S - Sleep
Q - Save and Quit

Enter F, P, S, or Q (uppercase only): Q
Biscuit has been saved. Goodbye!
```

## Test Your Program

|Situation|Expected|
|---|---|
|Fullness 90, then Feed|Fullness is 100|
|Energy 10, then Play|Energy is 0|
|Fullness 20 and energy 20|Mood is Hungry|
|Fullness 30, others above 30|Mood is Happy|
|Input `f` or `FEED`|Invalid choice|
|Pet file does not exist|Error: Could not open file|
|Save, quit, and reload|Same stats as before quitting|

## Grade Breakdown

|Component|Points|
|---|---|
|Section 1: Pet and art files|5|
|Section 2: Struct and loading|20|
|Section 3: Display and moods|20|
|Section 4: Menu and actions|25|
|Section 5: Saving|15|
|Required functions and pointer use|10|
|Correct file/folder naming & zip submission|5|
|**Total**|**100**|