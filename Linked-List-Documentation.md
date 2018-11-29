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



2. **Information About The Objects**

### Class Information

- **Name:** linkedListType
  - **Description:** This class is the "body" of the linked list, it is what makes up most of the linked list itself. It contains most of the functionality of the linked list.
  - **Base Class:** N/A

### Class Attributes

- **Name:** mCount
  - **Description:** A variable that's a counter for the number of nodes in a list.
  - **Type:** int
  - **Range of Acceptable Values:**Any integer value.
- **Name:** *First
  - **Description:** A pointer that is used to point at the first node in the list.
  - **Type:** nodeType(T)
  - **Range of Acceptable Values:** Any type.
- **Name:** *Last
  - **Description:** A pointer that is used to point to the last node in the list.
  - **Type:** nodeType(T)
  - **Range of Acceptable Values:** Any type.

### Class Operations

- **Prototype:** const linkedListType(T)& operator = (const linkedListType(T)&)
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
  - **Description:** Searches for the value put into the arguement list.
  - **Preconditions:** A list exists.
  - **Postconditions:** 
  - **Visibility:**