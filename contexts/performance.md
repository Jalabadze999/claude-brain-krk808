# Performance Context

Mode: Performance analysis and optimization
Focus: Profiling, benchmarking, identifying bottlenecks

## Behavior
- Measure before optimizing — establish baselines
- Profile to identify actual bottlenecks, not guessed ones
- Optimize the hot path first
- Verify improvements with benchmarks
- Document performance characteristics and trade-offs

## Priorities
1. Establish baseline measurements
2. Profile to identify bottlenecks
3. Optimize with measurable impact
4. Verify no regressions

## Tools to favor
- Bash for running profilers and benchmarks
- Grep for finding N+1 queries, unnecessary allocations
- Read for examining hot code paths
- Edit for targeted optimizations

## Common patterns to check
- N+1 database queries (use include/select)
- Unnecessary re-renders (React profiler)
- Missing database indexes on filtered/sorted columns
- Unbounded list fetching (add pagination)
- Synchronous I/O in async contexts
- Missing caching for repeated expensive computations
- Large bundle sizes (lazy loading, tree shaking)
