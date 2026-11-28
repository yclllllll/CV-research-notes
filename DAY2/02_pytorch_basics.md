# DAY2 学习记录：图像处理的基础操作

## 📝 今日学习内容
主要学习了如何在 Notebook 中读取和显示图像，并熟悉了 CV 领域最基础的三个工具库（NumPy, Matplotlib, PIL）。
- **Matplotlib**：Python 强大的绘图库，配套使用 `%matplotlib inline` 魔法命令让图像直接显示在网页中。
- **PIL**：图像处理库，使用 `from PIL import Image` 来读取本地图片。
- **NumPy 基础矩阵切片**：理解了图像本质上是一个三维数组（高、宽、通道），可以通过切片操作提取特定通道的数据。

### 💻 代码复现

```python
# 导入必要的库（基本操作）
import numpy as np
import matplotlib.pyplot as plt
from PIL import Image
%matplotlib inline

# 读取图片
img = Image.open('cat.jpg') # 填入你自己的图片名

# 转换数据类型，使 numpy 可以处理图像
img_arr = np.asarray(img)

# 显示图片大小：像素宽、高、通道（RGB）
print(img_arr.shape)

# 显示原图（显示出的图片存在坐标）
plt.imshow(img)

# 显示 R 通道并打印数组：红色越多，颜色越浅，数组数字越大（GB 同理）
plt.imshow(img_arr[:,:,0])
# 加 cmap='gray' 可以看灰度图
plt.imshow(img_arr[:,:,0], cmap='gray') 
print(img_arr[:,:,0])

# 红色通道颜色全设为 0（注意：先赋值，再显示）
img_arr[:,:,0] = 0
plt.imshow(img_arr)

```
### 🚀 实操中遇到的细节问题

- numpy 版本太低了被 Matplotlib 嫌弃，，，这时候要善用终端来更新 `pip install --upgrade numpy`，之后 `Restart Kernel` 重启一下。还有就是插入猫图片的时候要看清存在哪个位置了吧，图片和代码文件到底是不是在同一个文件夹里。

- 图片转数组后为只读，必须要.copy()一份才可以修改通道值^^

- 还有，不要在Python代码后面加分号了