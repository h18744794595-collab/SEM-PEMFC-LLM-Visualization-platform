# SEM-PEMFC-LLM Visualization Platform

**Research Edition V1.0.2 · 研究专用版 V1.0.2**

SEM-PEMFC-LLM is an LLM-assisted visualization platform for proton exchange membrane fuel cell steady-state electrochemical modeling. It integrates candidate-model generation, ICCO parameter identification, structure–parameter joint evaluation, confidence assessment, result interpretation, model recommendation, and reusable code export.

SEM-PEMFC-LLM研究专用版面向质子交换膜燃料电池稳态电化学建模，集成候选模型自动生成、ICCO参数辨识、结构–参数联合评价、结果可信度分析、模型推荐，以及Python、MATLAB和Simulink代码导出。

---

## Interface Preview / 界面预览

### Chinese Interface / 中文主界面

![Chinese interface](docs/images/main-interface-cn.png)

### English Interface / 英文主界面

![English interface](docs/images/main-interface-en.png)

### Model Identification Results / 模型辨识结果

![Model identification results](docs/images/result-interface.png)

### LLM Result Interpretation / LLM结果解释

![LLM result interpretation](docs/images/result-interpretation.png)

---

## Main Capabilities / 主要功能

### English

- Constrained generation of interpretable PEMFC candidate models
- ICCO-based seven-parameter identification
- Accuracy-optimal, interpretability-preferred, and accuracy–interpretability balanced recommendations
- Scale-aware confidence assessment based on normalized voltage errors
- Residual-distribution and polarization-loss decomposition
- Parameter-boundary and sensitivity analysis
- Local and cloud OpenAI-compatible LLM interfaces
- Python, MATLAB, and Simulink model export
- Signed release manifest and integrity self-test
- Sanitized and reproducible result archives

### 中文

- 可解释PEMFC候选模型的约束自动生成
- 基于ICCO的七参数辨识
- 精度最优、可解释性较优和精度–可解释性平衡推荐
- 基于单电池归一化误差的结果可信度评价
- 残差分布与极化损失分解
- 参数边界与参数敏感性分析
- 支持LM Studio、Ollama及OpenAI兼容接口
- Python、MATLAB和Simulink模型代码导出
- 发布文件签名与完整性校验
- 脱敏且可复现的结果归档

---

## Download / 下载

Download the latest Windows installer from:

