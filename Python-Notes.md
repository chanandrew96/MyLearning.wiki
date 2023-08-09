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