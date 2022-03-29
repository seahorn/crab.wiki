- Some slides
[here](https://github.com/seahorn/crab/wiki/slides/crab-region-abstractions.pdf) describing
a simple allocation-site abstraction for memory regions with support for dynamic memory allocation. 
The domain is called _region domain_. Recency-like abstractions are not currently available but they will be soon. 

- Crab also provides array abstract domains. Currently, Crab provides the two extremes: an _array smashing domain_ that represents all array elements into a single summarized element, and an _expansion array domain_ that represents each individual array element with a ghost numerical variable. The latter can be optionally smashed if the number of elements reaches a threshold. Due to this behavior, it is called the _array adaptive domain_.
