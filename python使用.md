### 预备知识

#### anaconda的使用

##### 创建新的python环境：

```
conda create --name myenv python=3.9
```

##### 切换环境：

```
conda activate myenv
```

##### 回到默认环境：

```
conda deactivate
```

##### 安装包：

```
conda install numpy pandas matplotlib
```

##### 卸载包：

```
conda remove numpy
```

**列出conda环境：**

```
conda info --envs
```



#### 包管理：

在python中运行pip，在命令的前方加一个！

##### 指定版本号更新包

```
pip install package_name==新的版本号
```

##### 将包更新到最新版本

```
pip install --upgrade package_name
```

##### 删除

```
pip uninstall <package_name>
```

##### 列出已经下载的包

```
pip list
```

##### 显示包的详细信息

```
pip show <package_name>
```



#### 数据处理：

##### 创建数据文件：

```python
import os
import pandas as pd
import numpy as np 

# 创建数据文件
os.makedirs(os.path.join('..', 'data'), exist_ok=True)
data_file = os.path.join('..', 'data', 'house_tiny.csv')
with open(data_file, 'w') as f:
    f.write('NumRooms,Alley,Price\n')  # 列名
    f.write('NA,Pave,127500\n')  # 每行表示一个数据样本
    f.write('2,NA,106000\n')
    f.write('4,NA,178100\n')
    f.write('NA,NA,140000\n')
    
# 读取数据
data = pd.read_csv(data_file)
print("原始数据:\n", data)

# 分割输入特征 (inputs) 和输出标签 (outputs)
inputs, outputs = data.iloc[:, 0:2], data.iloc[:, 2]
print("\n原始 inputs:\n", inputs)

```

##### 修正缺失值填充方法

```python
# 识别数值列和非数值列
# select_dtypes(include=np.number) 选择所有数值类型的列
numeric_cols = inputs.select_dtypes(include=np.number).columns
# select_dtypes(exclude=np.number) 选择所有非数值类型的列
non_numeric_cols = inputs.select_dtypes(exclude=np.number).columns

# 填充数值列的缺失值：使用该列的平均值
if len(numeric_cols) > 0:
    # 计算数值列的平均值
    numeric_means = inputs[numeric_cols].mean()
    # 使用平均值填充数值列的缺失值
    inputs[numeric_cols] = inputs[numeric_cols].fillna(numeric_means)
    print("\n填充数值列缺失值后的 inputs (部分):\n", inputs[numeric_cols])
    
# 填充非数值列的缺失值：使用该列的众数 (mode)
if len(non_numeric_cols) > 0:
    for col in non_numeric_cols:
        # mode() 返回的是一个 Series，即使只有一个众数，所以取索引 [0]
        col_mode = inputs[col].mode()[0]
        inputs[col] = inputs[col].fillna(col_mode)
    print("\n填充非数值列缺失值后的 inputs (部分):\n", inputs[non_numeric_cols])
 
#对非数值列的缺失值或使用dummy独热向量
inputs = pd.get_dummies(inputs, dummy_na=True)
print(inputs)
```

##### 转换为张量格式：

```python
import torch
#从pandas格式先转换为numpy，再从numpy转化为tensor
X = torch.tensor(inputs.to_numpy(dtype=float))
y = torch.tensor(outputs.to_numpy(dtype=float))
X, y
```

##### 另一个数据处理的例子

```python
import os
import pandas as pd
import numpy as np
import torch # 导入 PyTorch 库用于创建张量

# --- 1. 创建包含更多行和列的原始数据集 ---
# 创建一个模拟的数据目录
os.makedirs(os.path.join('..', 'larger_data'), exist_ok=True)
larger_data_file = os.path.join('..', 'larger_data', 'larger_dataset.csv')

# 生成更多的模拟数据
data_dict = {
    'Feature1': np.random.rand(100) * 100, # 数值特征
    'Feature2': np.random.randint(0, 50, 100), # 整数特征
    'Category1': np.random.choice(['A', 'B', 'C', np.nan], 100, p=[0.4, 0.3, 0.2, 0.1]), # 分类特征，包含缺失值
    'Category2': np.random.choice(['X', 'Y', np.nan, np.nan], 100, p=[0.4, 0.3, 0.3, 0]), # 分类特征，包含较多缺失值
    'Feature3': np.random.randn(100) * 10, # 数值特征
    'Feature4': np.random.rand(100) * 50 + 20, # 数值特征
    'Category3': np.random.choice(['Red', 'Blue', 'Green', 'Yellow'], 100, p=[0.25, 0.25, 0.25, 0.25]), # 分类特征，无缺失值
    'Target': np.random.rand(100) * 1000 # 目标变量
}

# 故意在 Feature1 和 Feature3 中引入一些 NaN，并确保 Category2 有最多 NaN
data_dict['Feature1'][np.random.choice(100, 15, replace=False)] = np.nan # Feature1 约 15% 缺失
data_dict['Feature3'][np.random.choice(100, 20, replace=False)] = np.nan # Feature3 约 20% 缺失
# Category1 约 10% 缺失 (通过 choice 的 p 参数控制)
# Category2 约 30% 缺失 (通过 choice 的 p 参数控制) - 这是缺失最多的列

larger_df = pd.DataFrame(data_dict)

# 将 DataFrame 写入 CSV 文件
larger_df.to_csv(larger_data_file, index=False)

print("--- 原始数据集创建成功 ---")
print(f"数据集路径: {larger_data_file}")
print(f"数据集形状 (行数, 列数): {larger_df.shape}")
print("\n原始数据集前5行:\n", larger_df.head())
print("\n原始数据集各列缺失值数量:\n", larger_df.isnull().sum())

# --- 2. 删除缺失值最多的列 ---

# 计算每列的缺失值数量
missing_counts = larger_df.isnull().sum()

# 找到缺失值数量最多的列的名称
# idxmax() 方法返回最大值的索引，在这里就是列名
column_to_drop = missing_counts.idxmax()

print(f"\n--- 删除缺失值最多的列 ---")
print(f"缺失值最多的列是: '{column_to_drop}' (缺失 {missing_counts[column_to_drop]} 个值)")

# 删除该列
processed_df = larger_df.drop(columns=[column_to_drop])

print(f"\n删除列后数据集形状 (行数, 列数): {processed_df.shape}")
print("\n删除列后数据集前5行:\n", processed_df.head())
print("\n删除列后数据集各列缺失值数量:\n", processed_df.isnull().sum())


# --- 处理剩余的缺失值 (可选，但通常需要) ---
# 这里我们像之前一样，对数值列用平均值填充，对分类列用众数填充

print("\n--- 处理剩余的缺失值 ---")

# 识别数值列和非数值列
numeric_cols = processed_df.select_dtypes(include=np.number).columns
non_numeric_cols = processed_df.select_dtypes(exclude=np.number).columns

print(f"\n剩余数值列: {list(numeric_cols)}")
print(f"剩余非数值列: {list(non_numeric_cols)}")

# 填充数值列的缺失值：使用该列的平均值
if len(numeric_cols) > 0:
    numeric_means = processed_df[numeric_cols].mean()
    processed_df[numeric_cols] = processed_df[numeric_cols].fillna(numeric_means)
    print("\n填充数值列缺失值后的数据集 (部分):\n", processed_df[numeric_cols].head())

# 填充非数值列的缺失值：使用该列的众数 (mode)
if len(non_numeric_cols) > 0:
    for col in non_numeric_cols:
        # 检查列是否还有缺失值需要填充
        if processed_df[col].isnull().any():
            # mode() 返回的是一个 Series，即使只有一个众数，所以取索引 [0]
            # 如果列全为 NaN，mode() 可能为空，需要额外处理。这里假设至少有一个非 NaN 值。
            col_mode = processed_df[col].mode()[0]
            processed_df[col] = processed_df[col].fillna(col_mode)
    print("\n填充非数值列缺失值后的数据集 (部分):\n", processed_df[non_numeric_cols].head())

print("\n--- 缺失值处理完成 ---")
print("\n处理后数据集各列缺失值数量:\n", processed_df.isnull().sum())
print("\n处理后数据集前5行:\n", processed_df.head())

# --- 3. 将预处理后的数据集转换为张量格式 ---

# 在转换为张量之前，通常需要对分类列进行独热编码等数值化处理
# 这里我们对剩余的分类列进行独热编码
print("\n--- 对分类列进行独热编码 ---")
# 注意：如果 Category1 或 Category3 在填充后还有非数值类型，这里会被编码
processed_df_encoded = pd.get_dummies(processed_df, dummy_na=False) # dummy_na=False 因为我们已经填充了缺失值

print(f"\n独热编码后数据集形状 (行数, 列数): {processed_df_encoded.shape}")
print("\n独热编码后数据集前5行:\n", processed_df_encoded.head())


# 将处理并编码后的 DataFrame 转换为 NumPy 数组
numpy_array = processed_df_encoded.values

print(f"\n--- 转换为 NumPy 数组 ---")
print(f"NumPy 数组形状: {numpy_array.shape}")
print("\nNumPy 数组前5行:\n", numpy_array[:5])
print(f"NumPy 数组数据类型: {numpy_array.dtype}")


# 将 NumPy 数组转换为 PyTorch 张量
# 可以指定数据类型，例如 torch.float32
tensor_data = torch.tensor(numpy_array, dtype=torch.float32)

print(f"\n--- 转换为 PyTorch 张量 ---")
print(f"PyTorch 张量形状: {tensor_data.shape}")
print("\nPyTorch 张量前5行:\n", tensor_data[:5])
print(f"PyTorch 张量数据类型: {tensor_data.dtype}")

```

