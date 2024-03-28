# Collision Detection in Parallel (Mae Eidson, Ray Man)
### **URL**
[https://github.com/alouvr/418proj/wiki](https://github.com/alouvr/418proj/wiki)

### **SUMMARY** 

We want to implement broad-phase detection in collision detection, and create versions in CUDA and OMP. We will then analyze the speedup gained from these parallel versions, and evaluate the effectiveness of GPU programming and different OMP schedulers in collision detection.

### **BACKGROUND**

### **THE CHALLENGE**

### **RESOURCES**

We will be using C++, with OMP and CUDA. For starter code and inspiration as well as general algorithm, we will use the [following paper on parallel OMP collision detection](https://iopscience.iop.org/article/10.1088/1742-6596/1069/1/012180) as a reference. For threads and GPU programming, we will use the Gates clusters. We will also be able to run code on the Pittsburgh Supercomputer Cluster to test implementations using 128 threads and multiple nodes. For collision detection algorithms and actual simulation applications, we have the parallel OMP collision detection paper to use, but we also need to research and look into more collision detection methods and algorithms for starter code, and compare their speedup as well.

### **GOALS AND DELIVERABLES:**

**PLAN TO ACHIEVE**
- We want to create a functional collision detection algorithm that can be parallelized. 
- We want to experiment with OMP, guided and dynamic scheduling, and GPU Programming in CUDA to further improve performance and parallel speedup. 
- For a demo, we hope to have speedup graphs along with verbal analysis/tables to represent the parallel code’s improvement over the sequential version across different versions, across different nodes and variables, with GPU and CPU, etc.

**HOPE TO ACHIEVE**
- If we have extra time, we can try to further experiment with different methods of parallelizing the code (beyond just OMP and CUDA)
- We can also place the collision detection in some simulation context and write the simulation that uses the collision as a subroutine
- Create some type of visualization or animation that can intuitively convey how the collision detection is being computed across timesteps for the presentation/poster.