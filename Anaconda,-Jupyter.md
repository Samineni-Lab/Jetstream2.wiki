# Anaconda

In order to use Anaconda, because of some glitches in the setup of the instance, you have to start at the **root** directory.  
To get there, you have to go to the WEB DESKTOP or WEB SHELL and type 
````
*bash, Linux*
sudo su -
````
Then the following lines:  
````
*bash, Linux*
conda init
conda activate
````
You may need to reconnect iPykernels, run the following:  
````
*bash, Linux*
python -m ipykernel install --user --name your_kernel_name --display-name "Your Kernel Name"
````