**[Latest Release](https://github.com/h18744794595-collab/SEM-PEMFC-LLM-Visualization-platform/releases/latest)**

Recommended files:

```text
SEM_PEMFC_LLM_Research_Edition_Setup_V1.0.2.exe
SHA256SUMS_V1.0.2.txt
```

下载后，建议使用`SHA256SUMS_V1.0.0.txt`核对安装程序的SHA-256摘要。

---

## System Requirements / 系统要求

- Windows 10 or Windows 11, 64-bit
- No separate Python installation is required
- No separate MATLAB installation is required for normal software operation
- MATLAB is required only when running exported MATLAB or Simulink models
- LM Studio or Ollama is optional
- Cloud LLM services require an OpenAI-compatible API endpoint
- Remote API services carrying credentials should use HTTPS

中文说明：

- 支持64位Windows 10或Windows 11
- 软件运行不需要单独安装Python
- 软件本体运行不需要单独安装MATLAB
- 仅在运行导出的MATLAB或Simulink模型时需要MATLAB
- LM Studio和Ollama属于可选组件
- 云端大模型需提供OpenAI兼容接口
- 携带API Key的远程接口应使用HTTPS

---

## Installation / 安装

### English

1. Open the latest Release page.
2. Download:

   ```text
   SEM_PEMFC_LLM_Research_Edition_Setup_V1.0.0.exe
   ```

3. Run the installer.
4. The preferred installation directory is:

   ```text
   D:\Program Files\SEM-PEMFC-LLM
   ```

5. The installation directory can be changed during setup.
6. Launch the software from the desktop or Start menu shortcut.

### 中文

1. 打开最新版Release页面。
2. 下载V1.0.0安装程序。
3. 双击安装程序并按照安装向导操作。
4. 当计算机存在D盘时，默认优先安装至：

   ```text
   D:\Program Files\SEM-PEMFC-LLM
   ```

5. 安装过程中可以自行修改安装目录。
6. 安装完成后，通过桌面或开始菜单快捷方式启动软件。

---

## Basic Workflow / 基本流程

1. Select the experiment mode and PEMFC stack.  
   选择实验模式和PEMFC电堆。

2. Configure known stack parameters.  
   配置电堆已知参数。

3. Load polarization-curve data.  
   加载实验极化曲线数据。

4. Select preset, LLM-generated, or custom candidate models.  
   选择预设、LLM生成或自定义候选模型。

5. Configure population size and maximum iterations.  
   配置种群规模和最大迭代次数。

6. Run ICCO parameter identification.  
   执行ICCO参数辨识。

7. Review the three-type model recommendation.  
   查看三类模型自动推荐结果。

8. Generate the structured interpretation report.  
   生成结构化结果解释报告。

9. Export figures, result archives, and reusable model code.  
   导出图片、结果归档和可复用模型代码。

---

## LLM Interface / 大语言模型接口

The platform supports:

- LM Studio
- Ollama
- OpenAI-compatible local services
- OpenAI-compatible cloud services
- Bearer token authentication
- `x-api-key`
- `api-key`
- Custom authentication headers

Local services may use HTTP. Remote services that transmit API credentials should use HTTPS.

The LLM module is used for constrained candidate-model generation and structured result interpretation. Numerical metrics, confidence assessment, residual statistics, polarization-loss decomposition, and final recommendation eligibility are verified by deterministic program logic.

平台支持LM Studio、Ollama、本地OpenAI兼容服务及云端OpenAI兼容服务。LLM主要用于候选模型约束生成和结果语言解释；拟合指标、可信度判断、残差统计、极化损失分解及最终推荐资格由程序确定性逻辑校验。

---

## Model Recommendation / 模型推荐

The platform provides three recommendation types:

| Recommendation | Description |
|---|---|
| Accuracy-Optimal Model | Candidate with the lowest SSE on the same dataset |
| Interpretability-Preferred Model | Candidate with a lower interpretability penalty under the accuracy gate |
| Accuracy–Interpretability Balanced Model | Candidate with the minimum joint evaluation score |

平台提供三类模型推荐：

| 推荐类型 | 含义 |
|---|---|
| 精度最优模型 | 在同一数据集和相同数据点数量下SSE最低的候选模型 |
| 可解释性较优模型 | 通过精度门控后，可解释性惩罚较低的候选模型 |
| 精度–可解释性平衡模型 | 联合评价得分最低的候选模型 |

A relative first-place ranking does not automatically imply that the model passes the final confidence criteria.

候选集内排名第一不代表该模型必然通过最终可信度评价。

---

## Result Confidence / 结果可信度

The platform evaluates model confidence using:

- Per-cell RMSE
- Per-cell MAE
- Maximum per-cell residual
- MAPE
- \(R^2\)
- Parameter-boundary behavior
- Parameter sensitivity
- Monotonicity
- Optimizer sufficiency

SSE is used only for relative comparison among models evaluated using the same dataset and the same number of data points. It is not treated as a fixed cross-dataset confidence threshold.

平台主要依据单电池RMSE、单电池MAE、最大单电池残差、MAPE、\(R^2\)、参数边界、参数敏感性、单调性及优化充分性进行结果可信度评价。

SSE仅用于同一数据集、相同数据点数量条件下的模型间相对比较，不采用固定的跨数据集SSE阈值。

---

## Exported Results / 导出结果

The platform can export:

- Polarization-curve fitting figures
- Residual-distribution figures
- Polarization-loss decomposition
- Parameter-sensitivity analysis
- Algorithm-convergence data
- Pointwise interpretation tables
- Complete candidate-model pool
- Recommendation summaries
- Python model code
- MATLAB model code
- Simulink-compatible functions
- Sanitized ZIP result archives
- SHA-256 archive manifest

平台支持导出拟合曲线、残差分布、极化损失分解、参数敏感性、算法收敛数据、逐点解释、完整候选模型池、推荐结果，以及Python、MATLAB和Simulink模型代码。

---

## Research Notice / 研究说明

This software is intended for:

- Academic research
- Method validation
- Reproducible PEMFC modeling
- Parameter-identification experiments
- LLM-assisted model-generation studies

Model recommendations should be reviewed together with:

- Experimental-data quality
- Stack operating conditions
- Parameter boundaries
- Physical consistency
- Residual distribution
- Model extrapolation range

This software should not be used as the sole basis for safety-critical control, medical decisions, or unverified engineering deployment.

本软件主要用于学术研究、方法验证、PEMFC建模、参数辨识和大语言模型辅助模型生成。模型推荐结果应结合实验数据质量、电堆运行工况、参数边界、物理一致性、残差分布和模型外推范围进行综合判断。

本软件不应作为安全关键控制、医疗决策或未经验证工程部署的唯一依据。

---

## Release Integrity / 发布完整性

The official release includes:

- Signed integrity manifest
- Protected-file verification
- Application self-test
- SHA-256 installer checksum
- Sanitized result archives

Users are encouraged to verify the installer checksum before installation.

正式发布版本包含签名完整性清单、受保护文件校验、程序自检、安装包SHA-256摘要及脱敏结果归档。建议在安装前核对安装程序摘要。

---

## Citation / 引用

A formal citation will be added after the associated methodology paper is published.

For current academic use, please cite the software as:

```text
Huang, Shiyu. SEM-PEMFC-LLM Visualization Platform:
Research Edition V1.0.0, 2026.
```

相关方法论文发表后，将补充正式的软件引用格式。

---

## Maintainer / 维护者

### 中文

- 发布者：黄仕宇
- 单位：贵州大学机械工程学院
- 联系邮箱：h18744794595@gmail.com

### English

- Publisher: Shiyu Huang
- Affiliation: School of Mechanical Engineering, Guizhou University
- Contact: h18744794595@gmail.com

---

## Version

Current release:

```text
V1.0.2
```

## Release History / 版本记录

### V1.0.2

- Improved bilingual parameter-identification tables.
- Added model-specific English parameter meanings.
- Fixed pointwise-interpretation CSV export.
- Fixed complete-model-pool CSV export.
- Improved bilingual export-quality checks.

中文更新：

- 完善中英文参数辨识结果表；
- 根据不同模型表达式显示对应参数含义；
- 修复逐点解释CSV导出；
- 修复完整模型池CSV导出；
- 完善中英文导出质量检查；


Copyright © 2026 Shiyu Huang. All rights reserved.


