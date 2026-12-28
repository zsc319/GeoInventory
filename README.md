# GeoInventory · 地数镜

**Which wells have logs, and do those logs cover the intervals you need?**

GeoInventory connects well headers, LAS logs, deviation surveys, interpreted intervals and SEG-Y metadata in a local workspace. Review coverage by well, check aliases and trace a gap back to the original file.

接手老工区资料时，先查清每口井有哪些文件、缺哪些井段。地数镜在本机建立索引，原始资料保留在原位置。

**[下载 Windows x64 评估版 · v0.7.0](https://github.com/zsc319/GeoInventory/releases/download/v0.7.0/GeoInventory-v0.7.0-Windows-x64.zip)**　·　[中文使用说明](README.zh-CN.md)　·　[Release & checksums](https://github.com/zsc319/GeoInventory/releases/tag/v0.7.0)　·　[Sample files](samples/)

Windows 10/11 x64 · Chinese interface · Pre-release for personal, non-commercial, non-production evaluation under the [license](LICENSE). This public repository contains documentation, synthetic data and release links. The application source is private.

## A three-well example

![Synthetic inventory showing two of three wells inside the block, one LAS file and coverage by data type](docs/geo-inventory-example.png)

*Illustration drawn from six synthetic files. The map uses their supplied XY values. No coordinate reference system is assumed.*

You can investigate this case in the browser without installing anything.

| Question | Evidence in the sample files |
| --- | --- |
| Which wells have survey data? | [Deviation surveys](samples/well_deviation.csv) include four stations for WELL-001 and three for W-002. WELL-003 appears in the [well headers](samples/well_head.csv) only among those two files. |
| Does the log cover either interpreted interval? | [WELL-001.las](samples/WELL-001.las) spans 1,000–1,002 m. The [interpretation table](samples/interpretation_v1.csv) lists MD 2,100–2,140 and 2,140–2,185. The CSV omits units. If units and depth references match, neither interval overlaps the log. |
| Is every recorded curve usable throughout its range? | At 1,001.5 m, NPHI equals the LAS null marker of −999.25. Four of its five samples have values. |

These are checks against the original example files. The initial inventory skips full LAS sample arrays and SEG-Y amplitudes. Confirm the depth reference and units before acting on a suspected coverage gap.

## Run the Windows evaluation build

1. Download the [portable ZIP and SHA-256 checksum](https://github.com/zsc319/GeoInventory/releases/tag/v0.7.0). The Windows build is unsigned. Compare its hash with the published value before running it.
2. Extract the **entire ZIP** to a local folder. Double-click **启动地数镜.bat**. Python is bundled. The local interface opens at `http://127.0.0.1:5178/`.
3. Extract the [documentation and sample archive](https://github.com/zsc319/GeoInventory/archive/refs/heads/main.zip) separately. From the project center, scan just its `samples` folder. Compare the resulting file inventory with the table above.
4. Stop the local service with **关闭地数镜.bat**. Back up an existing workspace before opening it in v0.7.0, which migrates older workspaces to format v6.

## What you can check

| Task | Inputs and output |
| --- | --- |
| Reconcile well names | Compare well headers, UWI and [aliases](samples/well_alias.csv). Review uncertain matches and trace the evidence to its source. |
| Review data coverage | Link LAS 2.0 curves, surveys, well tops, core and interpretation tables by well. Compare curves and identify missing records. |
| Check seismic and maps | Inspect SEG-Y geometry, preview fixed-length 2D or 3D sections on demand, and compare surfaces and [block boundaries](samples/block.geojson). |
| Keep references intact | A local `.nvt` workspace stores indexes and review decisions. Preview path changes after moving a drive or directory. |

The interface runs on localhost by default. Keep independent backups and verify CRS, units and well identities. Preliminary checks require professional review. Use appropriate specialist workflows for interpretation, reserves, safety and regulatory decisions.

## Feedback and attribution

[Share a reproducible example](https://github.com/zsc319/GeoInventory/issues/new) using synthetic inputs. Which data type was missing, and what did you expect to see? Please leave out field files, workspaces, logs, real well names and private paths.

Created by **Zhu Sicheng (朱思成)**. This personal project carries no implied institutional endorsement. Organizational or commercial use, production deployment, modification and redistribution require prior written permission. See the [license](LICENSE) and [notices](NOTICE.md).

[Release history](CHANGELOG.md) · [Citation](CITATION.cff) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Contact](AUTHORS.md)
