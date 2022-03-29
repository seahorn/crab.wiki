- Some slides
[here](https://github.com/seahorn/crab/wiki/slides/crab-region-abstractions.pdf) describing
a simple allocation-site abstraction for memory regions that supports dynamic memory allocation. The domain is called `region domain`. 

- Crab also provides array abstract domains. Currently, Crab provides the two extremes: a `array smashing domain` that represents all array elements into a single summarized element, and `expansion array domain` that represents each individual array element with a ghost numerical variable. The latter can optionally be smashed if the number of elements reaches a threshold. Due to its behavior, it is called `array adaptive domain`.
