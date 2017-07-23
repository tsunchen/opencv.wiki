Welcome to the opencv wiki!

[2017-07-05]:
实验目的
1. 使用工具pyinstaller生成exe文件，从py中获取得到；
    pip install pyinstaller
2. 测试跨平台上的报错记录；
    py未见


[2017-06-29]:
opencv 与 python的整合之探究 on 20170628
目的图像实现自动比对，脱离C++的编译。。。

[2017-06-27]:
opencv-python
1. 下载opencv, 选择次优版本3.1.0
2. 解压缩opencv, 拷贝cv2.pyd(opencv/build/python/)到python的lib/site-packages
3. import cv2 
    print cv2.__version__
举例
>>> from matplotlib import pyplot as plt
>>> img = cv2.imread('e:\koala.jpg', 0)
>>> plt.imshow(img, cmap = 'gray', interpolation = 'bicubic')
<matplotlib.image.AxesImage object at 0x00000000046BC278>
>>> plt.xticks([]), plt.yticks([])
(([], <a list of 0 Text xticklabel objects>), ([], <a list of 0 Text yticklabel
objects>))
>>> plt.show()