#### 线性代数：

##### 降维：

```
x = np.arange(4)
x, x.sum()
#默认情况下，调用求和函数会沿所有的轴降低张量的维度，使它变为一个标量
```

指定轴降维：

```
A_sum_axis0 = A.sum(axis=0)
```

##### 非降维求和：

```
sum_A = A.sum(axis=1, keepdims=True)
```

##### 矩阵乘法：

```
B = torch.ones(4, 3)
torch.mm(A, B)
```

##### 矩阵向量积：

```
A.shape, x.shape, torch.mv(A, x)
```

##### 点积：

```
y = torch.ones(4, dtype = torch.float32)
x, y, torch.dot(x, y)
```

##### L1范数：

```
torch.abs(u).sum()
```

##### L2范数：

```
u = torch.tensor([3.0, -4.0])
torch.norm(u)
```



#### 可视化：

```python
import numpy as np
import torch
import matplotlib.pyplot as plt # 直接导入 matplotlib.pyplot as plt
from matplotlib_inline import backend_inline # 导入 backend_inline

# 移除对 d2l 的依赖，直接使用 plt
# from d2l import torch as d2l # 这行不再需要，并且可能导致 ValueError

# 从 plot_functions_explanation 复制的辅助函数 (确保这些函数在环境中可用)
# 辅助函数 plot 的定义 (为了代码完整性，再次包含)
def use_svg_display():
    """使用svg格式在Jupyter中显示绘图"""
    backend_inline.set_matplotlib_formats('svg')

def set_figsize(figsize=(3.5, 2.5)):
    """设置matplotlib的图表大小"""
    use_svg_display()
    # 修正：直接使用 plt.rcParams
    plt.rcParams['figure.figsize'] = figsize

def set_axes(axes, xlabel, ylabel, xlim, ylim, xscale, yscale, legend):
    """设置matplotlib的轴"""
    axes.set_xlabel(xlabel)
    axes.set_ylabel(ylabel)
    axes.set_xscale(xscale)
    axes.set_yscale(yscale)
    axes.set_xlim(xlim)
    axes.set_ylim(ylim)
    if legend:
        axes.legend(legend)
    axes.grid()

def plot(X, Y=None, xlabel=None, ylabel=None, legend=None, xlim=None,
         ylim=None, xscale='linear', yscale='linear',
         fmts=('-', 'm--', 'g-.', 'r:'), figsize=(3.5, 2.5), axes=None):
    """绘制数据点"""
    if legend is None:
        legend = []

    set_figsize(figsize)
    # 修正：直接使用 plt.gca()
    axes = axes if axes else plt.gca()

    # 如果X有一个轴，输出True
    def has_one_axis(X):
        return (hasattr(X, "ndim") and X.ndim == 1 or isinstance(X, list)
                and not hasattr(X[0], "__len__"))

    if has_one_axis(X):
        X = [X]
    if Y is None:
            # 如果 Y 没有提供，则认为 X 包含了要绘制的所有 y 值，而 x 值是默认的索引
            X, Y = [[]] * len(X), X
    elif has_one_axis(Y):
        Y = [Y]

    # 确保 X 和 Y 的系列数量匹配
    if len(X) != len(Y):
        # 如果 X 的系列数量少于 Y，则重复 X 的系列以匹配 Y 的数量
        if len(X) == 1:
             X = X * len(Y)
        else:
             # 如果 X 的系列数量多于 1 但不等于 Y 的数量，可能存在问题，这里简单处理
             # 实际应用中需要根据具体情况判断如何匹配
             print("警告: X 和 Y 的系列数量不匹配，且 X 的系列数量 > 1.")
             # 可以选择报错或采取其他匹配策略
             pass


    axes.cla() # 清除当前 Axes 对象上的所有内容

    # 绘制曲线
    for x_data, y_data, fmt in zip(X, Y, fmts):
        if len(x_data) > 0: # 如果提供了 x 数据
            axes.plot(x_data, y_data, fmt)
        else: # 如果没有提供 x 数据，使用 y 数据的索引作为 x
            axes.plot(y_data, fmt)

    # 设置坐标轴属性
    set_axes(axes, xlabel, ylabel, xlim, ylim, xscale, yscale, legend)


# --- 修正后的梯度计算和绘图 ---

# 定义函数 f(x) - 这里我们仍然保留这个函数结构，但内部使用 PyTorch 操作
def f_torch(x_tensor):
  # 使用 PyTorch 的 sin 函数，确保计算图被跟踪
  res = torch.sin(x_tensor);
  return res;

# 生成 x 值 (NumPy数组，用于生成张量和绘图)
x_np = np.arange(0, 10, 0.1)

# 将 NumPy 数组转换为 PyTorch 张量，并设置 requires_grad=True
# 这是我们需要计算梯度的张量
z = torch.tensor(x_np, requires_grad=True)

# 使用 PyTorch 函数计算 y
# 现在 y 是通过对张量 z 进行 torch.sin() 操作得到的，它会有一个 grad_fn
# 关键修正：直接使用 f_torch(z) 的结果，不再用 torch.tensor() 包裹
y = f_torch(z)

# 因为 y 是通过对一个 requires_grad=True 的张量 z 进行操作得到的，
# 并且我们计算的是 y 对 z 的梯度，y 的形状与 z 相同（不是标量）。
# 直接调用 y.backward() 会报错。
# 我们需要计算 y 中每一个元素对 z 中每一个元素的梯度（雅可比矩阵），
# 或者计算一个标量（如 y 的总和）对 z 的梯度。
# 通常我们计算的是一个标量损失对参数的梯度。
# 在这里，为了演示梯度计算，我们计算 y 的总和对 z 的梯度。
y_sum = y.sum()
y_sum.backward() # <--- 修正：对 y 的总和进行反向传播

# 或者，如果您想计算 y 对 z 的“伪梯度” (每个元素自己的导数)，
# 可以对 y 调用 backward 并提供一个全为 1 的张量作为 gradient 参数。
# 这是计算雅可比矩阵与全1向量的乘积，结果是每个元素对对应输入的导数。
# sin(x) 对 x 的导数是 cos(x)。
# 如果 y = [sin(x0), sin(x1), ...], z = [x0, x1, ...]
# 那么 dy_i / dx_i = cos(x_i)
# 使用 y.backward(torch.ones_like(y)) 会得到一个张量，其元素为 cos(x_i)

# 梯度存储在 z.grad 中
z_grad = z.grad

print(f"原始 NumPy x: {x_np[:5]}")
print(f"PyTorch 张量 z (requires_grad={z.requires_grad}): {z[:5]}")
print(f"PyTorch 张量 y (通过 torch.sin(z) 计算): {y[:5]}")
print(f"y 的 grad_fn: {y.grad_fn}") # 现在 y 应该有 grad_fn 了
print(f"z 的梯度 z.grad: {z_grad[:5]}")

# 理论上，sin(x) 的导数是 cos(x)。
# 对于 y = sum(sin(x_i))，dy/dx_j = cos(x_j)。
# 所以 z.grad 应该接近 cos(x_np)。
print(f"理论梯度 (cos(x_np)): {np.cos(x_np)[:5]}")
print(f"计算梯度是否接近理论梯度: {torch.allclose(z_grad, torch.cos(z))}") # 检查计算梯度是否接近 cos(z)


# 使用 plot 函数绘制图形
# 绘制 y (sin(x)) 和 z.grad (cos(x))
# plot 函数需要 NumPy 数组或列表作为输入，所以我们将 PyTorch 张量转回 NumPy
plot(x_np, [y.detach().numpy(), z_grad.numpy()],
     'x', 'y / grad',
     legend=['$sin(x)$', '$d(sum(sin(x)))/dx = cos(x)$'],
     xlim=[0, 10], ylim=[-1.5, 1.5]) # 调整范围以适应 sin 和 cos 的值

```

#### 自动微积分：

```
x = torch.arange(4.0)
x.requires_grad_(True)  # 等价于x=torch.arange(4.0,requires_grad=True)
y = 2 * torch.dot(x, x)
y.backward()
x.grad #输出各个分量对y求导后对值

```

##### 非标量变量的反向传播：指定维度

```
# 对非标量调用backward需要传入一个gradient参数，该参数指定微分函数关于self的梯度。
# 本例只想求偏导数的和，所以传递一个1的梯度是合适的
x.grad.zero_()
y = x * x
# 等价于y.backward(torch.ones(len(x)))
y.sum().backward()
x.grad
```

##### 分离计算，分离后的变量不再看作由别的变量组成

```
x.grad.zero_()
y = x * x
u = y.detach()
z = u * x

z.sum().backward()
x.grad == u
```

#### 概率：

生成并抽样

```
%matplotlib inline
import torch
from torch.distributions import multinomial
fair_probs = torch.ones([6]) / 6
multinomial.Multinomial(1, fair_probs).sample()
```

