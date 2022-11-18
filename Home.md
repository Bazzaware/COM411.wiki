# Welcome to the COM411 wiki!

[Markdown Cheatsheet][markdown]

### Conda Notes
[Conda Cheatsheet][conda]
* Get a list of all my environments, active
environment is shown with *
```
conda env list
```
* Create a new environment named py39, install Python 3.9.13
```
conda create --name py39 python=3.9.13
```
* Activate the new environment to use it
```
WINDOWS: activate py39
LINUX, macOS: source activate py39
```
* Make and exact copy of an environment
```
conda create --clone py39 --name py39-2
```
* List all packages and versions installed in active environment
```
conda list
```
* List the history of each change to the current environment
```
conda list --revisions
```
* Restore environment to a previous revision
```
conda  install --revision 2
```
* Save environment to a text file
```
conda list --explicit > bio-env.txt
```
* Delete and environment and everything in it.
```
conda env remove --name py39
```
* Install a new package (Jupyter Notebook)
in the active environment
```
conda install jupyter
```
* Install a package to a named environment
```
conda install --name bio-env toolz
```

[markdown]:"https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
[conda] : "https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf"