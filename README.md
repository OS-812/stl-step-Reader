# stl-step-Reader
一、启动
解压整个文件夹到可写目录。推荐 Windows 64 位、Python 3.12 64 位，安装 Python 时包含 pip、Tcl/Tk 并添加到 PATH。
首次联网双击 1_install.bat，看到 Ready 后按键关闭。它会在此目录建立单独的 .venv。
双击 2_open.bat，点击「打开模型…」。也可把模型拖到 2_open.bat 上。
如果当前 Python 已装 numpy、matplotlib 和 trimesh，可跳过安装直接运行 python model_reader.py 看 STL。STEP/STP 另需 cadquery。

离线安装
请在与离线电脑相同的 Windows 架构及 Python 小版本的联网电脑上解压，在文件夹地址栏输入 cmd，回车。使用 Python 3.12 时运行
py -3.12 -m pip download --only-binary=:all: -r requirements.txt -d wheels
下载成功后将包含 wheels 的目录复制到离线电脑，不要复制 .venv。离线电脑需已安装相同版本 Python，再双击 1_install.bat。压缩包不含 Python 或依赖安装包。安装完成后查看模型无需网络。

二、先用示例核对
1. examples/lens.step 是直径 50 mm、总高 4 mm 的示例镜片。在测试环境中面 0 为球面 SPHERE，1 为圆柱侧壁 CYLINDER，2 为底面 PLANE。点击列表对应行，默认仅显示所选面。取消「只显示所选面」后，橙色高亮会在最前方绘制，背面也可见。旋转和单独查看以确认位置。面形心不一定落在曲面上。
2. examples/disk.stl 来自原扫描项目，是另一张直径 50 mm 的曲面。选毫米倍率 1，应显示 50 × 50 × 2.8409 mm。STL 只有三角网格，程序将它作为整体，无法按 CAD 面号选面。大模型会抽样显示，预览可能有空隙。
3. 两个样例不是同一个模型。请用已知尺寸核对真实模型单位和方向。左键拖动旋转，右键拖动缩放，点击「恢复视角」复位。读入大型装配可能需要较多内存和时间，优先打开单个工件。
