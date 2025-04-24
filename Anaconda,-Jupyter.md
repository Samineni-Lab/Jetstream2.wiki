# Anaconda

In order to use Anaconda, because of some glitches in the setup of the instance, you have to start at the **root** directory.  
To get there, you have to go to the WEB DESKTOP or WEB SHELL and type 
````
$ sudo su -
````
Then the following lines:  
````
$ conda init
$ conda activate
````
You may need to reconnect iPykernels, run the following:  
````
$ python -m ipykernel install --user --name your_kernel_name --display-name "Your Kernel Name"
````

# Jupyter Notebook
To start Jupyter in your root directory, you can go to: 
````
$ jupyter notebook
````
Then copy & paste the link into a browser on WEB DESKTOP.   
OR, to load into a specific directory. This is RECOMMENDED because the root directory does not have that much space. 
````
$ jupyter notebook --notebook-dir=/path/to/your/directory (i.e, /media/volume/YOURVOLUME or /home/exouser)
````
