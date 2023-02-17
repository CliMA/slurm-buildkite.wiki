- use for single-process (un)threaded performance CPU profiling of individual stack traces. It provides a tree representation of a set of backtraces, showing the dependence and CPU cost of each function. 

There are two steps:
- collect the profile trace
- generate the flame graph using the [ProfileCanvas.jl](https://github.com/pfitzseb/ProfileCanvas.jl) package 

## Setup
- Setup the code you want to profile as a tree of functions. Profiling is difficult / futile for code monoliths. Here we call this function `do_work!(::IntegratorObject)` which takes in an `integrator` object that contains a model setup and time stepping information. 
- It suffices to run your code for one or two timesteps.
- Ensure you compile your code before profiling. 
```
do_work!(integrator) # compile first
```
- then profile the `do_work!` function tree
```
import Profile
Profile.clear_malloc_data()
Profile.clear()
prof = Profile.@profile begin
    do_work!(integrator)
end
```
- to view the flame graph
```
import ProfileCanvas
ProfileCanvas.view(Profile.fetch())
```

## Interpretation
- here is an example of a flame graph:

![canvas](https://user-images.githubusercontent.com/38083334/214998641-e6f352b4-f823-4c5f-927c-5eee335069b5.png)

- each row along the y-axis represents a level of backtraces. In this case the lowermost level is at the top, and the top level represents what is directly being run on the CPU. The stacks in each level are sorted alphabetically (not chronologically, like flame _charts_). The column width is proportional to the presence in samples (related to allocations). The colors are grouped into runtime-dispatch, gc, compilation and default. The intensity is random. 

# References
- [Buildkite implementation in ClimaAtmos](https://github.com/CliMA/ClimaAtmos.jl/blob/f74bfe3dfb02b8a02b0900622659c76298b6ca44/perf/flame.jl)
- [FlameGraphs.jl](https://timholy.github.io/FlameGraphs.jl/stable/)
- [Profile.jl](https://docs.julialang.org/en/v1/manual/profile/)
- [jl-profile.js](https://github.com/pfitzseb/jl-profile.js/blob/a13f2ef7852bc1782ec180e3efd4ccef2da7ba6d/profile-viewer.ts#L624) used to format the above flame graph