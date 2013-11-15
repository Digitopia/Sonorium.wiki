**_MAX OUTPUT_** 

**format**  
   List with four integer elements: x y z value. 

**range** 
   x_min = 0, x_max = grid_x_size -1;  
   y_min = 0, y_max = grid_y_size -1;  
   z_min = 0, z_max = grid_z_size -1;
   value = 0/255.  
 
**out trigger** 
   When a change occurs in a given depth(z) slice matrix, a set of x-y-z-value lists is output serially. The number of messages in this set is equal to: grid_x_size * grid_y_size. (see the example above)
   If two or more depth slices encompass changes at "the same time", the output will prioritise lower depth values (nearest to zero).

**example**
   Given the values: 
     grid_x_size = 4;
     grid_y_size = 3;
     grid_z_size = 2. 
   
   And if a change occurred in the second depth slice(z=1) matrix, the output would be: 
     
     (x y z value)
     
     0 0 0 0      --> x = 0, y = 0, z = 0, value = 0 (off)
     
     1 0 0 0          x = 1,
     
     2 0 0 0          x = 2, 
     
     3 0 0 0  _______ x = 3, _________________________________________________________
     
     0 1 0 0      --> x = 0, y = 1, z = 0
     
     1 1 0 0          .
     
     2 1 0 255        .                  , value = 255 (on)
     
     3 1 0 0  ________._______________________________________________________________
     
     0 2 0 0      --> x = 0, y = 2, z = 0
     
     1 2 0 0          .
     
     2 2 0 0          .
     
     3 2 0 0          .
            

**_MIDI OUTPUT_**

**_OSC OUTPUT_**

**_SAMPLER OUTPUT_** 
![sampler output](https://github.com/Digitopia/Sonorium/blob/master/docs/sampler_output.jpg)
