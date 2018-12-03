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


| TreeNode
|:-----------
|Private:|
| - int m_value
| - TreeNode* m_left
| - TreeNode* m_right
|Public:|
| + TreeNode(int value)
| + ~TreeNode()
| + bool hasLeft()
| + bool hasRight()
| + int getData()
| + TreeNode* getLeft()
| + TreeNode* getRight()
| + void setData(int value)
| + void setLeft(TreeNode* node)
| + void setRight(TreeNode* node)
| + void draw(aie::Renderer2D*, int x, int y, aie::Font* g_systemFont, bool selected = false)

| BinaryTree
|:------------
|Private:|
| - bool findNode(int a_nSearchValue, TreeNode** ppOutNode, TreeNode** ppOutParent)
| - void draw(aie::Renderer2D* renderer, TreeNode*, int x, int y, int horizontalSpacing, aie::Font* g_systemFont, TreeNode* selected = nullptr)
| - TreeNode* m_pRoot
| Public:|
| + BinaryTree()
| + ~BinaryTree()
| + bool isEmpty() const
| + void insert(int a_nValue)
| + void remove(int a_nValue)
| + TreeNode* find(int a_nValue)
| + void draw(aie::Renderer2D* renderer, aie::Font* g_systemFont, TreeNode* selected = nullptr)

| CDDS_BinaryTreesApp
|:------------
| Public:|
| + CDDS_BinaryTreesApp()
| + ~CDDS_BinaryTreesApp()
| + virtual bool startup()
| + virtual void shutdown()
| + virtual void update(float deltaTime)
| + virtual void draw()
| Protected:|
| # aie::Renderer2D* m_2dRenderer
| # BinaryTree m_binaryTree
| # TreeNode* m_selectedNode

1. **Information About The Objects**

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

### Class Information

- **Name:** CDDS_BinaryTreesApp
  - **Description:** This class is what starts up, updates, and shut down the program.
  - **Base Class:** aie::Application

### Class Attributes

- **Name:** m_2dRenderer
  - **Description:** This variable is used to draw text and sprites
  - **Type:** aie::Renderer2D*
  - **Range of Acceptable Values:** Any aie::Renderer2D
- **Name:** m_binaryTree
  - **Description:** This variable is creating an instance of binary tree.
  - **Type:** BinaryTree
  - **Range of Acceptable Values:** Any BinaryTree
- **Name:** m_selectedNode
  - **Description:** This is a pointer of type TreeNode, that is used to point to a value inserted, and is used in drawing the node.
  - **Type:** TreeNode*
  - **Range of Acceptable Values:** Any TreeNode.

### Class Operations

- **Prototype:** CDDS_BinaryTreesApp()
  - **Description:** A constructor for Binary Trees App.
  - **Preconditions:** N/A
  - **Postconditions:** N/A
  - **Visibility:** Public
- **Prototype:** ~CDDS_BinaryTreesApp()
  - **Description:** A destructor for Binary Trees App.
  - **Preconditions:** N/A
  - **Postconditions:** N/A
  - **Visibility:** Public
- **Prototype:** startup()
  - **Description:** This is what "starts up" the program and renders the font.
  - **Preconditions:** N/A
  - **Postconditions:** Begins the program.
  - **Visibility:** Protected
- **Prototype:** shutdown()
  - **Description:** deletes anything that was "newed up".
  - **Preconditions:** N/A
  - **Postconditions:** g_systemFont and m_2dRenderer are deleted.
  - **Visibility:** Protected
- **Prototype:** updated(float deltaTime)
  - **Description:** This is what generates the buttons such as insert, find, and remove.
  - **Preconditions:** N/A
  - **Postconditions:** The buttons are drawn.
  - **Visibility:** Protected
- **Prototype:** draw()
  - **Description:** This draw function clears the screen and draws everything for the binary tree.
  - **Preconditions:** N/A
  - **Postconditions:** Binary tree is drawn.
  - **Visibility:** Protected.

### III. Implementation Documentation

### TreeNode.h

