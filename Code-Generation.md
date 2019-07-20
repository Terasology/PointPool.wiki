A somewhat complicated implementation for "pools" is to generate the common logic for the module.

#### Why and why not?
This implementation allows a single code and multiple modules. Helps in allowing feature extensions in the created modules, and easy maintenance. 

The downside of this is that the initial setup is non-trivial, and _might_ need creating code checking in the build script so that the dependant modules show some warning if the main code has some changes.

### Implementation Details
The implementation of "pool" logic will be the same as the [Unique Component System](https://github.com/Terasology/PointPool/wiki/Unique-Component-System). 

The only difference will be that the code will have placeholders for the name of the pool, and the actual module can be created by running the generator script. Alternatively, it could be having actual pool implemented, which can be cloned to create a new module. 

The build script for code checking should be customized on which of the two ways is adopted. 
