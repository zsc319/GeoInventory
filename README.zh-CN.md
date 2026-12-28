# 地数镜 · GeoInventory

**接手老工区时，哪口井缺测井资料？已有的曲线覆盖目标解释段吗？**

地数镜在本机清查井头表、LAS 测井、井斜、解释成果和 SEG-Y 地震资料。你可以按井查看资料覆盖情况，核对井名别名，沿着索引找到原始文件。

**[下载 Windows x64 便携包](https://github.com/zsc319/GeoInventory/releases/download/v0.7.0/GeoInventory-v0.7.0-Windows-x64.zip)**　·　[校验文件与版本说明](https://github.com/zsc319/GeoInventory/releases/tag/v0.7.0)　·　[合成样例](samples/)　·　[English](README.md)

v0.7.0 为预发布评估版，中文界面，主要测试平台为 Windows 10/11 x64。公开仓库只提供说明、示例及发行版，应用源码已转为私有。个人非生产、非商业评估请遵守[许可条款](LICENSE)。

## 不用安装，先看三口井的交接清单

![合成案例中的三口井、区块边界、井斜测点、测井文件和解释层段覆盖情况](docs/geo-inventory-example.png)

*根据六份合成文件绘制的示意图，按原始 XY 坐标等比例展示，未假定坐标参考系。*

| 核对项 | 打开样例能看到什么 |
| --- | --- |
| 井名能对上吗？ | [井头表](samples/well_head.csv)中 WELL-001 的 UWI 为 UWI-0001，与 [LAS 文件头](samples/WELL-001.las)一致。[别名表](samples/well_alias.csv)把 W1 映射到 WELL-001。 |
| 哪口井有井斜测点？ | [井斜表](samples/well_deviation.csv)中，WELL-001 有 4 个测点，W-002 有 3 个。WELL-003 有井头记录，这份井斜表里查不到它。 |
| 测井与解释井段重叠吗？ | WELL-001 的 LAS 覆盖 1000–1002 米。[解释表](samples/interpretation_v1.csv)里两段测深为 2100–2140、2140–2185，未注明单位。若单位和深度基准一致，这份 LAS 没有覆盖目标井段。 |
| 曲线有空值吗？ | 在 LAS 的 1001.5 米处，NPHI 为 −999.25，与文件头定义的空值相同。五个样点里有一个缺失。 |

以上结果来自逐项核对样例。软件首次清查不会遍历 LAS 全部样点，也不会读取 SEG-Y 振幅。实际交接中，先确认井号、深度类型、单位和基准面，再判断是否需要补交资料。

## 在本机试用

1. 从[发布页](https://github.com/zsc319/GeoInventory/releases/tag/v0.7.0)下载 Windows x64 ZIP 和 `SHA256SUMS.txt`。程序未做商业代码签名，请先核对来源和校验值。
2. 完整解压便携包，双击 **启动地数镜.bat**。包内已附带 Python 环境。浏览器会打开本机地址 `http://127.0.0.1:5178/`。
3. 另行下载并解压[说明与示例压缩包](https://github.com/zsc319/GeoInventory/archive/refs/heads/main.zip)。在项目中心只扫描里面的 `samples` 文件夹，对照上图核查资料清单。
4. 用完后双击 **关闭地数镜.bat**。如需打开旧版工区，请先备份。v0.7.0 会将旧工区迁移到 v6 格式。

也可以在下载目录打开 PowerShell，计算安装包哈希，并与校验文件对照。

```powershell
Get-FileHash .\GeoInventory-v0.7.0-Windows-x64.zip -Algorithm SHA256
```

## 适合哪些工作

- **核对井身份**　对照井名、别名、UWI 和源文件，保留待确认的歧义记录。
- **清查资料覆盖**　关联 LAS 2.0、井斜、分层、岩心、解释表及生产数据。读取 OFM Access 数据库时需要匹配的 64 位驱动。
- **核查空间关系**　结合[区块边界](samples/block.geojson)检查井位，查看层面属性与 SEG-Y 几何信息，按需预览固定长度的二维或三维地震剖面。
- **维护工区索引**　原始文件保留在原位置，索引和人工判断存入本机 `.nvt` 工区。磁盘盘符或目录变化后，可在「工区 → 路径更改」中预览和核验引用。

请独立备份资料，并由专业人员核验坐标系、井名归属和解释结果。软件用于清查与初步质控。储量、安全及监管决策需采用相应的专业审核流程。

## 反馈与授权

欢迎用合成数据[提交可复现的反馈](https://github.com/zsc319/GeoInventory/issues/new)。例如，哪种格式没有被识别，你期待清单显示什么？请勿上传真实工区文件、井号、内部路径、日志或截图。

作者为 **朱思成（Zhu Sicheng）**。这是个人项目，单位信息仅用于作者身份说明。机构使用、生产部署、商业使用、修改或再分发等需事先取得书面许可，详见[许可条款](LICENSE)与[声明](NOTICE.md)。

[更新记录](CHANGELOG.md) · [引用格式](CITATION.cff) · [第三方声明](THIRD_PARTY_NOTICES.md) · [联系作者](AUTHORS.md)