```cpp
#pragma once
#include "Application2D.h"

class TreeNode
{
private:
	int m_value;

	// node's children
	TreeNode* m_left;
	TreeNode* m_right;
public:
	TreeNode(int value);
	~TreeNode();
	//Returns true if the left or right isn't set to nullptr
	bool hasLeft() { return (m_left != nullptr); }
	bool hasRight() { return (m_right != nullptr); }
	//Data returns the value of a node, left and right
	//return the value of the current node left and/or right children.
	int getData() { return m_value; }
	TreeNode* getLeft() { return m_left; }
	TreeNode* getRight() { return m_right; }
	//This sets the values of either the current node, current nodes left child,
	//or current nodes right child.
	void setData(int value) { m_value = value; }
	void setLeft(TreeNode* node) { m_left = node; }
	void setRight(TreeNode* node) { m_right = node; }
	
	void draw(aie::Renderer2D*, int x, int y, aie::Font* g_systemFont, bool selected = false);
};
```

### TreeNode.cpp

```cpp
#include "TreeNode.h"
#include <iostream>;

extern aie::Font* g_systemFont;
//This is the constructior for a tree node, it gives it it's value
//and a left and a right pointer.
TreeNode::TreeNode(int value)
{
	m_value = value;
	m_left = nullptr;
	m_right = nullptr;
}

TreeNode::~TreeNode()
{
}

void TreeNode::draw(aie::Renderer2D * renderer, int x, int y, aie::Font* g_systemFont, bool selected)
{
	static char buffer[10];

	sprintf(buffer, "%d", m_value);

	renderer->setRenderColour(.1, .4, .6);
	renderer->drawCircle(x, y, 30);

	if (selected == true)
	{
		renderer->setRenderColour(.5, .5, .5);
	}
	else
	{
		renderer->setRenderColour(0, 0, 0);
	}
	renderer->drawCircle(x, y, 28);

	renderer->setRenderColour(1, 1, 1);
	renderer->drawText(g_systemFont, buffer, x - 10, y - 10);
}

```

### BinaryTree.h


```cpp
#pragma once
#include "TreeNode.h"

class BinaryTree
{
	struct Node;
private:
	//Find the node with the specified value.
	bool findNode(int a_nSearchValue, TreeNode** ppOutNode, TreeNode** ppOutParent);
	void draw(aie::Renderer2D* renderer, TreeNode*, int x, int y, int horizontalSpacing, aie::Font* g_systemFont, TreeNode* selected = nullptr);
	//The root node of the tree
	TreeNode* m_pRoot;

public:
	BinaryTree();
	~BinaryTree();

	bool isEmpty() const;
	void insert(int a_nValue);
	void remove(int a_nValue);
	TreeNode* find(int a_nValue);
	void draw(aie::Renderer2D* renderer, aie::Font* g_systemFont, TreeNode* selected = nullptr);
};
```

### BinaryTree.cpp

