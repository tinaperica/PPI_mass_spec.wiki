Welcome to the PPI_mass_spec wiki!


## Plotting dNSAF from 3xFLAG pulldown and mass spec of Gsp1 mutants

For each mutant there are four plots (reading from top left to bottom right)     
1) Take the mean dNSAF from the two technical replicates and plot the mutant versus it's appropriate control (if the mutant has an N-temrinal 3xFLAG, it's control is 3xFLAG_Gsp1-WT)     
2) The same as in 1, except it's plotted against the other 3xFLAG control    
3) The same as 1, but instead of mean dNSAF, I multiplied the dNSAF by 10^4 (as that is the range of protein abundance one would expect in the cell) and took the ln of that number (for values below 1 I set the ln value to 0)          
4) The same as 3, just against the other 3xFLAG control        

https://github.com/tinaperica/PPI_mass_spec/blob/master/2016-10-11_MS_dNSAF_all_pairwise_plots.pdf




## Comparing MS and E-MAP data (attempt 1)

Based on the log_mean plots above, I could calculate linear residuals for each mutant - a high positive residual means there is less of that interaction in the mutant compared to it's appropriate wt control, and a low negative residual means there is more of that interaction in the mutant
E-MAP correlation in a simple Pearson correlation between a mutant and a knockout/knockdown of the partner protein. 
The proteins shown are only the ones for which we have both types of data (mass spec and E-MAP)


https://github.com/tinaperica/PPI_mass_spec/blob/master/ms_residuals_versus_emap_correlations.pdf




