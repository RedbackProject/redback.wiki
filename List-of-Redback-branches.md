# List of branches
Just to keep track of some of the developments
* "master": should not be touched by anyone. Only the moosebuild bot should update it.
* "devel": our latest development (pending the tests against moose, it will make its way to master automatically)

Other branches for specific features:
* "eleni": branch with tensorial diffusivity
* "navier": branch to develop Navier-Stokes model
* "MOR": contains RedbackVariableEqualsFunction kernel as a fake kernel to force the solution of a variable to a given function
* "pore_collapse": playing with energy term to understand the role of alpha_1, alpha_2
* "damage": 26/11/2015: started implementing damage/breakage mechanics 