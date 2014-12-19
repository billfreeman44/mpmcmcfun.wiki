Welcome to the mpmcmcfun wiki!

To install, navigate to any directory in your IDL path and type `>git clone https://github.com/billfreeman44/mpmcmcfun.git`

###  Requirements
1. IDL not run on a virtual machine (execute command doesn't work, which is critical)
2. Astronomy library
3. Coyote library (needed for plots)
4. Astronomy library (needed for the example)
5. the ability to write a file somewhere on your own machine.


### METROPOLIS-HASTINGS algorithm

1. calculate initial likelihood
2. perturb one parameter 
3. recalculate likelihood (NOTE: if one of the parameters exceeds one of the limits in parinfo, the likelihood is set to 0)
4. if better likelihood, add this set of parameters to the chain
5. if worse likelihood, add parameters to chain if random number between 0 and 1 is greater than the ratio of the two likelihoods.
6. go back to step 2 until you run out of iterations.
7. calculate histogram w/ 50 elements
8. fit gaussian to histogram to estimate best value and error.

### Other info

If you don't set the keyword `temp_filename` then a file is created "mcmc_test.txt" in your home folder.  If you set the keyword, it will be created there (you must name it as well, like temp_filename='bill/dir1/dir2/tempfile.txt')

Every single parameter and calculated parameter are output with the format `F13.5`.  You can input your own format string with the `format_str` keyword, but it must contain the format for each variable.

The output plots show the histogram and the guess for the gaussian (dashed line) and the actual gaussian fit (solid line).  The best fit value is in the top left and the sigma is below that.  If there is a second set of numbers, those are from the guess.  The number at the end of the plot title is the sigma of that parameter (so you can compare your input sigma to the output sigma)

*Important:* your parinfo should contain `fixed`, `limited`,  `limits`, and `fixed` tags.  No more or fewer.  See lines 15-17 in the test program.