# NLP

## SpaCy
### Run SpaCy on GPU
#### Pre-install
Go to [Install SpaCy](https://spacy.io/usage) and select your Hardware - GPU CUAD version  
You should get the install command like `pip install -U spacy[cuda92]`  
If you don't know which CUAD version using, use command `nvcc --version` to check  
Or you can check the installed version on `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA` in Windows  

#### Runtime
```python
import spacy
spacy.prefer_gpu()
nlp_model = spacy.load("en_core_web_sm")
```

## HanLP
### Run on GPU
Seems there are no setting or validation for checking HanLP running on GPU  
[怎么查看GPU是否成功使用](https://github.com/hankcs/HanLP/issues/1406)  


## Troubleshoot
### ModuleNotFoundError: No module named 'pip'
```console
python -m ensurepip
python -m pip install --upgrade pip
```

## Reference
[Windows查看CUDA版本](https://blog.csdn.net/huplion/article/details/80919579)  
[Compare runtimes of spaCy NER pipelines using CPU and GPU](https://github.com/BlueBrain/Search/issues/337)  
[spaCy - Getting Started](https://www.tutorialspoint.com/spacy/spacy_getting_started.htm)  
[解决 ModuleNotFoundError: No module named 'pip'](https://blog.csdn.net/wwangfabei1989/article/details/80107147)  
