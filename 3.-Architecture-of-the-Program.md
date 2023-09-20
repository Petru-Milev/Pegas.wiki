# Main Information

So, the program can be divided in the following submodules 

0. Submitting .job file to SLURM batch system 
1. Import all necessary modules (Gaussian and Python)
2. Optimize the geometry in Gaussian 
3. Create the input files with the displacement of the electric field. (_gen_test.sh_ file)
4. Create the displacements for each atom. (_make_geom.sh_) <br> <br>

At this point we have folders for each atom, where this atom is displaced along x, y, z axis with values of +- (0.005, 0.01, 0.02, 0.04, 0.08), and in each folder for each displacement for each atom we have gaussian input files with displacement of electric field of values +- (0.0002, 0.0004, 0.0008, 0.0016, 0.0032, 0.0064, 0.0128). <br> <br> 

5. Submit all files to Gaussian. I.e., loop over all files and all folders, get values of energy for each displacement of each atom for each displacement of electric field. 
6. Organizing all the files. 
7. Numerical calculation of $\frac{\delta E}{\delta F_i} = \mu$ (_get_data_RR_eng_df.sh_ file)
8. Numerical calculation of $\frac{\delta \mu_i}{\delta \vec{r}}$ (_get_data_RR_miu_dr.sh_ file) 
9. Frequency calculation to get the normal modes 
10. Running a script to get the normal modes, and reduced masses from the fchk file. (_get_vibr_modes.sh_ and _get_miu_for_nm_calc.sh_). 
11. Running a Python script to get the $\frac{\delta \mu_i}{\delta Q_n}$ (_calc_du_dQ.py_)

At this point the program completed to run. And we have numerical IR intensities, as well as analytical values for comparison.

# File system 

There are multiple different folders in this program: 

* electric_field - containing scripts for generating electric field and files corresponding to electric field
* geometries - folder with input geometries
* input_geometries - folder were all data is saved during the execution of program. Input geometry needs to be copied in this folder. 
* python_dir - folder with python scripts used
* scripts - folder with bash scripts used 
* results - all results are saved in this folder after the execution of the program. 
* **main.job** - file submitted to slurm batch system
* interactive.job - file to be run during an interactive job (srun). (rudimentary file) 
* main.sh - file to be run if gaussian is installed to the computer (not ready yet) <br> 
The rest files/folder are auxiliary files.