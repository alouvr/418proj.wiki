URL: [https://github.com/alouvr/418proj/wiki/Milestone-Report](https://github.com/alouvr/418proj/wiki/Milestone-Report)

REVISED SCHEDULE:  I want to see a very detailed schedule for the coming weeks. I suggest breaking time down into half-week increments. Each increment should have at least one task, and for each task put a person’s name on it.


| Date | Task (Complete by Date)                                                                                                                                      |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 4/17 | Finish sequential portion (Mae)                                                                                                                              |
| 4/21 | Parallelize with OMP (Ray)<br><br>Test with dynamic/guided scheduling, GHC and PSC (Ray)<br><br>Create visualization graphs/tables (Mae)                     |
| 4/24 | Write pseudocode for CUDA implementation (Ray)                                                                                                               |
| 4/28 | Write/debug implementation in CUDA (Mae)                                                                                                                     |
| 5/1  | Potential debugging in CUDA/more implementation (Ray)<br><br>Test with GHC/PSC, create visualization graphs/tables (Mae)<br><br>Complete rough writeup (Ray) |
| 5/4  | Edit writeup and turn in (Mae/Ray)<br><br>Create poster graphics (Ray)<br><br>Format and print poster pages (Ray)                                            |

  

COMPLETED SO FAR: One to two paragraphs, summarize the work that you have completed so far. (This should be easy if you have been maintaining this information on your project page.)

  

We spent some time researching the exact collision detection program that we needed. Based on the scope of this project and the objectives, we decided to use the algorithm described in [this](https://people.eecs.berkeley.edu/~jfc/mirtich/thesis/mirtichThesis.pdf) paper to shape our intuition. We are representing 3D objects as triangle meshes, and our input will be an array of triangles for each mesh. Based on this algorithm, we came up with some pseudocode which should inform our sequential implementation. Basically, for each object (array of meshes) in space, we calculate the bounding boxes for them, placing the meshes in a grid based on the center of their bounding box. Then, for each cell in the grid, we were originally planning to check each mesh against each other mesh and along with every mesh in an adjacent cell. When we check each box, we check first to see if the bounding boxes overlap, and then for the actual meshes themselves.

  

We are currently debugging our sequential implementation, and just realized that there is a non-obvious optimization for the mesh-mesh checks that reduces the complexity of each check by an entire polynomial order, and are currently implementing this.  Somehow nothing we’ve read on this exact part of collision detection – mostly stackexchange threads – had mentioned this optimization.  We have also structured the code to work well with OpenMP without making any sequential time sacrificing, so getting OpenMP set up should be fairly frictionless when we get to that.  

  

GOALS AND DELIVERABLES: Describe how you are doing with respect to the goals and deliverables stated in your proposal. Do you still believe you will be able to produce all your deliverables? If not, why? What about the ”nice to haves”? In your milestone writeup we want a new list of goals that you plan to hit for the poster session.

  

We still believe that we can achieve most of, if not all, of the “plan to have” goals we originally thought of for the . For the “hope to achieve,” we want to create a 2D illustration for how the algorithm works in order to express the intuition for the poster session. If we have issues with the CUDA implementation, we will let instructors know, and hopefully we can make a plan and rescope the project then.

- Create a functional collision detection algorithm and simulation that can be parallelized
    
- Experiment with OMP, guided and dynamic scheduling, and GPU Programming in CUDA to further improve performance and parallel speedup. 
    
- For a demo, we hope to have speedup graphs along with verbal analysis/tables to represent the parallel code’s improvement over the sequential version across different versions, across different nodes and variables, with GPU and CPU, etc.
    
- Reach 128 cores in OMP without seeing any dropoff in every setting, or at least being able to explain the dropoff at higher thread count.
    
- Create a 2D visualization/animation that can intuitively convey how the collision detection is being computed across timesteps for the presentation/poster.
    

POSTER SESSION EXPECTATIONS: What do you plan to show at the poster session? Will it be a demo? Will it be a graph?

  

We were originally planning on creating some type of visualization or animation that can intuitively convey how the collision detection is being computed across timesteps for the presentation/poster. We might still create a 2D graphic, but on a more simpler scale (a drawing as opposed to a directly correlated 3D animation) and only as a nice-to-have stretch goal for the poster as opposed to a priority. For the poster session, we will likely construct graphs and tables for the parallelization. We will have tables/graphs for the sequential implementation, OMP implementations and comparing different OMP strategies, and CUDA/GPU strategies.

  

PRELIMINARY RESULTS: Do you have preliminary results at this time? If so, it would be great to include them in your milestone write-up.

  

(If we finish sequential then post sequential results)

  

ISSUES: List the issues that concern you the most. Are there any remaining unknowns (things you simply don’t know how to solve, or resource you don’t know how to get) or is it just a

matter of coding and doing the work? If you do not wish to put this information on a

public web site you are welcome to email the staff directly.

  

We think that finishing the sequential implementation should not generate issues, and we don’t think we will run into problems with the OMP parallelization. If we run into issues with CUDA parallelization or if we implement parallelization and the performance does not appear like it should, we will email/use piazza to ask the course staff for help. Generally, we think that we scoped the project so that we use resources that we learned how to use during the course of 418, so we don’t expect to have too many issues with obtaining resources.