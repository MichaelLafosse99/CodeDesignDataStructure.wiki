# Bubble Sort Documentation

Michael Lafosse

s188037

Code Design and Data Structures

## I.1 Requirements Documentaion

1. **Description of Problem**

- **Name:** Bubble Sorting
- **Problem Statement:** Implement your own sorting algorithm to compare custom data types.
- **Problem Specification:** You are to make a sorting algorithm that compares custom data types and organizes them by your choosing.

## I.2 Input Information

- **N/A**

## I.3 Output Information

- **N/A**

## I.4 User Interface Information

- **N/A**

## II Design Documentation

1. **System Architecture Description:**

| Class Hero
|:------------
|Private:|
| - int mHealth
| Public:|
| + bool operator < (const Hero & otherhero)
| + Hero()
| + vHero lowestHealth(Hero hero[], int size)

1. **Information About The Objects**

### Class Information

- **Name:** Hero
  - **Description:** This class is what makes up a hero which is their health, and it compares multiple heros healths and organizes them from least to greatest.
  - **Base Class:** N/A

### Class Attributes

- **Name:** mHealth
  - **Description:** The health is the value that is being compared.
  - **Type:** Int
  - **Range of Acceptable Values:** Any Integer value.

### Class Operations

- **Prototype:** bool operator < (const Hero & otherhero)
  - **Description:** this overloaded lessthan operator is what compares two heros' healths.
  - **Preconditions:** An array of heros exist.
  - **Postconditions:** Returns true if one hero's health is less than the other hero's health.
  - **Visibility:** Public
- **Prototype:** Hero()
  - **Description:** This is a constructor to access mHeatlh.
  - **Preconditions:** N/A
  - **Postconditions:** N/A
  - **Visibility:** Public
- **Prototype:** Hero lowestHealth(Hero hero[], int size)
  - **Description:** Function to swap hero's values
  - **Preconditions:** Heros exist.
  - **Postconditions:** They are organized by health from least to greatest.
  - **Visibility:** Public

### III. Implementation Documentation

### Hero.h

```cpp
#pragma once
#include<cstdlib>
#include <time.h>

class Hero
{
public:
	bool operator < (const Hero & otherhero);
	Hero();
	Hero lowestHealth(Hero hero[], int size);
private:
	int mHealth;
};
//A constructor that assigns a random number for health to
//each hero.
Hero::Hero()
{
	mHealth = rand() % 11;
}

//This less than operator compairs all of the heros healths.
bool Hero::operator<(const Hero & otherhero)
{
	return this->mHealth < otherhero.mHealth;
}
//This function is what swaps all of the heros in
//order from least to greatest.
Hero Hero::lowestHealth(Hero hero[], int size)
{
	//A temporary hero
	Hero temp;

	
	for (int i = 0; i < size; i++)
	{
		for (int j = i+1; j < size; j++)
		{
			//if one hero's health is less than the other's,
			//continue
			if (hero[i] < hero[j])
			{
				continue;
			}
			//if the first hero's health is greater than the other's,
			//temp is assigned the value of the first hero's health.
			//The the first hero is set to the second hero's health.
			//Finally the second hero is set to the temp, basically
			//swapping the health's of each hero to keep them in order.
			else
			{
				temp = hero[i];
				hero[i] = hero[j];
				hero[j] = temp;
				
			}
		}
	}
	return hero[0];
}
```

### Source.cpp

```cpp
#include "Hero.h"

int main()
{
	srand(time(0));

	Hero hero[5];
	//Expected: five hero's should be set in order
	//from least to greatest, in terms of health, and
	// the lowest hero should be returned.
	hero->lowestHealth(hero, 5);
	//Result: The heros are put in the correct order,
	//and the hero with the lowest health is returned.
	return 0;
}
```