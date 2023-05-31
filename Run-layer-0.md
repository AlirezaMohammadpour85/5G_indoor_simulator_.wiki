The layer0 folder containt the part of the code for generating the BLER values. The results will save in the folders named by the **ue_x(value)_y(value)** of the UE.   
The UE coordinates must feed to the main execution python file **"test.py"**. 
To run the code for the different position of the UE in its path, one can run the code using the bash scritp. **"run_test_shel.sh"**

- make the bash script file excutable and execute it:  
    `chmod +x run_test_shel.sh`  
    `./run_test_shel.sh`

this script is an example for creating UE path and runnig the code.

# Modification of the input parameters
There is also a **param.yaml** file in order to change the input of the simulator as explained in the paper.

