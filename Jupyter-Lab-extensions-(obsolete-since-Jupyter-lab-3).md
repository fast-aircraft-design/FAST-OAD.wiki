To use the FAST-OAD User Interface with Jupyter Lab 2 you have to manually install the required extensions.
Installing extensions requires to have node.js installed see [JupyterLab Documentation](https://jupyterlab.readthedocs.io/en/stable/user/extensions.html#extensions).

From your terminal run:
```
jupyter labextension install @jupyter-widgets/jupyterlab-manager --no-build
jupyter labextension install ipysheet --no-build
jupyter labextension install jupyterlab-plotly --no-build
jupyter labextension install plotlywidget --no-build
jupyter lab build
```
