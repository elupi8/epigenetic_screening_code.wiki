Welcome to the epigenetic_screening_code wiki!
R script for epicardial cells quantification 
(check on https://github.com/elupi8/epigenetic_screening_code)

1) Name of the script: “find_max_cell_epicardium”
This script is needed to obtain the exact number of epicardial cells from the csv file obtained from Fiji after analyze particles.
In those csv files indeed, each epicardial cells of one heart is listed one by one with their relative parameters. the first column of the csvs (without header) indicates the number of the cells (1,2,3..), the last number (the biggest) indicates the total number of the epicardial cells in this heart. With this script you can obtain the last value (the max) indicating the number of epicardial cells per each csv.
With this script we also combine the platemap file containing: name of drugs, drug code, concentration..., with the number of cells and the well, name of the file: Merged_epicardial_cells_of_"name of the experiment"

Before to start set R directory in the folder \\nas.ana.unibe.ch\gruppe_mercader\Data\Eleonora\screening\TCF21_Epic_screening\ “choose one of the folder esp.., that contains the results of one experiment” \automatic

Repeat this script for all the esp folders

2) Name of the script: "statistic_of_epicardial_cells"
in this script we normalize the number of epicardial cells with the median of the respective control and we calculate the Zscore and the robustZscore.
After that we define the statical significance of treated cells against respective control by performing the Wilcoxon text with BH correction, name of the file: 2_wilcoxtest_pValues_green_Wide.csv

Before to start set R directory in the folder \\nas.ana.unibe.ch\gruppe_mercader\Data\Eleonora\screening\TCF21_Epic_screening\

3) Name of the script: “boxplot_epicardial_cells_graph”
to plot the epicardial cells we used the file 2_wilcoxtest_pValues_green_Wide.csv in wich we manually added a column called esp indicating the number of the replicate and the incross or the outcross and we save it as new_epi_cells_for_plot.csv
Before to start set R directory in the folder were you saved the new_epi_cells_for_plot.csv
In my case 
\\nas.ana.unibe.ch\gruppe_mercader\Data\Eleonora\screening\TCF21_Epic_screening\all_exp_merged_epicardial_cells_output\epicardial_cells\epi_stat

R script for ventricle area quantification 

4) Name of the script: "merge_ventricle_area_with_platemap"
this script is used to combine the files containing areas and ventricle paramenters and the platemap file (containing name of the drugs, drug code, concentration etc.."
Before to start set R directory in the folder \\nas.ana.unibe.ch\gruppe_mercader\Data\Eleonora\screening\TCF21_Epic_screening\ “choose one of the folder esp.., that contains the results of one experiment” \automatic

Repeat this script for all the esp folders

5) Name of the script: "Statistic_of_the_ventricle_area"
in this script we normalize the ventricle area with the median of the respective control and we calculate the Zscore and the robustZscore.
After that we define the statical significance of area against respective control by performing the Wilcoxon text with BH correction, name of the file: 2_wilcoxtest_pValues_heart_Wide.csv
Before to start set R directory in the folder \\nas.ana.unibe.ch\gruppe_mercader\Data\Eleonora\screening\TCF21_Epic_screening\

6) Name of the script: “boxplot_ventricle_area”
to plot the ventricle areas we used the file 2_wilcoxtest_pValues_heart_Wide.csv in wich we manually added a column called esp indicating the number of the replicate and the incross or the outcross and we save it as heart_for_plot.csv
Before to start set R directory in the folder were you saved the heart_for_plot.csv 
In my case 
\\nas.ana.unibe.ch\gruppe_mercader\Data\Eleonora\screening\TCF21_Epic_screening\all_exp_merged_heart_output\heart
