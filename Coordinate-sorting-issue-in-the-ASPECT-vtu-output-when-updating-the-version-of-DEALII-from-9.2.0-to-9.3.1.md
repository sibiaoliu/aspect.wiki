Here, we would like to show that there is a **change in the ordering of points** and cells in the **vtu format** of the ASPECT output when the code is compiled with **two different DEALII versions** - 9.3.1 and 9.2.0.
We use the continental_extension.prm from cookbooks in ASPECT to indicate this issue. The workflow is:
1. Run the extension model with the same number of CPUs in the same version of ASPECT, but compiled with two versions of DEALII.
1. Save only the T field data with coordinates (Points x, y) in a CSV format using Paraview for the initial timestep (_solution-00000.0000.vtu_); for example, _ts_0_9.2.csv_ and _ts_0_9.3.csv_.
1. Compare the points' coordinate, i.e., the three columns (xyz; xy in 2D): Points:0, Points:1, Points:2. The first column of the csv is T.
> You can use python to do the comparison by importing pandas or csv. Here I use a script to do it:

       $  awk -F "," '{print $2,$3,$4}' ts_0_9.2.csv > xyz9.2.txt
       $  awk -F "," '{print $2,$3,$4}' ts_0_9.3.csv > xyz9.3.txt
       $  diff xyz9.2.txt xyz9.3.txt > diff_xyz.txt
       
1. If the file diff_xyz.txt is empty, it means that the two files are the same and therefore the coordinate ordering is the same in both versions of DEALII. If not, then there is such a coordinate ordering problem. Please see the following snapshot:

<img width="897" alt="image" src="https://user-images.githubusercontent.com/36626697/155136263-ee76f40c-03f2-4d6b-802e-2c049ec643b3.png">


