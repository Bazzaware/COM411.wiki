# Welcome to the COM411 wiki!

[Markdown Cheatsheet][markdown]

### Conda Notes
[Conda Cheatsheet][conda]
* Create a new environment named py35, install Python 3.5
```
conda create --name py35 python=3.5
```
* Activate the new environment to use it
```
WINDOWS: activate py35
LINUX, macOS: source activate py35
```
* Make and exact copy of an environment
```
conda create --clone py35 --name py35-2
```
* Delete and environment and everything in it.
```
conda env remove --name bio-env
```
* Install a new package (Jupyter Notebook)
in the active environment
```
conda install jupyter
```

[markdown]:"https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
[conda]:"https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf"