# Dynamic Array Documentation

Michael Lafosse

s188037

Code Design and Data Structures

## I.1 Requirements Documentaion

1. **Description of Problem**

- **Name:** Dynamic Array
- **Problem Statement:** You are to created a templated dynamic array
- **Problem Specification:** The dynamic array should inlcude a way to insert, delete, and initialize an array. Once the array becomes full, the dynamic array should have a way to increase in size.

## I.2 Input Information

- **N/A**

## I.3 Output Information

- The only thing that displays to the console is the values that are inside each index, before and after something is deleted.

![images](https://mikesprograms.files.wordpress.com/2018/12/dynamic-array1.png?w=450)
![images](https://mikesprograms.files.wordpress.com/2018/12/dynamic-array2.png?w=450)

## I.4 User Interface Information

- **N/A**

## II Design Documentation

1. **System Architecture Description:**

| Templated<Class Tem<t>> Class MyDArray
|:------------
|Private:|
| - Tem * Data
| - int fullArray
| - int usedArray
| Public:|
| + MyDArray()
| + void CreateArray(int initialSize)
| + void displayValue()
| + void Delete(Tem)
| + void Insert(Tem)

1. **Information About The Objects**

### Class Information

- **Name:** MyDArray
  - **Description:** This class is what makes and essentially is a dynamic array. It allocates new memory when the size gets full and it gives it a new size.
  - **Base Class:** N/A

### Class Attributes

- **Name:** Data
  - **Description:** This is the pointer that points to the first index in the array. It is basically the dynamic array.
  - **Type:** Tem*
  - **Range of Acceptable Values:** Any specified type
- **Name:** fullArray
  - **Description:** The total size of the array.
  - **Type:** Int
  - **Range of Acceptable Values:** Any integer value.
- **Name:** usedArray
  - **Description:** The number of indexes currently being used.
  - **Type:** Int
  - **Range of Acceptable Values:** Any integer value.

### Class Operations

- **Prototype:** MyDArray()
  - **Description:** A constructor for the class
  - **Preconditions:** N/A
  - **Postconditions:** N/A
  - **Visibility:** Public
- **Prototype:** void CreateArray(int initialSize)
  - **Description:** This is what initializes the pointer to make a new templated array of the said size, it also sets fullArray to the said size, and usedArray to zero.
  - **Preconditions:** An instance of MyDArray is created and calls on CreateArray().
  - **Postconditions:** Data allocates new memory for an array with the set size, fullArray is set to the size, and usedArray is set to zero.
  - **Visibility:** Public
- **Prototype:** void displayValue()
  - **Description:** This displays the values at each index to the console.
  - **Preconditions:** An array exists.
  - **Postconditions:** After the function is called, each value is printed out to the console.
  - **Visibility:** Public
- **Prototype:** void Delete(Tem)
  - **Description:** Removes the said value by coping every index's value except the one that is supposed to be deleted.
  - **Preconditions:** An array exists.
  - **Postconditions:** The value isn't included in the new "original" array.
  - **Visibility:** Public
- **Prototype:** void Insert(Tem)
  - **Description:** The said value is inserted by making a new array and copying the previous array, deleting it, then copying it back into the original array.
  - **Preconditions:** An array exists.
  - **Postconditions:** A value is inserted into the array.
  - **Visibility:** Public

### III. Implementation Documentation

### Dynamic.h

```cpp
#pragma once
#include <iostream>

template<class Tem>
class MyDArray
{
public:
	MyDArray();
	void CreateArray(int initialSize);
	void displayValue();
	void Delete(Tem);
	void Insert(Tem);
	
private:
	//This is what makes up the dynamic array, Data is the pointer
	//that points to the first index's address, fullArray is the
	//total size of the array, that changes once the array is full
	//and something tries to be inserted. Finaly, usedArray is the
	//number of currently used indexes.
	Tem * Data;
	int fullArray;
	int usedArray;
};

template<class Tem>
MyDArray<Tem>::MyDArray()
{

}

//This is what literally creates the array and sets the total or
//full size of the array when called from main.
template<class Tem>
 void MyDArray<Tem>::CreateArray(int initialSize)
{
	Data = new Tem[initialSize];
	fullArray = initialSize;
	usedArray = 0;
}
 
 //This is just a simple way to return the values at every index,
 //mainly for debugging.
 template<class Tem>
void MyDArray<Tem>::displayValue()
 {
	for (int i = 0; i < usedArray; i++)
	{
		std::cout << Data[i] << std::endl;
		std::cout << std::endl;
	}
 }

//The way this delete works is, you put in the number you want to
//delete, a new array is made, inside the for loop, while the data,
//with the index of i, is not equal to the number you are trying to
//delete, the new data's index increments and copies the data from
//the first array, then the usedArray number decrements, the first
//array is deleted and gets the values from the deleteArray.
template<class Tem>
void MyDArray<Tem>::Delete(Tem deletingValue)
{
	Tem *deleteArray = new Tem[fullArray];
	int current = 0;
	for (int i = 0; i < fullArray; i++)
	{
		if (Data[i] != deletingValue)
		{
			deleteArray[current++] = Data[i];
		}
	}
	usedArray--;
	delete Data;
	Data = deleteArray;
}

//This is to insert the values into the array and their, indexes.
//The way the following code works is that, if the array meets it's
//capacity, it doubles in size, then creates a new array of the doubled size,
//it then copies the data from the origninal arry, deletes the original,
//then a new "original" is made, and the data is copied back into it, and
//finally the value is actually inserted, otherwise if it isn't full, it
//just inserts the value.
template<class Tem>
void MyDArray<Tem>::Insert(Tem newValue)
{
	if (fullArray == usedArray)
	{
		fullArray *= 2;
		//new temperary array
		MyDArray<Tem> *newArray = new MyDArray<Tem>;
		newArray->CreateArray(fullArray);
		//the newArray calls on insert to insert
		//the data from the first array.
		for (int i = 0; i <= usedArray; i++)
		{
			newArray->Insert(Data[i]);
		}
		delete Data;
		//new "original" array
		Data = new Tem[fullArray];

		//data copied back into original
		for (int i = 0; i <= usedArray; i++)
		{
			Data[i] = newArray->Data[i];
		}
		delete newArray;
		//value to be inserted is inserted into array.
		Data[usedArray] = newValue;
		usedArray++;
	}
	else
	{
		Data[usedArray] = newValue;
		usedArray++;
	}
}
```

### DynamicArray.cpp

```cpp
#include "DynamicArray.h"

int main()
{
	MyDArray<int> test;
	//Expected: an array should be created with a
	//a size of 5.
	test.CreateArray(5);
	//Result: An array is made with a size of 5.

	//Expected: numbers 1-11 should be inserted and
	//displayed to the console after displayValue() is
	//called. The full size should also be set to 20.
	test.Insert(1);
	test.Insert(2);
	test.Insert(3);
	test.Insert(7);
	test.Insert(5);
	test.Insert(6);
	test.Insert(7);
	test.Insert(8);
	test.Insert(9);
	test.Insert(10);
	test.Insert(11);
	test.displayValue();
	//Result: Numbers 1-11 are displayed, and the size is set
	//to 20.
	system("cls");
	//Expected: the value 2 should be removed from the array,
	//and the usedArray size should be set to 10.
	test.Delete(2);
	test.displayValue();
	//Result: 2 is removed and the usedArray is set to 10.
	return 0;
}
```