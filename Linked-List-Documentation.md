# Linked List Documentation

Michael Lafosse

s188037

Code Design and Data Structures

## I.1 Requirements Documentation

1. **Description of Problem**

- **Name:** Linked List
- **Problem Statement:** You are tasked with creating a Linked List class, complete with Iterators.
- **Problem Specification:** The class must implement a Linked List and support the following methods
  - *pushfront(value)* - add a new value to the front of the list
  - *pushBack(value)* - add a new value to the end of the list
  - *insert(iterator, value)* - add a new value one-past the specified iterator location
  - *begin()* - return an iterator to the first element
  - *end()* - return an iterator to a null element
  - *first()* - return the first elements by value, assert if no elements
  - *last()* - return the last elements by value, asset if no elements
  - *count()* - return how many elements exists in the list
  - *erase(iterator)* - remove an element by its iterator
  - *remove(value)* - remove all elements with matching value
  - *popBack()* - remove the last element
  - *popFront()* - remove the first element
  - *empty()* - return a Boolean, true if the list is empty, false otherwise
  - *clear()* - remove all elements from the list

## I.2 Input Information

- **N/A**

## I.3 Output Information

- Displaying information wasn't necessary for creating a linked list, but I did to make it easier to visually see. What is displayed is the info for each node, it's also to show test cases for the linked list.

