Welcome to the Barycentre_Python wiki!

8/11/16
Realised that yesterdays tests of effects of changing wl were performed on a small (ish) range of source locations, on changing to random points across full sky we get get 3 sweeps of the greedy function for usual wl will retest the larger wl size for this tonight.
Tested that random points are actually linear combinations of the RB by running multiple points through np.linalg.lstsq which gives least squares solutions to RBx=normalisedemitdt, the errors in these results are tiny with residuals around 10^-26 or lower! 

7/11/16

Had a lot of trouble over the last couple of weeks checking the output for the greedy barycentre function. It seems to complete far quicker than i would expect it to, requiring only 2 or at most 3 greedy sweeps to define a set of orthonormal basis vectors. Have tried a million different ways of adjusting my basic code and cannot get this to change. After speaking to matt and lisa it is looking possible that the code is correct and this method is just a little more successful than we anticipated, so currently aiming to test this as well as i can. So far have adjusted the time period across which training sets are defined from 1 day to 30 days to 3000 days, all with very little difference! overnight will test the effect of increasing the 'wt' value: the fineness of our search, increasing the number of vectors per training set. After this will attempt to reverse engineer the code; from a reduced basis attempting to find a specific emitdt value relating to a specific source position. If this works fairly reliably then the model is a success! 
10x increase in wt value had no noticeable effect, still resolves in 2 greedy sweeps