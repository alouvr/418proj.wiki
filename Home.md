# Collision Detection in Parallel (Mae Eidson, Ray Man)
### **URL**
[https://github.com/alouvr/418proj/wiki](https://github.com/alouvr/418proj/wiki)

### **SUMMARY** 

We want to implement primarily broad-phase detection in collision detection, and create versions in CUDA and OMP.  In order to do this, we will also perform narrow-phase comparisons in parallel and use the situation of a simple physics simulation with discrete time steps.  We will then analyze the speedup gained from these parallel versions, and evaluate the effectiveness of GPU programming and different OMP schedulers in collision detection.

### **BACKGROUND**

Collision detection generally uses triangle meshes or boxes to represent objects; in the case of a simulation, time is split into equal length ticks where each object moves a certain distance according to its velocity.  We then need to figure out which objects have collided; another challenge is resolving these collisions (ie bouncing, sticking together, etc), which we may or may not implement.  When determining if objects have collided, the simple test to determine whether object A and object B have collided just takes basic geometry, and is referred to as “narrow phase” detection.  In a system with enough objects, however, checking every object against every other object is too slow; additionally, the full narrow-phase test can be costly, especially for meshes.  As such, there is a filtering step called “broad phase” detection, that essentially determines every pair of objects that might be intersecting – false positives are permitted, but not false negatives.  A lot of broad-phase methods revolve around partitioning space to cut down on the number of object to object checks, before also using bounding boxes as a final check before an exhaustive narrow-phase test.

Our goal is to build a tick-based simulation system that can handle triangle-mesh objects’ movement, and specifically detect any collisions that occur.  We aim to experiment with various space-partitioning broad-phase methods, exploiting parallelism to handle further partitioning down regions according to where groups of objects are.  With the tick-based system, we can assume that objects that were grouped in the previous tick can safely be grouped in the remaining tick, and it might be possible to use a semi-static partitioning.  We will then implement a basic parallelized narrow-phase detection step that simply distributes object-object checks to threads; this has much less room for variations in algorithms.  This part can be parallelized because each narrow-phase check is completely independent of other checks.

For reasons later described, dealing with complex mesh objects and simple boxes present very different challenges – mainly the former presents challenges in narrow-phase that kill parallelism, and the latter doesn’t have these issues and thus permits different opportunities for optimization.  We’ll do experiments with both.
### **THE CHALLENGE**

A common broad-phase algorithm is to partition space into an octo-tree, or a 3D quad-tree, such that we cut down from n2 checks.  Naively, a parallel method would perform this partitioning in each tick, then assign each partition region to be a single task to distribute to threads.  However, because objects can lie on a region border, we have to check all adjacent regions’ objects against each other past this point, greatly complicating the data sending problem.  In the end, we likely need every thread to have every object’s data, as scenes too large for this won’t be in the scope of this project.  However, this also means very random accesses to various points in the object array unless we do sorting or exclusively use a tree structure according to our broad-phase partitioning, promoting locality, and this gives an opportunity for experimentation.  As it is, we don’t really know exactly what the communication to computation ratio is, but it doesn’t seem low for the broad-phase.

The entire broad-phase is extremely complicated because a task would be to subdivide a region, and thus new tasks aren’t known until said region has been subdivided into new regions, or new tasks.  These new tasks have to be handed off to other threads in some way, and using a per-task sync-update step may not be ideal here.  Further, this also implies that there is only one initial, somewhat long, task, followed by 8 of these, getting in the way of parallelism on a GPU.  This gives an opportunity to experiment with a hybrid CPU-GPU approach that could handle the start of broad-phase on a CPU before moving to the GPU for the end of broad-phase and all of narrow-phase.

Narrow-phase is a little difficult to parallelize when some meshes are composed of very many triangles and others aren’t, leading to some object-object tests, or single tasks, that cost 10000 times as much as others.  This may require complicated sorted batching, and may kill performance on a GPU
### **RESOURCES**

We will be using C++, with OMP and CUDA. For starter code and inspiration as well as general algorithm, we will use the [following paper on parallel OMP collision detection](https://iopscience.iop.org/article/10.1088/1742-6596/1069/1/012180) as a reference. For threads and GPU programming, we will use the Gates clusters. We will also be able to run code on the Pittsburgh Supercomputer Cluster to test implementations using 128 threads and multiple nodes. For collision detection algorithms and actual simulation applications, we have the parallel OMP collision detection paper to use, but we also need to research and look into more collision detection methods and algorithms for starter code, and compare their speedup as well.

### **GOALS AND DELIVERABLES:**

PLAN TO ACHIEVE
- We want to create a functional collision detection algorithm and simulation that can be parallelized
- We want to experiment with OMP, guided and dynamic scheduling, and GPU Programming in CUDA to further improve performance and parallel speedup. 
- For a demo, we hope to have speedup graphs along with verbal analysis/tables to represent the parallel code’s improvement over the sequential version across different versions, across different nodes and variables, with GPU and CPU, etc.
- We have no idea what speedups to expect, and these entirely depend on the simulation scene anyways.  However, we do want to reach using 128 cores in OMP without seeing any dropoff in every setting.  On the GPU

HOPE TO ACHIEVE
- If we have extra time, we can try to further experiment with different methods of parallelizing the code (beyond just OMP and CUDA)
- We can also parallelize single object-object mesh narrow-phase checks for very complex objects, as these checks are essentially just checking triangles against each other.  This is especially important on GPUs, and our goal is to simply manage to fully utilize the GPU in settings with complex objects.
- Create some type of visualization or animation that can intuitively convey how the collision detection is being computed across timesteps for the presentation/poster.
- Physics updates for how objects respond to collisions(bouncing, sticking together, etc)

### **PLATFORM CHOICE**

We decided to use C++, since it supports CUDA and OMP functionality. We have also been using these functionalities in class, so it’s sensible that we try to apply it to a project of our choosing.

|        |                                                                                                                                    |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| Week   | Goals                                                                                                                              |
| Apr 1  | Build simulation and narrow-phase detection, conduct lit. review and research. Look at various collision detection algos/contexts. |
| Apr 8  | Finish building non-parallel broad-phase, do more research                                                                         |
| Apr 15 | Use OMP to parallelize collision detection, try using guided/dynamic scheduling, run experiments and analyze via PSC               |
| Apr 22 | Use CUDA to parallelize collision detection, try to see if you can beat or equal OMP, run experiments and analyze via GHC          |
| Apr 27 | Create presentation, visualizations, poster                                                                                        |
