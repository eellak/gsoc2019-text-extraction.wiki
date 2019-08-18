## Functionality 
 1. **Partition script execution**

Right now the application processes all selected files at once. This choice was made to avoid the spawn of multiple processes and their overhead. However as the number and size of the files increases, the cost of simultaneous process increases as well and may freeze the whole system (especially if the size of RAM is small). So a partition and serialization of the whole load is needed, based on a metric that would be best for the overall performance (e.g. partition by number of files or by size of files).

 2. **Add asynchronous display of results**

The results are fetched and displayed altogether when all scripts have finished executing. This means that if the work load is comprised of many scripts, the display is bottlenecked by the performance of the slowest one. Also, in case of partitioned execution (feature 1.), asynchronous display is vital, as the total duration of execution might be many times longer than that of one batch.

## Performance
 3. **Revisit processing scripts' structure, used packages, language and running environment**

Currently, the built-in scripts are written in R using quanteda and koRpus packages. Apart from code optimizations there are many possible alterations, like switching to python and its modules or using different running environment (instead of spawning processes at a command prompt, scripts could be executed on an R or python console that would run and stay open alongside the app).

## Productivity
 4. **Create project and workspace features**

Organizing workflow in projects and workspaces is very common in apps. This isn't supported by the application currently, but instead, every instance works under a single "workspace", which means that added files, stored results and custom scripts are shared between different instances of the application.