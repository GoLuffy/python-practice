# Python 数据分析日常练习

![Python Version](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas Version](https://img.shields.io/badge/Pandas-Latest-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

这是我的 Python 数据分析日常练习仓库，主要用于记录学习过程中的代码实践、数据处理操作以及日常踩坑总结。目前主要侧重于使用 `Pandas` 进行数据清洗与探索性分析。

## 📂 目录结构

```text
├── pandas_practice.py    # Pandas 数据处理核心练习代码
├── penguins.csv          # 练习使用的企鹅数据集 (Palmer Penguins)
├── requirements.txt      # 项目依赖的第三方包列表
├── .gitignore            # Git 忽略文件配置
└── README.md             # 项目说明文档
```

## 🛠️ 环境依赖

本项目基于 Python 3.x 开发。为了避免环境冲突，建议使用虚拟环境（如 `venv` 或 `conda`）运行。

**1. 创建并激活虚拟环境 (可选)**
```bash
# Windows
python -m venv venv
.\venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

**2. 一键安装依赖**
```bash
pip install -r requirements.txt
```

## 🚀 如何运行

确保当前工作目录在项目根目录下，直接使用 Python 运行对应的脚本：

```bash
python pandas_practice.py
```

## 📝 学习进度 & 知识点记录

### 待办 / 计划中 (To-Do)
- [ ] 检查数据 
- [ ] 清洗演示 
- [ ] 分组统计 
- [ ] 长宽表转换 
- [ ] 透视报表
- [ ] 绘图
- [ ] 导出与核验 


## 📊 数据集说明

本项目使用的 `penguins.csv` 是著名的 **Palmer Penguins** 数据集，它常常被作为替代 Iris 数据集的入门级数据分析数据集。
*   **数据来源**: [GitHub - allisonhorst/palmerpenguins](https://github.com/allisonhorst/palmerpenguins)
*   **包含字段**: 企鹅物种 (`species`)、岛屿 (`island`)、喙长 (`bill_length_mm`)、体重 (`body_mass_g`) 等 8 个字段。

## 📄 许可证

本项目仅供个人学习练习使用，遵循 [MIT](https://choosealicense.com/licenses/mit/) 许可证。