It is a collection of limitations in this project. As it was intended for a demo/tutorial purpose, not all of these is planned to be addressed. For particular request, contact the authors or the NiftyNet team.

- The smoothness regularisation functions, such as bending energy, are implemented only in physically isotropic forms. If the input images have anisotropic voxel dimensions, the smoothness in the directions having finer resolution will be penalised more. 

- GPU memory usage is not optimised.
