# Python 表格

-------------------------------------------

# 1. Excel 表格

## 1.1 基础操作

python 一般使用 openpyxl 库操作 Excel 文件，当然， pandas 也能处理 Excel 文件，但 pandas 侧重于数据处理与分析，表格文件的操作只是顺带的，而 openpyxl 注重于表格文件本身的操作，所以这里主要介绍 openpyxl 库的操作。

1. 读取文件 load_workbook \
**举个例子**
```python
from openpyxl import load_workbook

# 读取 excel 文件
wb = load_workbook("test.xlsx")

# 获取工作表
ws = wb["Sheet1"]

print(ws.max_row)
print(ws['A1'].value)
```

解释： \
上面例子中，工作表整体是无法打印的，需要获取具体单元格里面的值才能打印出来。

2. 读取表格数据

[1] 获取表格基本信息
```python
# 获取工作表名称
print(ws.title)

# 获取最大行数
print(ws.max_row)

# 获取最大列数
print(max_column)
```

[2] 获取单元格数据
```python
# 通过单元格坐标获取
print(ws['A1'].value)

# 通过行号和列号获取
print(ws.cell(row=1, column=1).value)
```

注意： \
（1）row 从1开始。 \
（2）column 从1开始。 \
（3）A1 对应于 row=1, column=1。

[3] 获取整行数据
```python
row_list = [
    cell.value
    for cell in ws[1]
]
print(row_list)
```

解释： \
工作表及单元格本身无法直接打印，需要通过内置方法获取到对应的数值后才能打印出来。 \
ws[x] 可以获取到某一行的数据。

[4] 获取整列数据
```python
# 通过指定列获取某一列的数据，并转化为字典
column_list1 = [
    cell.value
    for cell in ws['B'][1:]  # 跳过表头
]
print(column_list1)

# 通过遍历每一行的指定列的
column_list2 = []
for row in ws_read.iter_rows(min_row=header_row + 1):  # 跳过表头
    column_list2.append(row[1].value)  # 指定获取每一行中第一列的数据
print(column_list2)
```

[5] 遍历整个表格
```python
for row in ws.iter_rows(min_row=1, values_only=True): 
    print(row)  
```

解释： \
（1）如果 min_row = 2，就是跳过表头了。 \
（2）value_only 指的是只将数据传给 row，不把整个单元格 cell 传给 row。 \
（3）row 是一个元组。
