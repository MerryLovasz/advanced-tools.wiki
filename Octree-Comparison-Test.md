![Left: Recursive subdivision of a cube into octants. Right: The corresponding octree.](https://upload.wikimedia.org/wikipedia/commons/thumb/2/20/Octree2.svg/1200px-Octree2.svg.png)

### Scene Information
Spatial partitioning is a method of collision detection. It divides the 2D or 3D world space into smaller parts. This means that instead of having to check if an object touches another object that is located anywhere in game world, it only has to check if an object touches another object located in the space around it that the spatial partitioning created. Forms of spatial partitioning are a uniform grid, a quadtree, an octree, a K-D tree, and a BSP tree.

The main idea of an octree is to divide an axis aligned square space into smaller axis aligned square spaces. The starting square is called the root node, and all the smaller squares are child nodes of the root node. An octree creates 8 smaller cubes when it divides. Hence, the names; oct = eight. In the image above on the left you can see the recursive subdivision of a cube into octants, with on the right the corresponding octree. The more times it divides itself, the more levels it has.

For this project, two different collision detection systems will be used, Axis-Aligned Bounding Box (AABB) and Oriented Bounding Box (OBB). AABB creates a non-perfectly fitted axis aligned box around an object, while an OBB creates a perfectly fitted box that takes rotation into consideration. 

The scene consists of a closed environment in which multiple objects collide in an octree for a X number of frame

This prototype was based on the quadtree example given by a Saxion teacher. The teacher created a quadtree in a custom c# engine. The quadtree was then made into an octree by adding another dimension. After that, the code was translated into c++ to put into the custom c++ engine (Micro Game Engine). See the source code [here.](https://github.com/MerryLovasz/advanced-tools/tree/Development)

**Evaluation Proposal:** implement an Octree in C++ that uses AABB and OBB collisions and compare the FPS using different collider combinations (AABB x AABB, AABB x OBB, OBB x OBB) with different amounts of objects.

**Relevance:** 



### Comparing AABB x OBB Colliders

**Analysis**

### Comparing Different Octree Levels

**Analysis**



