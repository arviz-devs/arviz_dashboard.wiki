Streaming API needs a way to define suitable/wanted plots, statistics, and diagnostics.
For the general interface, we probably need a wrapper for different libraries. There is a high probability that needed interfaces are not yet developed to different samplers, which means we need a simple interface, which is easy to implement by the sampler devs.

Also, we need to consider if there is a performance penalty and how big it is.

Some information we probably want to have as soon as possible (e.g. new draws), but the output can have a small lag in the update rate, so this would probably mean that we can access new data "in chunks" if needed.
 
For online algorithms, we need to consider do we implement our own (with numba) or use some external package.

- Plotting
- Stats & Diagnostics
    - Online algorithms
    - Default algorithms
- General tools and callbacks
- Refresh: Per draw vs Time-triggered

See

- https://panel.holoviz.org/reference/panes/Streamz.html#panes-gallery-streamz
- https://github.com/python-streamz/streamz

Timed window with 0.1 seconds could be ok
- https://streamz.readthedocs.io/en/latest/api.html#streamz.timed_window