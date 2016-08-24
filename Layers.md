#Layers

##Slice
The slice layer simply slices multidimentional data. For example to take an input of shape (batch_size, 100 , 9), and output two tensors with shape (batch_size, 100 , 4) and (batch_size, 100 , 5) a Slice layer can be used like so:
```python
#input.shape is (batch_size, 100 , 9)
slicedA = Slice("[:,0:4]")(input)
slicedB = Slice("[:,4:9]")(input)
```
Taking note that the the user is protected from slicing on the dimension that hold the batch_size. So:
```python
Slice("[:,0:10:2]")
```
is really applying `[:,:,0:10:2]` to the input tensor.

Each slice takes the form of `start:end:stepsize`, where `start:end` implies `start:end:1` and omitting start or end implies that the slice has a lower bound of 0 or the end of the axis respectively. 

##Lorentz Layer