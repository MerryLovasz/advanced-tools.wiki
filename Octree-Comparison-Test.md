![Left: Recursive subdivision of a cube into octants. Right: The corresponding octree.](https://upload.wikimedia.org/wikipedia/commons/thumb/2/20/Octree2.svg/1200px-Octree2.svg.png)

### Description
***

Spatial partitioning is a method of collision detection. It divides the 2D or 3D world space into smaller parts. This means that instead of having to check if an object touches any other object that is located anywhere in game world, it only has to check if that object touches another object located in the space that the spatial partitioning created. Forms of spatial partitioning are a uniform grid, a quadtree, an octree, a K-D tree, and a BSP tree.

The main idea of an octree is to divide an axis aligned square space into smaller axis aligned square spaces. The starting square is called the root node, and all the smaller squares are child nodes of the root node. An octree creates 8 smaller cubes when it divides. Hence, the names; oct = eight. In the image above on the left you can see the recursive subdivision of a cube into octants, with on the right the corresponding octree. The more times it divides itself, the more levels it has.

The performance of an octree depends on multiple factors, including the amount of levels and objects it has, and what type of collision detection is uses. 

Two different types of tests have been conducted to see how the performance was impacted. The scene used for testing consists of a closed environment in which multiple objects collide in an octree for 5 seconds. 

The prototype was based on a quadtree with AABB example given by a Saxion teacher. The teacher created a quadtree in a custom c# engine. The quadtree was then made into an octree by adding another dimension. After that, the code was translated into c++ to put into the custom c++ engine (Micro Game Engine). The OBB was built based on [this tutorial](https://www.gamasutra.com/view/feature/131790/simple_intersection_tests_for_games.php?page=5) from Gamasutra. See the source code [here.](https://github.com/MerryLovasz/advanced-tools/tree/Development)

**Evaluation Proposal:** Implement an Octree in C++ that uses AABB and OBB collisions and compare the FPS using different collider combinations (AABB x AABB, AABB x OBB, OBB x OBB) with different amounts of objects.

**Relevance:** Octrees are widely used in the game industry for multiple purposes. The games Subnautica (Bötel, 2017) and Avoyd (Binks, 2014) use octrees to store terrain data. The Unreal Engine game engine uses octrees to accelerate spatial queries against mesh (Unreal Engine, n.d.). A study has been done proving that an octree can be used as a method for voxelizing triangular mesh model (Jia, Qin, & Chen, 2007). Octrees can even be used for textures (Benson & Davis, 2002) and simulating water and smoke (Losasso, Gibou, & Fedkiw, 2004).

* Benson, D., & Davis, J. (2002). Octree textures. ACM Transactions on Graphics, 785-790.
* Binks, D. (2014, January 12). Octree streaming. Retrieved from Enkisoftware: https://www.enkisoftware.com/devlogpost-20140112-1-Octree_streaming
* Bötel, J. (2017). Terrain data format. Retrieved from Unknown Worlds: https://unknownworlds.com/subnautica/terrain-data-format/
* Jia, J., Qin, Z., & Chen, J. (2007). A New Method on Voxelizing Triangular Mesh Model. _Information Technology Journal_, 1286-1289.
* Losasso, F., Gibou, F., & Fedkiw, R. (2004). Simulating water and smoke with an octree data structure._ SIGGRAPH '04: ACM SIGGRAPH 2004 Papers_, 457-462.
* Unreal Engine. (n.d.). Octree. Retrieved from Unreal Engine: https://docs.unrealengine.com/en-US/API/Plugins/EditableMesh/UEditableMesh/Octree/index.html


### Comparing AABB x OBB Colliders

***

For this project, two different collision detection systems were used, Axis-Aligned Bounding Box (AABB) and Oriented Bounding Box (OBB). AABB creates a non-perfectly fitted axis aligned box around an object, while an OBB creates a perfectly fitted box that takes rotation into consideration. 
For this test, the different colliders were tested to see how the performance of the octree would respond to them. 

Cases: AABB against AABB, OBB against OBB, and a mix consisting of 50% AABB and 50% OBB. 

Each case was tested with 500, 1000, 1500, and 2000 objects. All the objects were cubes moving in a random direction.

![ChartCollidersTest](https://i.gyazo.com/7b898aa1e1e0a10991f689cec987d002.png) 

The chart shows the results for the average FPS in 12 different combinations of colliders and object counts.

**Analysis**

The chart shows that the FPS is a stable (Above 60 FPS) linear decline when using AABB's no matter the object count, but when using more than 1500 objects that use an OBB collider, the fps drops below 50. Anything under 60 FPS is unacceptable for an application, thus, OBB's should only be used when there are 1500 objects or less. 

When using a mix of AABB's and OBB's, the results show that the FPS is higher than just using OBB's, but lower than when just using AABB's. For 500 to 1500 objects, the FPS is right in the middle of the difference in fps from only using AABB's and OBB's. 

The results make sense, since calculating an AABB is much easier and less intensive than an OBB, because it is less accurate. Which collider should be used depends on the application and what kind objects it uses. Does it use a lot of objects that do not change rotation and do not require super precise collision detection? Then AABB is the way to go. If the app needs precise collision and does not use more than 1500 objects, OBB should be the one used.

The application used for these tests uses a lot of cubes that do not rotate, so AABB is good to use for this app, and will be used from now on.

### Comparing Different Octree Levels

***

For this test, 6 different octree levels were tested, all with 500, 1000, 1500, 2000, and 2500 objects. The objects were dynamic cubes with AABB colliders.

![Level Tests Chart](https://i.gyazo.com/8f89674d5b2f6af55222dfd9991cce56.png)

The chart above shows the results for the average FPS in 30 combinations of octree levels and object counts.

**Analysis**

The FPS is good for all cases except for all of the level 6 cases and the level 1 with 2500 objects case. If there are more than 2000 objects, the octree needs more than one level.

The more levels an octree has, the more nodes the octree needs to create and sort items in. This affects the performance of the app. This is worth it if there are a lot of objects, since then the app does not have to run all the possible collisions, but after a certain point, creating more levels impacts the FPS in such a negative way that that does not matter anymore, as shown in the chart with the level 6 cases. 

So, the amount of levels an octree should have depends on the the amount of objects. If there are more than 2000 objects, the level should be more than 1, but never more than 5. For the current application, the level should be 3 or 4, since the tests show that the FPS is highest for all the different object counts with those levels.
