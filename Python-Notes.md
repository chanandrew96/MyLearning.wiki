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

