# Linked List Documentation

Michael Lafosse

s188037

Code Design and Data Structures

## I.1 Requirements Documentaion

1. **Description of Problem**

- **Name:** Binary Tree
- **Problem Statement:** 
- **Problem Specification:**

## I.2 Input Information

- **N/A**

## I.3 Output Information

- In bootstrap, there is a window that pops up displaying all of info the user need. This includes, the buttons to press, the nodes that the user inserts, and the values inside the nodes.

![images](https://mikesprograms.files.wordpress.com/2018/12/binary-tree-tree.png)

## I.4 User Interface Information

- The user's interaction with the application is with the buttons displayed. They can either insert, find, or remove a number of their choosing, as shown in the image for output information.

## II Design Documentation

1. **System Architecture Description:**


2. **Information About The Objects**

### Class Information

- **Name:** TreeNode
  - **Description:** This class is what makes up the nodes that are inside of the binary tree.
  - **Base Class:** N/A

### Class Attributes

- **Name:** m_value
  - **Description:** The number the user wants to insert, find, or remove.
  - **Type:** int
  - **Range of Acceptable Values:** Any integer value.
- **Name:** m_left
  - **Description:** Pointer for the parent node's left child.
  - **Type:** TreeNode*
  - **Range of Acceptable Values:** Any TreeNode.
- **Name:** m_right
  - **Description:** Pointer for the parent node's right child.
  - **Type:** TreeNode*
  - **Range of Acceptable Values:** Any TreeNode.

### Class Operations

- **Prototype:** TreeNode(int value)
  - **Description:** A constructor that makes up a node.
  - **Preconditions:** A value is inserted.
  - **Postconditions:** A node is created with the value inserted, and given its pointers.
  - **Visibility:** Public
- **Prototype:** ~TreeNode()
  - **Description:** A TreeNode destructor
  - **Preconditions:** N/A
  - **Postconditions:** N/A
  - **Visibility:** Public
- **Prototype:** bool hasLeft()
  - **Description:** returns true if the left child isn't set to nullptr.
  - **Preconditions:** A node exists.
  - **Postconditions:** True is returned if the parent has a left child.
  - **Visibility:** Public
  - - **Prototype:** bool hasRight()
  - **Description:** returns true if the right child isn't set to nullptr.
  - **Preconditions:** A node exists.
  - **Postconditions:** True is returned if the parent has a right child.
  - **Visibility:** Public
- **Prototype:** int getData()
  - **Description:** Returns the node's value.
  - **Preconditions:** A node exists.
  - **Postconditions:** The value or info of the node is returned.
  - **Visibility:** Public
- **Prototype:** TreeNode* getLeft()
  - **Description:** Returns the current node's left child.
  - **Preconditions:** A parent node and a left child exist.
  - **Postconditions:** The m_left pointer is returned.
  - **Visibility:** Public
- **Prototype:** TreeNode* getRight()
  - **Description:** Returns the current node's right child.
  - **Preconditions:** A parent node and a right child exist.
  - **Postconditions:** The m_right pointer is returned.
  - **Visibility:** Public
- **Prototype:** void setData(int value)
  - **Description:** This sets the value of the current node.
  - **Preconditions:** A node exists.
  - **Postconditions:** The node's data is set to the value in the argument.
  - **Visibility:** Public
- **Prototype:** void setLeft(TreeNode* node)
  - **Description:** This sets the value of the left child node
  - **Preconditions:** A parent and left child exist.
  - **Postconditions:** The left child's data is set to the value in the argument.
  - **Visibility:** Public
- **Prototype:** void setRight(TreeNode* node)
  - **Description:** This sets the value of the right child node
  - **Preconditions:** A parent and right child exist.
  - **Postconditions:** The right child's data is set to the value in the argument.
  - **Visibility:** Public
- **Prototype:** void draw(aie::Renderer2D*, int x, int y, aie::Font* g_systemFont, bool selected = false)
  - **Description:** This is what draws the circle for the node.
  - **Preconditions:** A value is inserted.
  - **Postconditions:** A circle is drawn to represent the node.
  - **Visibility:** Public

### Class Information

- **Name:** BinaryTree
  - **Description:** This class is where the functionality of the binary tree lies. It includes the insert, findNode, find, isEmpty, and remove functions.
  - **Base Class:** N/A

### Class Attributes

- **Name:** m_pRoot
  - **Description:** This is the root node of the binary tree.
  - **Type:** TreeNode*
  - **Range of Acceptable Values:** Any TreeNode.

### Class Operations

- **Prototype:** bool findNode(int a_nSearchValue, TreeNode** ppOutNode, TreeNode** ppOutParent)
  - **Description:** This finds the node with the search value, then helps later on in the remove function by having the pointers point to where they are needed.
  - **Preconditions:** A node exists.
  - **Postconditions:** Either returns true if the search value is the current node's value, or false if the search value doesn't exist in the binary tree.
  - **Visibility:** Private
- **Prototype:** void draw(aie::Renderer2D* renderer, TreeNode*, int x, int y, int horizontalSpacing, aie::Font* g_systemFont, TreeNode* selected = nullptr)
  - **Description:** This is what draws the lines, connecting each node.
  - **Preconditions:** Two nodes exist.
  - **Postconditions:** A line is drawn in between two nodes.
  - **Visibility:** Private
- **Prototype:** BinaryTree()
  - **Description:** A constructor that sets the root to nullptr.
  - **Preconditions:** N/A
  - **Postconditions:** The root is set to nullptr.
  - **Visibility:** Public
- **Prototype:** ~BinaryTree()
  - **Description:** A destuctor for the binary tree.
  - **Preconditions:** N/A
  - **Postconditions:** N/A
  - **Visibility:**Public
- **Prototype:** bool isEmpty() const
  - **Description:** This checks to see if the binary tree is empty.
  - **Preconditions:** N/A
  - **Postconditions:** If the root is nullptr, then it returns true, otherwise false is returned.
  - **Visibility:** Public
- **Prototype:** void insert(int a_nValue)
  - **Description:** This function inserts a new node into the binary tree
  - **Preconditions:** isEmpty() either returns true or false.
  - **Postconditions:** A node with the value in the argument is inserted.
  - **Visibility:** Public
- **Prototype:** void remove(int a_nValue)
  - **Description:** This function removes a node from the binary tree
  - **Preconditions:** A node exists.
  - **Postconditions:** Depending on if the node to be removed has a left child, a right child, both, or neither, the node is removed from the binary tree.
  - **Visibility:** Public
- **Prototype:** TreeNode* find(int a_nValue)
  - **Description:** This function searches the tree for the value inserted, and returns the node when found.
  - **Preconditions:** A node exists.
  - **Postconditions:** If the node to be found exists, it is returned, otherwise null is returned.
  - **Visibility:** Public
- **Prototype:** void draw(aie::Renderer2D* renderer, aie::Font* g_systemFont, TreeNode* selected = nullptr)
  - **Description:** This draws the root by calling on the other draw function.
  - **Preconditions:** A root exists.
  - **Postconditions:** The root is displayed.
  - **Visibility:** Public