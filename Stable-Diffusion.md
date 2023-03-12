#Stable Diffusion
## Windows with AMD GPU
Stable Diffusion will check if GPU available, if your using AMD, remember to disable the checking in lauch.py  
```python
# Search for 'COMMANDLINE_ARGS'
os.environ['COMMANDLINE_ARGS'] = "--skip-torch-cuda-test"
...
commandline_args = os.environ.get('COMMANDLINE_ARGS', "--skip-torch-cuda-test")
```
