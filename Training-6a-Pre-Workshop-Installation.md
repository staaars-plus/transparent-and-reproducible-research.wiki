## Setting up Jupyter Notebooks/ Jupyter Lab

To install Jupyter Notebooks and Rstudio, please go to [https://www.anaconda.com/download/](https://www.anaconda.com/download/) and download the newest version of the Anaconda Distribution. This application installs a Python and R environment on your desktop, as well as some helpful libraries and applications for scientific computing. **Even if you do not plan on using Python or R in the future, (which would be a shame, but regardless) please install this application.** 

After a lengthy installation process, you will have access to Jupyter notebook from the Anaconda Navigator (and notice that there is also a program called Anaconda Prompt, this will be important later). If Jupyter notebooks and/or JupyterLab does not show as installed, please click to install it as well.

## Enabling JupyterLab Extensions

To enable extensions, go to the Extensions Tab in JupyterLab, (the puzzle piece) and enable extensions. After that it should be as easy as searching and installing.

### Installing the R kernel

Although R has an amazing implementation of dynamic documents in RStudio, you might want to use R in a Jupyter Notebook if you wanted your work to render in Github or for exploration purposes.

Please go to the [IRkernel installation instructions](https://irkernel.github.io/installation/) to learn how to install it.

### Installing the Stata kernel 

Jupyter Notebooks come with so-called "kernels." The kernels are basically the language that will interpret your code. But the beauty of Jupyter notebooks is that they don't need to only have a Python kernel. In fact, for our purposes, a clever guy developed a Stata kernel, that will make our life very easy. The website for the kernel is [here](https://kylebarron.github.io/stata_kernel/). 

We are going to go through the installation process, but his website has instructions on how to install the stata kernel, as well as some more advanced techniques that would be useful for scientific computing (some of which we will talk about).

### Installing the `stata` kernel in Jupyter 

Go to `Anaconda Navigator` and start a new Jupyter Lab Instance.

In the first code cell, type:

```
!pip install stata_kernel
!python -m stata_kernel.install
```

### Install `stata_kernel` through command-line

#### Checking if ```pip``` is installed

In order to install the Stata kernel, we need to use ```pip```, a Python program that hosts Python programs (that's so meta). To do this, go to *Anaconda Prompt* (which I mentioned before) and type:

``` 
pip --help
```

If you get output from the ```pip``` command, you're GREAT!

If this is your first foray into using a command-line, congratulations, you are now a HackerPerson.

![alt text](http://peroty.com/blog/wp-content/uploads/2015/06/HACKERMAN.png "You did it!")

**Note for Windows Users**: Please follow the steps in [https://www.stata.com/automation/#install](https://www.stata.com/automation/#install) to register your Stata with your computer before installing. 

After this, in the same Anaconda Prompt, you have open now, type:

```
pip install stata_kernel
python -m stata_kernel.install
```

If you get an error about needing to set your Stata path manually, please refer to [Troubleshooting](https://github.com/staaars-plus/transparent-and-reproducible-research/wiki/Troubleshooting-FAQ), on the question about your kernel always dying. After this you should be done! To check if the installation worked, go to Anaconda Navigator and open a Jupyter Notebook. In the top right corner, there will be a button for ```New``` and in the dropdown menu, you should see Stata as an option.

If you have any concerns or problems, please email us.