```cpp
#include "BinaryTree.h"

//constructor that sets the root to null.
BinaryTree::BinaryTree()
{
	m_pRoot = nullptr;
}

BinaryTree::~BinaryTree()
{

}

//if the root is null then the tree is empty.
bool BinaryTree::isEmpty() const
{
	if (m_pRoot == nullptr)
	{
		return true;
	}
	else
	{
		return false;
	}
}

//insert simply just inserts a new node into the tree.
void BinaryTree::insert(int a_nValue)
{
	if (isEmpty())
	{
		//this makes a new node then assigns root to the newd pointer.
		//setting the value as the root.
		m_pRoot = new TreeNode(a_nValue);
		return;
	}

	TreeNode* currentNode;
	TreeNode* parentNode;
	//creating a parentNode is the same thing as
	//trailptr from linked list.
	currentNode = m_pRoot;
	parentNode = m_pRoot;

	while (currentNode != nullptr)
	{
		//getLeft and getRight are just returning the left or right node,
		//if there is any for the current node.

		//The purpose of if the value is less than, greater than, or equal
		//to the current node's data, is to see if the spot is taken or not.
		if (a_nValue < currentNode->getData())
		{
			//this makes a new node to be inserted.
			TreeNode* newd = new TreeNode(a_nValue);
			parentNode = currentNode;
			currentNode = currentNode->getLeft();
			continue;
		}
		if (a_nValue > currentNode->getData())
		{
			TreeNode* newd = new TreeNode(a_nValue);
			parentNode = currentNode;
			currentNode = currentNode->getRight();
			continue;
		}
		if (a_nValue == currentNode->getData())
		{
			return;
		}
	}

	//setLeft and setRight are inserting the values in those
	//said directions if they aren't taken.
	if (a_nValue < parentNode->getData())
	{
		TreeNode* newd = new TreeNode(a_nValue);
		parentNode->setLeft(newd);
	}
	if (a_nValue > parentNode->getData())
	{
		TreeNode* newd = new TreeNode(a_nValue);
		parentNode->setRight(newd);
	}
}

void BinaryTree::remove(int a_nValue)
{
	TreeNode* currentNode = m_pRoot;
	TreeNode* parentNode = m_pRoot;

	//This is a pointer of a pointer, it points to the
	//address of the pointer it's pointing to.
	TreeNode** ppOutCurrent = &currentNode;
	TreeNode** ppOutParent = &parentNode;

	if (findNode(a_nValue, ppOutCurrent, ppOutParent))
	{
		//Checking to see if the currentNode has a right branch.
		if (currentNode->hasRight())
		{
			//This makes a "copy"  or iterator of the currentNode pointer
			//basically just a way to iterate through the tree
			TreeNode* ptrCurrent;
			TreeNode* ptrParent;

			ptrCurrent = *ppOutCurrent;
			ptrParent = *ppOutParent;
			//if the iterator current has a right branch it
			if (ptrCurrent->hasRight())
			{
				//This sets the copy parent to the copy current,
				//then sets the copy current to point to its right.
				ptrParent = ptrCurrent;
				ptrCurrent = ptrCurrent->getRight();
			}
			//This is to find the minimum value of the right branch.
			while (ptrCurrent->hasLeft())
			{
				ptrParent = ptrCurrent;
				ptrCurrent = ptrCurrent->getLeft();
			}
			//this is what sets the copy's value to the currentNode pointer's value.
			currentNode->setData(ptrCurrent->getData());
			//These two conditionals are what move the node around.
			//This one sets the parents left, the current nodes right.
			if (ptrParent->getLeft() == ptrCurrent)
			{
				ptrParent->setLeft(ptrCurrent->getRight());
			}
			//and this one sets the parents right the current nodes right
			else if (ptrParent->getRight() == ptrCurrent)
			{
				ptrParent->setRight(ptrCurrent->getRight());
			}

			delete ptrCurrent;
		}
		//This is for if the current node doesn't have a right branch.
		else
		{
			if (parentNode->getLeft() == currentNode)
			{
				parentNode->setLeft(currentNode->getLeft());
			}
			else if (parentNode->getRight() == currentNode)
			{
				parentNode->setRight(currentNode->getLeft());
			}
			else if (m_pRoot == currentNode)
			{
				m_pRoot = currentNode->getLeft();
			}
			delete currentNode;
		}
	}
}
//This function is what locates a node in the tree, if it exsists.
TreeNode * BinaryTree::find(int a_nValue)
{
	TreeNode* currentNode;

	currentNode = m_pRoot;
	//The following conditionals check to see if the current nodes value is
	//less than, greater than, or equal to the value "inserted" or chosen.
	//Depending on the condition, it sets the currentNode pointer to the
	//current nodes left, right, or it just returns itself.
	while (currentNode != nullptr)
	{
		if (a_nValue < currentNode->getData())
		{
			currentNode = currentNode->getLeft();
			continue;
		}
		if (a_nValue > currentNode->getData())
		{
			currentNode = currentNode->getRight();
			continue;
		}
		if (a_nValue == currentNode->getData())
		{
			return currentNode;
		}
	}
	return false;
}
//This draws the root
void BinaryTree::draw(aie::Renderer2D * renderer, aie::Font* g_systemFont, TreeNode * selected)
{
	draw(renderer, m_pRoot, 640, 680, 640, g_systemFont, selected);
}
//This is similar to find, but is useful in the remove function.
bool BinaryTree::findNode(int a_nSearchValue, TreeNode ** ppOutNode, TreeNode ** ppOutParent)
{
	TreeNode* currentNode;
	TreeNode* parentNode;

	currentNode = m_pRoot;
	parentNode = m_pRoot;
	//While the current node isn't nullptr, it checks to see
	//if the search value is less than, greater than, or equal to
	//the current nodes value. Until the value is found, the function
	//searches through the tree. If not found, the function returns false.
	//If found it sets both of the pointer of a pointer(s) to their matching pointers.
	//Basically it helps change the value of the current node and parent node in the
	//remove function, because in the remove function, the pointers are set to the root,
	//the find functions sets the pointers in place where they need to be.
	while(currentNode != nullptr)
	{
		if (a_nSearchValue == currentNode->getData())
		{
			*ppOutNode = currentNode;
			*ppOutParent = parentNode;
			return true;
		}
		else if (a_nSearchValue < currentNode->getData())
		{
				parentNode = currentNode;
				currentNode = currentNode->getLeft();
		}
		else if (a_nSearchValue > currentNode->getData())
		{
				parentNode = currentNode;
				currentNode = currentNode->getRight();
		}
	}
	return false;
}

void BinaryTree::draw(aie::Renderer2D * renderer, TreeNode * pNode, int x, int y, int horizontalSpacing, aie::Font* g_systemFont, TreeNode * selected)
{
	horizontalSpacing /= 2;

	if (pNode)
	{
		if (pNode->hasLeft())
		{
			renderer->setRenderColour(1, 1, 1);
			renderer->drawLine(x, y, x - horizontalSpacing, y - 80);
			draw(renderer, pNode->getLeft(), x - horizontalSpacing, y - 80, horizontalSpacing, g_systemFont, selected);
		}
		if (pNode->hasRight())
		{
			renderer->setRenderColour(1, 1, 1);
			renderer->drawLine(x, y, x + horizontalSpacing, y - 80);
			draw(renderer, pNode->getRight(), x + horizontalSpacing, y - 80, horizontalSpacing, g_systemFont,selected);
		}
		pNode->draw(renderer, x, y, g_systemFont, (selected == pNode));
	}
}
```

