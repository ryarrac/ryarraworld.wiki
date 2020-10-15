It is possible to use either **jupyterlab** or **jupyter notebook**

Install Jupyter lab

`pip3 install jupyterlab`

or

`pip install jupyterlab`

***
Install Jupyter Notebook

`pip3 install notebook`

or

`pip install notebook`

***

Launching Jupyter Lab or Jupyter Notebook

In Command prompt, move into the desired directory.

`cd Downloads/Jupyter`

To launch Jupyter Lab:

`jupyter-lab`

To launch Jupyter Notebook:

`jupyter Notebook` 

It should directly lead to Jupyter Lab or Notebook in the default web browser. Else, follow the link provided in the command prompt. 

![image](https://user-images.githubusercontent.com/70011262/96062962-a47d3980-0ee2-11eb-9d11-e3d1150a523a.png)

In the above image the link (URL) is: `http://localhost:8888/?token=d9d7b0631b4b824eca4b47e70bc459e2334b2e4e612a9c02`
***

Use Jupyter Lab as a server

Run the following command:

`jupyter lab --no-browser --ip="0.0.0.0"`

![image](https://user-images.githubusercontent.com/70011262/96067118-bcee5380-0ee4-11eb-9ef7-a2cd60cc5f96.png)

Now by following the link highlighted in the image, Jupyter Lab can be accessible from other machines. 