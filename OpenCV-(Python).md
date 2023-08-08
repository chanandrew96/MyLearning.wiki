# Contours
For finding contours on image, we need to remove the noise as possible. Below are some common way to pre-process the image  

## Pre-processing Steps
  1. [Read your image](#Read-Your-Image)
  2. [To GrayScale](#To-GrayScale)
  3. [Image Blurring (Image Smoothing)](#Image-Blurring-Image-Smoothing)

### Read your image
Before processing with the image, you will need to read the image using OpenCV  
``` Python
img = cv2.imread(img_path, cv2.IMREAD_UNCHANGED)
```
We use `cv2.IMREAD_UNCHANGED` here to keep data same as source file, or you may use/ignore the parameter here  
You may use `cv2.IMREAD_GRAYSCALE` to perform the grayscale conversion, but quote from [OpenCV Notes](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga288b8b3da0892bd651fce07b3bbd3a56), the result may be difference from using the cvtColor function  
> When using IMREAD_GRAYSCALE, the codec's internal grayscale conversion will be used, if available. Results may differ to the output of [cvtColor()](https://docs.opencv.org/3.4/d8/d01/group__imgproc__color__conversions.html#ga397ae87e1288a81d2363b61574eb8cab)

### To GrayScale
Since most functions expected with grayscale image, we need to convert the image into grayscale at the first step.  
``` Python
img_grey = cv2.cvtColor(img,cv2.COLOR_BGR2GRAY)
```

### Image Blurring (Image Smoothing)
Next step, we remove noise and decrease the acutance & sharpness to prevent unnecessary information  
[Smoothing Images tutorial from OpenCV](https://docs.opencv.org/4.x/d4/d13/tutorial_py_filtering.html)  
#### Gaussian Blur (高斯平滑)
Calling [cv.GaussianBlur](https://docs.opencv.org/4.x/d4/d86/group__imgproc__filter.html#gaabe8c836e97159a9193fb0b11ac52cf1)  
Kernel size must be odd  
圖像上的每一個像素點都會根據Kernel的大小重新計算出新的像素值，如果Kernel的大小為3x3，則會以包圍像素點的共8個像素點計算 ([Reference](http://www.juzicode.com/opencv-python-blur-medianblur/))  
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/564b0b2e-40a6-4af0-9cb2-6f37d181bef0)  
> Highly effective in removing Gaussian noise from an image  
``` Python
blur = cv.GaussianBlur(img,(5,5),0)
```
#### Median Blurring (中值平滑)
Calling [cv.medianBlur](https://docs.opencv.org/4.x/d4/d86/group__imgproc__filter.html#ga564869aa33e58769b4469101aac458f9)  
滑動窗口/Kernel size must be odd  
Median Blurring會排序滑動窗口的像素點，然後取其中間值作為新的像素值  
> Highly effective against salt-and-pepper noise in an image  
``` Python
median = cv.medianBlur(img,5)
```
#### Bilateral Filtering (雙邊濾波器)
Calling [cv.bilateralFilter](https://docs.opencv.org/4.x/d4/d86/group__imgproc__filter.html#ga9d7064d478c95d60003cf839430737ed)
>The Gaussian function of space makes sure that only nearby pixels are considered for blurring, while the Gaussian function of intensity difference makes sure that only those pixels with similar intensities to the central pixel are considered for blurring  
Preserves the edges since pixels at edges will have large intensity variation  
``` Python
blur = cv.bilateralFilter(img,9,75,75)
```
