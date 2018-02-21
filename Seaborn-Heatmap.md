seaborn.heatmap

The heatmap is nice. It creates a great Visual representation of our data. 

```
Source: https://seaborn.pydata.org/generated/seaborn.heatmap.html
```

Example code: 

```
import numpy as np; np.random.seed(0)
import seaborn as sns; sns.set()
uniform_data = np.random.rand(10, 12)
ax = sns.heatmap(uniform_data)
```

![alt text](https://seaborn.pydata.org/_images/seaborn-heatmap-1.png "Logo Title Text 1")

```
ax = sns.heatmap(uniform_data, vmin=0, vmax=1)
```

![alt text](https://seaborn.pydata.org/_images/seaborn-heatmap-2.png "Logo Title Text 1")

```
normal_data = np.random.randn(10, 12)
ax = sns.heatmap(normal_data, center=0)
```
![alt text](https://seaborn.pydata.org/_images/seaborn-heatmap-3.png "Logo Title Text 1")

```
flights = sns.load_dataset("flights")
flights = flights.pivot("month", "year", "passengers")
ax = sns.heatmap(flights)
```
![alt text](https://seaborn.pydata.org/_images/seaborn-heatmap-4.png "Logo Title Text 1")