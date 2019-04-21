# Checkpoint 1

### High level plan
In my project proposal I did not lay out a clear plan of attack, therefore that is going to be the focus of my first checkpoint. I am going to lay out in as much detail as I can at the moment what my plan is going to be for this project and the expected work for the future. I will explain my plan to simulate the workloads and schedulers that I want to test.

Initially my plan was to use the Hadoop system, create a custom scheduler and then compare it with the default scheduler in the Hadoop system. However, after a little bit of research and talking to Professor Ghorbani I don't think it is possible to create a custom scheduler like the one described in the proposal using the Hadoop system. Furthermore, given that I am working by myself I feel that it would end up being more work than necessary to test the two schedulers against big data workloads. Therefore my plan is to simulate these workloads in Java. First the default Hadoop FIFO scheduler will be used as a benchmark. Then the MLFQ scheduler will be used, and the results will be compared. 

### Workloads
The workloads used will come from a paper that measures the differences in the the Hadoop schedulers. The paper uses has good statistics on job length, CPU time, and other metrics, and I will attempt to simulate the jobs that were used in this paper. The link to the paper is here https://www.sciencedirect.com/science/article/pii/S2352864817301955.

### Future plans
The first step is to create the simulation and the jobs in Java. I have a simple design with the simulation keeping track of the jobs and scheduling the right job to run. In reality, the job will spin and then based on some probability will give up control of the CPU. The job lengths will be determined probabilistically as well based off of the paper previously mentioned. The hardest challenge is going to be how the simulation decides to create jobs and make sure that the correct job is running at any given time. My current plan is to have each job be its own thread. The simulation will have a queue, or multiple queues, to keep track of the jobs. All of the jobs will be created in the beginning of the simulation, placed in queues and then the simulation will start. The amount of time it takes for the simulation to run will be measured for both scheduler types. Currently, I have spent most of my time planning and not implementing anything yet. This is mainly because I had trouble coming up with a plan of action after choosing the topic, and have felt a sense of direction after talking to Professor Ghorbani recently. Also, I feel that it makes sense to do a lot of planning now, to ensure I don't have to spent a lot of time later making major fixes later since I am working by myself. However, you can find a very simple outline for what the job class will look like in the codebase.

# Checkpoint 2

### Implementation Details
I currently have three simulations implemented. The three simulations are FIFO, SJF, and MLFQS. Before I explain anything, I should explain the difference between a job and a task. Jobs are introduced into the system and within each job, tasks are created and run to complete the job. Each simulation creates jobs in the same way, the only difference between them is how the tasks within the job are scheduled and run. I tried to model the way jobs are created based on the map reduce model. In the map reduce model, first all the mapping tasks are created and run, and only once all of those have finished do reduce jobs get created and run. Basically, tasks are created and run in batches, and the job cannot progress until all of the tasks within the batch have completed. I have modeled the job creation in my simulation in this manner. Jobs are created and run in batches. 

For keeping track of time, all of the jobs hold a static field called time. This acts as a unit of time in the simulation. Each task's job is simply to run a while loop for a given length of time. Every time any task iterates over the while loop, the time variable is incremented. In this way, units of time can be tracked relative to the simulation. With this, I don't have to worry about interference from other processes on my computer, or anything else that would interfere with bench marking. A unit of time in encapsulated within the simulation and is not dependent on anything else.

### Future Plans
Now that I have a working code base, my future plans are going to be changing the parameters within the simulations to get more accurate results. These parameters are:
* The number of jobs created per simulation
* The number of tasks per job
* The number of short tasks vs. long tasks
* The base length of short and long tasks
* The offset from the base length of tasks
* For MLFQS:
    * How many queues (this is actually implemented with one priority queue, with each task having a priority)
    * The length of a time slice
    * How often tasks block themselves from running

The next steps will be messing around with these parameters and trying to figure out numbers that make the simulations more realistic. 

### Evaluation plan
The evaluation plan for this project is simple. Currently, the three implemented schedulers will be compared. FIFO was chosen because it is the default within the Hadoop system. SJF was chosen because it is mathematically the optimal scheduler in terms of throughput. Hopefully, after fixing the parameters mentioned above, the MLFQS will be an improvement upon the FIFO scheduler and be close to the SJF scheduler.