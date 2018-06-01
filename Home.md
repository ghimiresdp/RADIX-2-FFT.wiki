# Welcome to the RADIX-2-FFT wiki!

You can use N point Radix 2 FFT to find out the Fast Fourier Transform of given inputs.

it is easy to use the library. just copy the script file to your project.

## To import the radix class, use:

`import fft`
 
To create an object of radix2, For example, use
### For 4-point FFT, you can define x[n] as:

`a = fft.Radix2(4)` 


### To initialize the value, you have 2 options:
1.

 `a.inputs[1,2,3,4]`

2.

`value = [1,2,3,4]`

`a.inputs(value)`



### Similarly, for 8-point FFT, you can define x[n] as:

`a = fft.Radix2(8)` 


### to run the program, just call the `run()` function

`a.run()`

###it runs the program and Finds out the FFT of given input.
###Other options may include displaying all the results, returning output and displaying the graph.
### sample codes are as follows:

`a.print_values()`

`output = a.result()`

`a.plot(input_values=True, output_values=True, grid=True)`


### Sample Output image looks like:

![figure](https://github.com/ghimiresdp/RADIX-2-FFT/blob/master/Figure_1.png)
