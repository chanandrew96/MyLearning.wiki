# Pandas

# Format the output in print()

# Walk all files in specific directory
``` Python
import os
for dirpath,_,filenames in os.walk("DIRECTORY_PATH"):
    for f in filenames:
        if not f.endswith(".EXTENSION"):
            continue
        # Print a hr for better display
        print(u'\u2500' * 50)
        # Get full path for each file
        filename = os.path.abspath(os.path.join(dirpath, f))
        print(filename)
        break
```

# [ImageIO](https://github.com/imageio/imageio)
For handling images on Python  
## ImageIO Reference
- [Core API v2 Document](https://imageio.readthedocs.io/en/stable/reference/userapi.html)

# Augmentor
用於影像處理(增強、修改、生成)
## Augmentor Reference
- [Augmentor：影像資料增強工具庫](https://cynthiachuang.github.io/Augmentor-Image-Augmentation-Library-in-Python/)

# [Shutil](https://docs.python.org/3/library/shutil.html)
用於操作(新增、複製、移動、刪除...)檔案及資料夾的工具
## Shutil Reference
- [使用shutil模組協助複製、移動、刪除](https://jennaweng0621.pixnet.net/blog/post/403501712-%e4%bd%bf%e7%94%a8shutil%e6%a8%a1%e7%b5%84%e5%8d%94%e5%8a%a9%e8%a4%87%e8%a3%bd%e3%80%81%e7%a7%bb%e5%8b%95%e3%80%81%e5%88%aa%e9%99%a4)

# tqdm 進度條
用於顯示進度
## tqdm Reference
- [python进度条库tqdm详解](https://zhuanlan.zhihu.com/p/163613814)
- [python的Tqdm模块](https://blog.csdn.net/langb2014/article/details/54798823)

# argsparse
用於在命令行中傳入參數讓Python取得參數運行
# argparse Reference
- [argparse模块用法实例详解](https://zhuanlan.zhihu.com/p/56922793)