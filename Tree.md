# All about tree data structures  
Tree . 
Not a linear data-structure like Arrays or Linked list. Used to represent data in hierarchical form. Every node in tree has 2 components data and reference to its subcategory

Tree terminologies   <br/>

***

Root - Node with no parent <br/>
Edge - Link from parent to child <br/>
Leaf - Node with no children <br/>
Sibling - Children of same parent <br/>
Ancestor - Parent Grand parent and so on <br/>
Depth of node - Length of path from root to node <br/>
Height of node - Length of path from that node to deepest node <br/>
Height of tree - Same as height of root node <br/>
Depth of node - Same as depth of root node <br/>

Binary Tree/Binary Search Tree <br/>
***

A tree is called binary tree if each node has zero or one or two child <br/>

Types of binary tree <br/>
***
Strict binary tree : Each node has either 2 children or none <br/>
Full Binary tree : Each non leaf node has 2 children and  leaf nodes are at same level .Means in the end the leaf nodes will look balanced<br/>
Complete binary tree : All levels are completely filled except the lasst level and last level has all keys has left as possible <br/> 

Traversal of binary tree
***
Two general types of traversal for a graph and tree is a special form of graph. <br/>

Breadth first traversal <br/>
* Level Order traversal <br/>
Traverse nodes in level by level <br/>
Depth first traversal <br/>
* Preorder Traversal  <root,left,right> <print/traverse/traverse> <br/>
* Inorder Traversal   <left,root,right><br/><traverse/print/traverse> <br/>
* Postorder Traversal  <left,right,root><br/><traverse/traverse/print> <br/>

In above if you see we always print root<br/>

Traversal trees with Example<br/>   
***
A(B C) B(D E) E(F) <br/>
Preorder<br/> 
Print root A then go to left print root B and then go to left print root D. Now D has left null and right null ,which means go back to B and print E and F and finally C <br/>
A B D E F C<br/>
For the same tree above Inorder will look like <br/>
DBFEAC<br/>
For the same tree above PostOrder will look like <br/>
DFEBCA<br/>
<br/>
Traversals Algo
***
Level Order Traversal
***
Create an empty queue <br/>
tempNode = root <br/>
while queue not empty <br/>
  tempnode=deque frist element (poll) <br/>
  print tempnode <br/>
  put all its children to queue  (check null while putting elements)<br/>
Runtime O(N) Space O(N) <br/>
<br/>
Level Order Traversal (line by line)
***
Use cur as delimiter <br/>
Let say elements are 1 2 3 <br/>
Pust to queue 1 and null to queue <br/>
Enqueu cur = queue.poll (either 1 or null will come) <br/>
if curr => 1  push its child <br/>
if curr => null then add null and print new line <br/>
print element <br/>
Algo <br/>
Create queue <br/>
put root and add null to queue(this is delimiter) <br/>
While (q not empty) <br/>
 curr = queue.poll <br/>
 if(cur == null){if(!queue.isEmpty(){add null} , sout} <br/>
 else(add child) <br/>
 print(data)<br/>
Same above can be used for sum and average ,use sum and count variables <br/>
Runtime O(N) Space O(N) <br/>
<br/>

Level Order Traversal (reverse)
***
Use same as level order traversal.create a stack and keep adding it. Important add right child in queue first then left child <br/>
Runtime O(N) Space O(N) <br/>
Level Order Traversal (Sprial/ZigZag)
***
Runtime O(N) Space O(N)+O(N)=O(N) <br/>
Use 2 stacks .<br/>
if tree is 1 2 3...  to print in 123 <br/>
then run loop until 2 stacks is empty <br/>
put root in stack1 and left child in stack2 and do the same reverse <br/>
<br/>
<br/>
Iterative traversal Inorder/PreOrder/PostOrder
***
Pre Order
***
Use a single stack <br/>
run until stack! empty <br/>
pop from stack and print <br/>
push right child to stack <br/>
push left child to stack <br/>
<br/>
In Order
***
Use a single stack<br/>
Point cur = root <br/>
run until stack! empty or cur != null <br/>
 run inner while loop until cur!= null {stack.push(cur);cur=cur.left}<br/>
 curr=s.pop<br/>
 sout(cur.data+"")<br/>
 cur=cur.right<br/>
<br/>
Post Order
***
Typical level order traversal.. use stack instead of queue..while printing push it to another queue<br/>
Use 2 stack method <br/>
Create 2 stack<br/>
Push 1 to first stack<br/>
Run until stack1 is not empty <br/>
pop from stack and push to sec<br/>
pus sec left and right child to stack <br/>
Once done print contexts of stack2 <br/>


NArray Tree
***
What is NArray Tree  

Traversals of NArray Tree
***

Inorder Traversal . 

Preorder Traversal . 

Postorder Traversal . 

Levelorder Traversal . 


**Height/Depth of Tree**<br/>
The depth of a node is the number of edges from the node to the tree's root node. A root node will have a depth of 0. The height of a node is the number of edges on the longest path from the node to a leaf. A leaf node will have a height of 0
<br/>

Toplevel view of Tree . 

Diameter of Tree . 

   