### CDDS_BinaryTreesApp.h

```cpp
#pragma once
#include "Application.h"
#include "Renderer2D.h"
#include "BinaryTree.h"
#include <Input.h>
#include <imgui.h>
#include <Font.h>

class CDDS_BinaryTreesApp : public aie::Application
{
public:
	CDDS_BinaryTreesApp();
	~CDDS_BinaryTreesApp();

	virtual bool startup();
	virtual void shutdown();

	virtual void update(float deltaTime);
	virtual void draw();

protected:

	aie::Renderer2D*	m_2dRenderer;

	BinaryTree			m_binaryTree;
	TreeNode*			m_selectedNode;

	float m_cameraX, m_cameraY;
	float m_timer;
};
```

### CDDS_BinaryTreesApp.cpp

```cpp
#include "CDDS_BinaryTreesApp.h"

aie::Font* g_systemFont = nullptr;

CDDS_BinaryTreesApp::CDDS_BinaryTreesApp()
{

}


CDDS_BinaryTreesApp::~CDDS_BinaryTreesApp()
{

}

bool CDDS_BinaryTreesApp::startup()
{
	m_2dRenderer = new aie::Renderer2D();
	g_systemFont = new aie::Font("./font/consolas.ttf", 32);
	return true;
}

void CDDS_BinaryTreesApp::shutdown()
{
	delete g_systemFont;
	delete m_2dRenderer;
}

void CDDS_BinaryTreesApp::update(float deltaTime)
{
	aie::Input* input = aie::Input::getInstance();

	static int value = 0;
	ImGui::InputInt("Value", &value);

	if (ImGui::Button("Insert", ImVec2(50, 0)))
	{
		m_binaryTree.insert(value);
		m_selectedNode = m_binaryTree.find(value);
	}
	if (ImGui::Button("Remove", ImVec2(50, 0)))
	{
		m_binaryTree.remove(value);
	}
	if (ImGui::Button("Find", ImVec2(50, 0)))
	{
		m_selectedNode = m_binaryTree.find(value);
	}
	//exit the application
	if (input->isKeyDown(aie::INPUT_KEY_ESCAPE))
	{
		quit();
	}
}

void CDDS_BinaryTreesApp::draw()
{
	//wipe the screen to the background colour
	clearScreen();

	//begin drawing sprite
	m_2dRenderer->begin();

	//draw your stuff here!
	m_binaryTree.draw(m_2dRenderer, g_systemFont, m_selectedNode);

	//output some text
	m_2dRenderer->drawText(g_systemFont, "Press ESC to quit", 0, 0);

	//done drawing sprites
	m_2dRenderer->end();
}
```