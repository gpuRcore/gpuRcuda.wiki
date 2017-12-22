## gpuRcuda 1.0.x

### Planned Features
* `nvMatrix` - gpuRcuda version of `gpuMatrix` from `gpuR` referencing explicit NVIDIA
    * Will **NOT** inherit from `gpuMatrix`.  This was chosen because it would require copying data to the OpenCL memory space.  As such, it will be up to the user to convert to the `gpuR` equivalent if OpenCL is desired.  A helper function should be created to facilitate this.
* `cudaMatrix` gpuRcuda version of `vclMatrix` from `gpuR`
* Use `thrust` backend.  
    * This will allow users to install and use this package even if they don't have a NVIDIA GPU installed thereby facilitating greater portability.
* Use of `cublas` for linear algebra routines
    *  Potentially have a `configure` file determine if this can be accomplished?  May need to move this to yet another companion package.

## gpuRcuda 1.1.x
* Accept custom CUDA kernels (will require coordinating with nvcc)


