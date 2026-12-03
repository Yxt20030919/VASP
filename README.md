# VASP

## VASP入门

### 1.输入文件

运行vasp必须要有的四个文件：POSCAR POTCAR INCAR KPOINTS
(集群使用msk 可以自动生成incar kpoints文件，只是部分参数需要按需求改动）

#### （1）POSCAR(position card):存原子坐标

一个简单的poscar例子

<img width="478" height="145" alt="image" src="https://github.com/user-attachments/assets/6d0a2429-5b32-4071-9ade-77936e69016c" />

每行的描述如下：

1：备注名 随意写

2：整体缩放常数。

3-6：晶格矩阵（定义晶胞长啥样，多大）。

4：原子的名称。

5：每种原子类型的原子数量。

6：（可选：选择性动力学）。

7：指定所使用的坐标系（“笛卡尔”或“直接”）。

8-x：原子的坐标。

坐标后加T 可以移动；F锁死，固定

#### （2）POTCAR(potential card):赝势文件

里面存的是原子的电子属性，把原子内层电子直接打包简化掉，告诉vasp这个原子的电子怎么作用。省算力。

我们集群中可以使用vpot.py直接生成potcar。要先确保目录里面有poscar。Potcar是根据poscar生成的。这个很方便

#### （3）INCAR:任务的说明书（非常重要。在此设定参数，以满足需求）

一个简单的INCAR例子

<img width="221" height="185" alt="image" src="https://github.com/user-attachments/assets/1205ec4a-28e6-472b-b522-99281f04bae7" />

incar的参数很多，不同的任务用不同参数。第一行system就是备注，随意起就好，自己能记住就行。

集群msk可以自动写incar，少部分参数自己改就好。后面再介绍怎么自动写incar

#### （4）KPOINTS:采样点

一个典型的的例子

<img width="115" height="74" alt="image" src="https://github.com/user-attachments/assets/97132339-3be3-471a-b92d-ecc9757f8460" />

每一行的描述如下：

1：注释，随便起名字。

2：指定 k 个网格生成类型。：0就是自动生成方案。也可以写1，2 -1等等，是需要手动的

3：伽马中心（或称蒙克霍斯特包）网格。新手就用Monkhorst-Pack 是搭配第二行的0用的

4：每个方向的细分数量。

5：可选调整网格偏移位置。

总之，vasp会先去读poscar，拿位置，再去匹配对应的赝势，然后按照k点去分布采样，最后按照你的要求，也就是incar，给的参数跑，跑到符合的精度，然后停止。 ---这一步就叫结构优化

性质相关的计算，在结构优化基础上。结构优化的目的就是调整原子位置，找到能量极小的稳定结构。

结构优化成功会显示 **“reached required accuracy”**
### 2.脚本 提交作业 查询

脚本在集群 /data/work/public/scripts 中

有两个分区 
dell ：用 job-vasp-dell.sh
和
Huawei:用 job-vasp-huawei.sh

可以拷回家目录方便使用
  
准备好四个输入文件，加上脚本，就可以提交作业进行计算了。
提交作业用sbatch命令 

sbatch +对应脚本 就可以提交

提交脚本后就会运行
可以用 squeue -u +用户名 查询运行情况

### 3.输出文件

除了上四个输入文件和脚本，运行完多出来的文件都是输出文件，有哪些输出取决于你的incar怎么设置的。其中，重要最是你的.log文件。它是日志文件

还有几个常见的是

CONTCAR（continuation card）是结构优化好得出的新原子位置，也就是新的poscar。我们要把contcar存为新poscar来用

OUTCAR (output card)输出卡片

OSZICAR 简短的摘要日志