![images](https://mikesprograms.files.wordpress.com/2018/11/linked-list-output.jpg)

## I.4 User Interface Information

- **N/A**

## II Design Documentation

1. **System Architecture Description:**

| Templated<T<T>> Class linkedListType
|:-----------
|Protected:|
| # int mCount
| # nodeType<T<T>> *First
| # nodeType<T<T>> *Last
|Public:|
| + const linkedListType<T<T>>& operator = (const linkedListType<T>&)
| + void initializeList()
| + bool isEmptyList() const
| + void print() const
| + int length() const
| + void destroyList()
| + T front() const
| + T back() const
| + virtual bool search(const T&) const = 0
| + virtual void insertFirst(const T&) = 0
| + virtual void insertLast(const T&) = 0
| + virtual void deleteNode(const T&) = 0
| + linkedListIterator<T<T>> begin()
| + linkedListIterator<T<T>> end()
| + linkedListType()
| + linkedListType(const linkedListType<T<T>>&)
| + ~linkedListType()
|Private:|
| - void copyList(const linkedListType<T<T>>&)

| Templated<T<T>> Class unorderedLinkedList : public linkedListType<T>
|:-----------
|Public:|
| + bool search(const T&) const override
| + void insertFirst(const T&) override
| + void insertLast(const T&) override
| + void deleteNode(const T&) override

| Templated<T<T>> Struct nodeType
|:-----------
|Public:|
| + T info
| + nodeType* next

| Templated<T<T>> Class linkedListIterator
|:-----------
|Private:|
| - nodeType<T> *current
|Public:|
| + linkedListIterator()
| + linkedListIterator(nodeType<T<T>>* ptr)
| + T operator*()
| + linkedListIterator<T> operator++()
| + bool operator==(const linkedListIterator<T<T>>&) const
| + bool operator!=(const linkedListIterator<T<T>>&) const

1. **Information About The Objects**

### Class Information

- **Name:** linkedListType<T<T>>
  - **Description:** This class is the "body" of the linked list, it is what makes up most of the linked list itself. It contains most of the functionality of the linked list.
  - **Base Class:** N/A

### Class Attributes

- **Name:** mCount
  - **Description:** A variable that's a counter for the number of nodes in a list.
  - **Type:** int
  - **Range of Acceptable Values:**Any integer value.
- **Name:** First
  - **Description:** A pointer that is used to point at the first node in the list.
  - **Type:** nodeType<T<T>>*
  - **Range of Acceptable Values:** Any nodeType<T<T>>.
- **Name:** Last
  - **Description:** A pointer that is used to point to the last node in the list.
  - **Type:** nodeType<T<T>>*
  - **Range of Acceptable Values:** Any nodeType<T<T>>.

### Class Operations

- **Prototype:** const linkedListType<T<T>>& operator = (const linkedListType<T<T>>&)
  - **Description:** Operator that allows one list to copy another.
  - **Preconditions:** Two lists exist.
  - **Postconditions:** copyList() is called.
  - **Visibility:** Public
- **Prototype:** void initializeList()
  - **Description:** This can be used to reset a list. Sets mCount to 0 and sets both the first and last pointers to nullptr.
  - **Preconditions:** A list exists.
  - **Postconditions:** First and Last pointers are set to nullptr, mCount is 0.
  - **Visibility:** Public
- **Prototype:** bool isEmptyList() const
  - **Description:** Checks to see if First is set to nullptr, if so it returns true.
  - **Preconditions:** A list exists.
  - **Postconditions:** Either returns true or false.
  - **Visibility:** Public
- **Prototype:** void print() const
  - **Description:** Prints all of the node's info in the list.
  - **Preconditions:** A list and a node exists.
  - **Postconditions:** The node's info is displayed to the console.
  - **Visibility:** Public
- **Prototype:** int length() const
  - **Description:** returns mCount
  - **Preconditions:** A list exists.
  - **Postconditions:** mCount is returned.
  - **Visibility:** Public
- **Prototype:** void destroyList()
  - **Description:** completely destroys a list.
  - **Preconditions:** A list exists.
  - **Postconditions:** Every node in the list is deleted, and the list is reset.
  - **Visibility:** Public
- **Prototype:** T front() const
  - **Description:** Returns the first node;s info.
  - **Preconditions:** A list exists.
  - **Postconditions:** If there is a node, the node's info is returned.
  - **Visibility:** Public
- **Prototype:** T back() const
  - **Description:** Returns the last node's info.
  - **Preconditions:** A list exists.
  - **Postconditions:** If there is a node, the node's info is returned.
  - **Visibility:** Public
- **Prototype:** virtual bool search(const T&) const = 0
  - **Description:** Searches for the value put into the argument list.
  - **Preconditions:** N/A
  - **Postconditions:** N/A
  - **Visibility:** Public
- **Prototype:** virtual void insertFirst(const T&) = 0
  - **Description:** This inserts a new node as first.
  - **Preconditions:** N/A
  - **Postconditions:** N/A
  - **Visibility:** Public
- **Prototype:** virtual void insertLast(const T&) = 0
  - **Description:** Inserts a new node as last.
  - **Preconditions:** A list exists.
  - **Postconditions:** Either a new node is set to first and last, or a new node is set to just last.
  - **Visibility:** Public
- **Prototype:** virtual void deleteNode(const T&) = 0
  - **Description:** Deletes a node out of the list.
  - **Preconditions:** N/A
  - **Postconditions:** N/A
  - **Visibility:** Public
- **Prototype:** linkedListIterator<T<T>> begin()
  - **Description:** Returns the first pointer.
  - **Preconditions:** A list and a node exists.
  - **Postconditions:** The first pointer is returned, showing its info, or if it's set to null.
  - **Visibility:** Public
- **Prototype:** linkedListType<T<T>>::end()
  - **Description:** Returns nullptr.
  - **Preconditions:** A list exists.
  - **Postconditions:** Nullptr is returned.
  - **Visibility:** Public.
- **Prototype:** linkedListType()
  - **Description:** A constructor that calls on initializeList().
  - **Preconditions:**A list exists.
  - **Postconditions:** A list is initialized.
  - **Visibility:** Public
- **Prototype:** linkedListType(const linkedListType<T<T>>&)
  - **Description:** This basically copies all of the info from one list into another.
  - **Preconditions:** Two lists exist.
  - **Postconditions:** One list has the same info as another list.
  - **Visibility:** Public
- **Prototype:** ~linkedListType()
  - **Description:** A destructor that calls on destroyList().
  - **Preconditions:** A list exists.
  - **Postconditions:** A list is destroyed.
  - **Visibility:** Public
- **Prototype:** copyList(const linkedListType<T<T>>& list)
  - **Description:** A list copies the info from another list, and the previous list is destroyed.
  - **Preconditions:** Two lists exist.
  - **Postconditions:** The list copying another list is destroyed, and is given new nodes with the info from the other list.
  - **Visibility:** Private

### Class Information

- **Name:** linkedListIterator<T<T>>
  - **Description:** An iterator for linked list.
  - **Base Class:** N/A

### Class Attributes

- **Name:** current
  - **Description:** A pointer that points to the current node in a linked list.
  - **Type:** nodeType<T<T>>*
  - **Range of Acceptable Values:** Any nodeType<T<T>>.

### Class Operations

- **Prototype:** linkedListIterator()
  - **Description:** A constructor that sets current to nullptr.
  - **Preconditions:** N/A
  - **Postconditions:** Current is set to nullptr.
  - **Visibility:** Public
- **Prototype:** linkedListIterator(nodeType<T<T>>* ptr)
  - **Description:** A constructor that sets current to a nodeType pointer.
  - **Preconditions:** A list exists.
  - **Postconditions:** Current is set to the pointer in the argument list.
  - **Visibility:** Public
- **Prototype:** T operator*()
  - **Description:** This is a dereference operator.
  - **Preconditions:** N/A
  - **Postconditions:** Current's info is returned.
  - **Visibility:** Public
- **Prototype:** linkedListIterator<T<T>> operator++()
  - **Description:** This is a increment operator.
  - **Preconditions:** N/A
  - **Postconditions:** Current is set to currents next(the next node in the list).
  - **Visibility:** Public
- **Prototype:** bool operator==(const linkedListIterator<T<T>>&) const
  - **Description:** This is a equality operator.
  - **Preconditions:** N/A
  - **Postconditions:** Returns true if one list's current is the same as another list's current.
  - **Visibility:** Public
- **Prototype:** bool operator!=(const linkedListIterator<T>&) const
  - **Description:** This is a inequality operator.
  - **Preconditions:** N/A
  - **Postconditions:** Returns true if one list's current is not the same as another list's current.
  - **Visibility:** Public

### Class Information

- **Name:** unorderedLinkedList<T<T>>
  - **Description:** This class contains the overrided functions insert first and last, search, and deleteNode.
  - **Base Class:** linkedListType<T<T>>

### Class Operations

- **Prototype:** bool search(const T&) const override
  - **Description:** Searches for the value put into the argument list.
  - **Preconditions:** A list exists.
  - **Postconditions:** True is returned when the info has been found.
  - **Visibility:** Public
  - - **Prototype:** void insertFirst(const T&) override
  - **Description:** This inserts a new node as first.
  - **Preconditions:** A list exists.
  - **Postconditions:** Either a new node is set to first and last, or a new node is set to just first.
  - **Visibility:** Public
- **Prototype:** void insertLast(const T&) override
  - **Description:** Inserts a new node as last.
  - **Preconditions:** A list exists.
  - **Postconditions:** Either a new node is set to first and last, or a new node is set to just last.
  - **Visibility:** Public
  - - **Prototype:** void deleteNode(const T&) override
  - **Description:** Deletes a node out of the list.
  - **Preconditions:** A list and node(s) exists.
  - **Postconditions:** A node is removed and depending on the node, first and last pointers are moved.
  - **Visibility:** Public

### Class Information

- **Name:** nodeType<T<T>>
  - **Description:** Nodes that hold info, that are inside the linked list.
  - **Base Class:** N/A

### Class Attributes

- **Name:** info
  - **Description:** This is what holds the data inside the node(such as integer values).
  - **Type:** T (Type T)
  - **Range of Acceptable Values:** Any nodeType<T<T>>
- **Name:** next
  - **Description:** This is a pointer to a node.
  - **Type:** nodeType*
  - **Range of Acceptable Values:** Any nodeType<T<T>>

## III. Implementation Documentation

### List.h

```cpp
#pragma once
#include "iterator.h"
#include "nodeType.h"

template<typename T>
class  linkedListType
{
protected:
	int mCount;
	nodeType<T> *First;
	nodeType<T> *Last;
public:
	const linkedListType<T>& operator = (const linkedListType<T>&);
	void initializeList();
	bool isEmptyList() const;
	void print() const;
	int length() const;
	void destroyList();
	T front() const;
	T back() const;
	virtual bool search(const T&) const = 0;
	virtual void insertFirst(const T&) = 0;
	virtual void insertLast(const T&) = 0;
	virtual void deleteNode(const T&) = 0;
	linkedListIterator<T> begin();
	linkedListIterator<T> end();
	linkedListType();
	linkedListType(const linkedListType<T>&);
	~linkedListType();

private:
	void copyList(const linkedListType<T>&);
};


template<typename T>
const linkedListType<T>& linkedListType<T>::operator=(const linkedListType<T>& list)
{

	//this operator is what allows access to
	//the copy list fucntion

	this->copyList(list);
	return *this;
}

template<typename T>
void linkedListType<T>::initializeList()
{

	//this sets count to 0 and both the
	//first and last pointers to nullptr.

	mCount = 0;
	First = nullptr;
	Last = nullptr;
}

template<typename T>
bool linkedListType<T>::isEmptyList() const
{
	return (First == nullptr);
}

template<typename T>
void linkedListType<T>::print() const
{

	//Prints out all of the (current) nodes in a list

	nodeType<T> *iter;
	iter = this->First;
	for (int i = 0; i < mCount; i++)
	{
		std::cout << iter->info << std::endl;
		iter = iter->next;
	}
}

template<typename T>
int linkedListType<T>::length() const
{
	return mCount;
}

template<typename T>
void linkedListType<T>::destroyList()
{

	//This completely destroys all of the nodes in a list,
	//deleting each node and decrementing count
	//after each deletion.

	nodeType<T> * iter;
	
	while(mCount != 0)
	{
		iter = this->First;
		if (mCount == 1)
		{
			delete First;
			initializeList();
			return;
		}
		else
		{
			First = First->next;
			delete iter;
			mCount--;
		}
	}
}

template<typename T>
T linkedListType<T>::front() const
{
	return First->info;
}

template<typename T>
T linkedListType<T>::back() const
{
	return Last->info;
}

//Returns the first pointer
template<typename T>
linkedListIterator<T> linkedListType<T>::begin()
{
	return linkedListIterator<T>(First);
}

//Returns the iterator that points to nullptr
template<typename T>
linkedListIterator<T> linkedListType<T>::end()
{
	return linkedListIterator<T>(nullptr);
}

//A constructor that initializes a list.
template<typename T>
linkedListType<T>::linkedListType()
{
	initializeList();
}

template<typename T>
linkedListType<T>::linkedListType(const linkedListType<T>& list)
{

	//similar to copy, except the list isn't destroyed
	//this "initializes" a new list to have the same nodes
	//as the list in the parameter.

	this->First = new nodeType<T>;
	nodeType<T>* listOne = (list.First);
	nodeType<T>* listTwo = (this->First);

	for (int i = 0; i < list.mCount; i++)
	{
		listTwo->info = listOne->info;
		if (i < list.mCount -1)
		{
			listTwo->next = new nodeType<T>;
			mCount++;
			listTwo = listTwo->next;
			listOne = listOne->next;
		}
	}
	Last = listTwo;
	listTwo->next = nullptr;
	mCount++;
}

template<typename T>
linkedListType<T>::~linkedListType()
{
	destroyList();
}

template<typename T>
void linkedListType<T>::copyList(const linkedListType<T>& list)
{
	
	//This destroys the current list calling on the copy
	//(three = one, three is deleted), nodes from the list
	//being copied are inserted last into the new list,
	//and once completed the list is then able to be 
	//printed out to visually see the "list".

	this->destroyList();
	nodeType<T>* listOne = (list.First);

	for (int i = 0; i < list.mCount; i++)
	{
		this->insertLast(listOne->info);
		listOne = listOne->next;
	}
}
```

### iterator.h

```cpp
#pragma once
#include "nodeType.h"

template <typename T>
class linkedListIterator
{
private:
	nodeType<T> *current;

public:
	linkedListIterator();
	linkedListIterator(nodeType<T>* ptr);
	T operator*();
	linkedListIterator<T> operator++();
	bool operator==(const linkedListIterator<T>&) const;
	bool operator!=(const linkedListIterator<T>&) const;
};

template<typename T>
linkedListIterator<T>::linkedListIterator()
{
	current = nullptr;
}

template<typename T>
linkedListIterator<T>::linkedListIterator(nodeType<T>* ptr)
{
	this->current = ptr;
}

template<typename T>
T linkedListIterator<T>::operator*()
{
	return current->info;
}

template<typename T>
linkedListIterator<T> linkedListIterator<T>::operator++()
{
	current = current->next;
	return *this;
}

template<typename T>
bool linkedListIterator<T>::operator==(const linkedListIterator<T>& other) const
{
	return this->current == other.current;
}

template<typename T>
bool linkedListIterator<T>::operator!=(const linkedListIterator<T>& other) const
{
	return this->current != other.current;
}
```

### UnorderedLinkedList.h

```cpp
#pragma once
#include "list.h"
template <typename T>
class unorderedLinkedList : public linkedListType<T>
{
public:
	bool search(const T&) const override;
	void insertFirst(const T&) override;
	void insertLast(const T&) override;
	void deleteNode(const T&) override;
};
//"This->" is needed because unorderedLinkedList is inherenting from linkedListType<T>
template<typename T>
bool unorderedLinkedList<T>::search(const T & object) const
{
	//this uses first and currentnode pointers to iterate
	//through the list to find the node that is being searched

	nodeType<T> *currentNode;
	currentNode = this->First;
	for (int i = 0; i < this->mCount; i++)
	{
		if (currentNode->info == object)
		{
			return true;
		}
		if (currentNode->info != object)
		{
			currentNode = currentNode->next;
		}
	}
}

template<typename T>
void unorderedLinkedList<T>::insertFirst(const T & object)
{
	//If list is empty 
		//first and last point to the new node
		//increment count
	//else
		//new node's next is set to first
		//first points to new node
		//increment count

	nodeType<T> *test = new nodeType<T>;
	test->info = object;

	if (this->isEmptyList())
	{
		this->First = test;
		this->Last = test;
		test->next = nullptr;
		this->mCount++;
	}
	else
	{
		test->next = this->First;
		this->First = test;

		this->mCount++;
	}
}

template<typename T>
void unorderedLinkedList<T>::insertLast(const T & object)
{
	//If list is empty 
		//first and last point to the new node
		//increment count
	//else
		//last next is set to new node
		//last points to new node
		//test next points to nullptr
		//increment count

	nodeType<T> *test = new nodeType<T>;
	test->info = object;
	
	if (this->isEmptyList())
	{
		this->First = test;
		this->Last = test;
		this->mCount++;
	}
	else
	{
		this->Last->next = test;
		this->Last = test;
		test->next = nullptr;
		this->mCount++;
	}
}

template<typename T>
void unorderedLinkedList<T>::deleteNode(const T & object)
{

	//using two pointers, you can delete a node and have
	//the previous node point to the one after the deleted node,
	//completely erasing the node selected to be deleted.

	//the if statements are incase the node to be deleted is the first node,
	//the last node, or if the node is in the "middle" of the list.

	nodeType<T> *dptr;
	nodeType<T> *trailptr;
	//First if only one node in list
	if (this->mCount == 1)
	{
		delete this->First;
		this->initializeList();
		return;
	}
	dptr = this->First;
	trailptr = this->First;
	for (int i = 0; i < this->mCount; i++)
	{
		//If the deleting node is the first one
		if (dptr->info == object)
		{
			this->First = this->First->next;
			delete dptr;
			this->mCount--;
			return;
		}
		if (dptr->info != object)
		{
			dptr = dptr->next;
			//if it's the last one
			if (dptr == this->Last)
			{
				this->Last = trailptr;
				trailptr->next = nullptr;
				delete dptr;
				this->mCount--;
				return;
			}
			//inbetween first and last
			if (dptr->info == object)
			{
				trailptr->next = dptr->next;
				delete dptr;
				this->mCount--;
				return;
			}
			trailptr = trailptr->next;
		}
	}
}
```

### nodeType.h

```cpp
#pragma once
//This is what makes up a node:
//info is the object or value, and
//the "next" pointer is the pointer
// that points to the next node, or if
// it's the last node, it points to the
//nullptr.

template<typename T>
struct nodeType
{
	T info;
	nodeType* next;
};
```

### main.cpp

```cpp
#include <iostream>
#include "list.h"
#include "iterator.h"
#include "nodeType.h"
#include "UnorderedLinkedList.h"

int main()
{

	//The test cases below show proof that the following work:

	//Creating new nodes and giving them info
	//Having those nodes point to another and then finally nullptr
	//Iterating through the nodes
	//initializeList()
	//insertFirst() and insertLast()
	//deleteNode()
	//search()
	//Using a constructor with an argument list to assign a
	//new list nodes of a previous list
	//begin() and end()
	//print() and length()
	//front() and back()
	//Using the = operator to access copylist() and have a list
	//copy the same nodes as another list

	//Test Cases:

	//Iterating Nodes:
	
	//Expected: A new node type is made
	//Result: node1 is created
	nodeType<int> node1;
	//Expected: A new node type is made
	//Result: node2 is created
	nodeType<int> node2;
	//Expected: A new node type is made
	//Result: node3 is created
	nodeType<int> node3;
	//Expected: A new node type is made
	//Result: node4 is created
	nodeType<int> node4;
	//Expected: node1's info is assigned 2
	//Result: node1's info is assigned 2
	node1.info = 2;
	//Expected: node2's info is assigned 5
	//Result: node2's info is assigned 5
	node2.info = 5;
	//Expected: node3's info is assigned 9
	//Result: node3's info is assigned 9
	node3.info = 9;
	//Expected: node4's info is assigned 1
	//Result: node4's info is assigned 1
	node4.info = 1;
	//Expected: node1's next should be node2
	//Result: node1's next is node2
	node1.next = &node2;
	//Expected: node2's next should be node3
	//Result: node2's next is node3
	node2.next = &node3;
	//Expected: node3's next should be node4
	//Result: node3's next is node4
	node3.next = &node4;
	//Expected: node4's next should be nullptr
	//Result: node4's next is nullptr
	node4.next = nullptr;


	//Expected:
	//The iter should iterate through the node,
	//assigning their values to the iter.
	//Result:
	//iter = 2, iter++, iter = 5...
	linkedListIterator<int> iter(&node1);
	for (int i = 0; i < 4; i++)
	{
		++iter;
	}

	//List One:
	
	//Expected: Create a new list called one
	//Result: The list one is created
	unorderedLinkedList<int> one;
	//Expected: The First and Last pointers should point to nullptr
	//Result: First and Last point to NULL
	one.initializeList();
	//Expected: First should point to a new node with the info of 3
	//Result: First points to a new nod with the info of 3
	one.insertFirst(3);
	//Expected: Last should point to a new node with the info of 5
	//Result: The new node with the info of 5 is now the Last node
	one.insertLast(5);
	//Expected: First should point to a new node with the info of 1
	//Result: The new node with the info of 1 is now the First node
	one.insertFirst(1);
	//Expected: Last should point to a new node with the info of 3
	//Result: The new node with the info of 4 is now the Last node
	one.insertLast(4);
	//Expected: the nodes in the list should print out to the console
	//Result: the console prints out the nodes in the list
	std::cout << "This is list one's nodes before deleting 5: " << std::endl;
	one.print();
	std::cout << std::endl;
	//Expected: The node containing 5, should be
	//deleted out of the list
	//Result: 5 is deleted, leaving 3 to point to 4.
	one.deleteNode(5);
	//Expected: the search function should search for
	//the value 4, and return true when found.
	//Result: search returns true
	one.search(4);
	//Expected: the nodes in the list should print out to the console
	//Result: the console prints out the nodes in the list
	std::cout << "This is list one's nodes after deleting 5: " << std::endl;
	one.print();
	std::cout << std::endl;

	//List Two:

	//Expected: List two should have the same nodes as list one
	//when created
	//Result: List two has the same nodes as list one
	unorderedLinkedList<int> two(one);
	//Expected: Should return the iterator that points to
	//the first node
	//Result: begin returns the interator that points to
	//the first node
	two.begin();
	//Expected: Should return the iterator that points to nullptr
	//Result: end returns the iterator that points to nullptr
	two.end();
	//Expected: the nodes in the list should print out to the console
	//Result: the console prints out the nodes in the list
	std::cout << "This is list two's nodes: " << std::endl;
	two.print();
	std::cout << std::endl;
	//Expected: length should return the number of nodes that are
	//in the list
	//Result: length returns mCount with the value of 3,
	//which is the correct number of nodes there are in the list
	two.length();

	//List Three:

	//Expected: Create a new list called three
	//Result: The list three is created
	unorderedLinkedList<int> three;
	//Expected: First should point to a new node with the info of 9
	//Result: First points to a new nod with the info of 9 
	three.insertFirst(8);
	//Expected: Last should point to a new node with the info of 9
	//Result: The new node with the info of 9 is now the Last node
	three.insertLast(9);
	//Expected: First should point to a new node with the info of 1
	//Result: The new node with the info of 1 is now the First node
	three.insertFirst(1);
	//Expected: The first node's info should be returned
	//Result: 1, which is the info of the first node, is returned
	three.front();
	//Expected: The last node's info should be returned
	//Result: 9, which is the info of the last node, is returned
	three.back();
	//Expected: the nodes in the list should print out to the console
	//Result: the console prints out the nodes in the list
	std::cout << "This is list three's nodes before copy: " << std::endl;
	three.print();
	std::cout << std::endl;
	//Expected: This should delete list three,
	//copy list one and replace the nodes in
	//list three, with the ones from list one
	//Result: list three's nodes are replaced with the nodes
	//from list one, and the original list three is deleted.
	three = one;
	//Expected: the nodes in the list should print out to the console
	//Result: the console prints out the nodes in the list
	std::cout << "This is list three's nodes after copy: " << std::endl;
	three.print();
	//Expected: all of the nodes should be deleted from the list
	//Result: count is set to 0 and first and last point at null
	three.destroyList();
	system("pause");
}
```