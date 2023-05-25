# Deep Learning
Deep Learning is a part of AI, which is insupervised learning  
## Framework
- PyTorch
- Tensorflow 
- Theano
- Keras
- Dynet

### PyTorch

### Tensorflow
#### TensorFlow中可用的類型(DType)
當我們新建一個Tensor物件時若沒有定義其所用的dtype，TensorFlow會自動選取一個最合適的dtype使用  
除了常用的`floats`和`ints`以外還有多種可用的類型:
- Complex Numbers
- Strings

#### TensorFlow中Tensor的形狀 (Shapes)
基本概念可參考[前文](https://github.com/chanandrew96/MyLearning/wiki/2023---AI-ML#tensor%E7%9A%84%E5%9E%8B%E6%85%8Bshapes)  
若我們需要進行可視化或建立相關的圖表時，我們可以使用`tf.rank`和`tf.shape`來取得Tensor物件(Object)  
``` Python
# For return with Tensor Object
print("Number of axes:", tf.rank([YOUR_TENSOR]))
print("Shape of tensor:", tf.shape([YOUR_TENSOR]))
```  
另外有一些非長方體型的Tensor:  
- Ragged Tensors  
- Sparse Tensors  

#### 其他功能在TensorFlow中的實現
- Tensor的運算和比較(Basic Math & Ops)
- 索引(Indexing)
- 重塑Tensor形狀(Manipulating/Reshaping Tensor)
詳細的運算和結果可以參考[CoLab/ipynb的結果][CoLab Tutorial]  


## References
[PyTorch - Python Deep Learning Neural Network API](https://deeplizard.com/learn/video/AiyK0idr4uM)  




[CoLab Tutorial]: Tensorflow/Tensorflow_Basic_Tutorial.ipynb  