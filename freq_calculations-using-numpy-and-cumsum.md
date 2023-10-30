```python
import numpy as np

def freq_calculations(inputs):
    cumlsum_inputs = np.cumsum(inputs)
    print("The sum of all frequencies is ", cumlsum_inputs[-1])
    cumlsum_dict = {}
    i = 0
    while True:
        for freq in cumlsum_inputs:
            if freq in cumlsum_dict:
                print("The first repeating frequency is ", freq)
                return
            else:
                cumlsum_dict[freq] = i
            i += 1
        cumlsum_inputs += cumlsum_inputs[-1]
```

I think there is nothing wrong with the approach. The last line of the algorithm makes sure, that after we did a full run through cumlsum_imputs, we increment every entry by the last entry which reflects the sum of all initial frequencies. And here lies the problem.

Lets do a simulation of the algorithm here on paper, its a handy approach to better understand an algorithm. It is called [Dry Run Testing](https://en.wikipedia.org/wiki/Dry_run_(testing)) although the german wiki-page is much better! ([Schreibtischtest](https://de.wikipedia.org/wiki/Schreibtischtest))

Lets think about an easy input
`[1,2,3]` 

- cumlsum_inputs after the 1st turn is (add the last element to every member) `[7,9,12]`, which is correct :heavy_check_mark: 
- cumlsum_inputs after the 2nd turn is (add the last element to every member) `[19,21,24]`, which is incorrect :x:. I think it should be `[13, 15, 18]`.

So I think the only issue is a small inacuracy in your last line: `cumlsum_inputs += cumlsum_inputs[-1]` 

fix the algorithm! :eyes:




