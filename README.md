# 电商支付欺诈检测 —— 类别不平衡分类与无监督异常检测

复现LaiOffer BA Track课程案例（Class 69-71: Anomaly Detection），基于电商首次交易数据构建欺诈识别模型。

## 数据

- 来源: 课程"Case study/Data Lab"提供的 `Fraud_Data` + `IpAddress_to_Country` 两张表(本项目从公开镜像 `github.com/jkvalentine/Fraud_Detection` 获取原始CSV)
- 规模: `Fraud_Data.csv` 151,112条首次交易记录,11列,欺诈占比9.36%；`IpAddress_to_Country.csv` 138,846条IP区间记录
- 使用前请自行获取数据并放至 `data/`(数据文件不纳入版本控制)

## 任务

1. 根据数字IP确定每个用户所在国家(表连接)
2. 建模预测首次交易是否欺诈，权衡假阳性/假阴性代价
3. 从用户特征角度(非数学角度)解释模型预测逻辑
4. 讨论基于预测结果的产品化决策(实时审批/拒绝)

## 方法(计划中)

- 探索性分析: IP-国家join、字段分布、欺诈占比/类别不平衡程度
- 基线分类建模: 不做不平衡处理的多模型对比
- 不平衡处理对比: down-sampling / up-sampling / SMOTE / class weight
- 无监督异常检测: K-means
- 模型解释与产品决策讨论

## 环境

```
python -m venv venv
venv\Scripts\pip install -r requirements.txt
```

## 运行

```
jupyter lab notebooks/
```
