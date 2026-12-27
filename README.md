# 口腔全景 X 线片牙位关键点标注

本项目为选取的口腔全景 X 线片提供新增的牙位关键点标注，供牙位定位和关键点检测研究使用。每个牙位使用 `_centroid` 和 `_jaw` 两类点。图像来自第三方数据集，除下方标注示例图外，本仓库仅提供标注，不分发原始图像集。

## 双关键点定义

按 FDI 编号为 32 个恒牙牙位各设置两个参考点。64 个槽位定义了固定顺序，单张图像的有效点数以实际标注为准。

- **牙位中心点**（`_centroid`）取可见牙齿分割区域的质心。
- **根方参考点**（`_jaw`）依据根尖位置标注。FDI 编号末位为 6、7、8 时，取前侧两个根尖在二维图像中的坐标均值。
- **缺失牙位**结合邻牙间距、牙弓走向、对侧对应牙位和局部颌骨区域，人工补标并复核两个预期位置。即使某牙位有两个有效点，也不能据此认定该牙存在。

## 标注示例

![牙位双关键点标注示例，从左到右依次为完整牙列、部分缺牙和极端缺牙](./annotations_points.png)

**青色圆点**表示牙位中心点（`_centroid`），**橙色菱形**表示根方参考点（`_jaw`）。图中展示的是 JSON 中的参考标注，每幅图均有 32 对关键点。[查看高清图](./annotations_points.png)

- **A · 完整牙列**（TSJ，`102`）。沿上下牙弓观察，两类点分别标出牙体中心和根方位置。
- **B · 部分缺牙**（BBUNet，`cate8-00083`）。下颌后牙区可见缺牙间隙，间隙内的点表示根据邻牙及牙弓走向补标的预期位置。
- **C · 极端缺牙**（BBUNet，`cate10-00085`）。仅少数下前牙可见。即使上颌没有可见牙体，仍按相同的 FDI 顺序保留牙位参考点。

## 获取图像来源

请通过下表中的原始数据来源获取图像。示例图中的第三方影像不属于本项目的 CC BY 4.0 授权范围。

本项目在四个来源的全景片上构建牙位双关键点标注，共 1,780 条图像记录。下表列出本项目使用的数量，文献编号沿用链接以及配套论文。

| 论文编号 | 项目简称 | 上游数据与获取入口 | 本项目使用量 |
| --- | --- | --- | ---: |
| 数据集 1 | BBUNet | [UFBA-425](https://figshare.com/articles/dataset/UFBA-425/29827475)，Budagam 等的 [OralBBNet 项目](https://github.com/devichand579/Instance_seg_teeth) [18] | 425 |
| 数据集 2 | Dual-Label | Zhou 等的 *A dual-labeled dataset*，含牙位编号与牙齿状态标签。见[原论文 Data availability 中的 Kaggle 入口](https://doi.org/10.1186/s12903-024-04984-2) [19] | 828 |
| 数据集 3 | TSJ | Humans in the Loop 发布的 [Teeth Segmentation on dental X-ray images](https://www.kaggle.com/datasets/humansintheloop/teeth-segmentation-on-dental-x-ray-images) [20] | 144 |
| 数据集 4 | Tufts | Panetta 等的 [Tufts Dental Database](https://tdd.ece.tufts.edu/) [15] | 383 |

数据集 1 的 425 张图像分为常规组 382 张和极端缺牙组 43 张。后者每张可见牙齿为 0–8 颗，已计入数据集 1。

## 数据组成

两套 COCO 数据各自划分训练、验证和测试集。表中数字为图像条目数，每条图像记录对应一条 Tooth 标注。

| 目录 | 训练 | 验证 | 测试 | 合计 | 配对图像 |
| --- | ---: | ---: | ---: | ---: | --- |
| Train_bbunet_dataset_coco_260829 | 227 | 73 | 82 | 382 | JPG |
| Train_dual_label_dataset_coco_260829 | 496 | 164 | 168 | 828 | PNG |

另有 570 份逐图 JSON，位于 `test_dataset_json/` 下。

| 子目录 | JSON 数 | 配对图像 |
| --- | ---: | --- |
| test_extremely_losing_tooth_dataset | 43 | .jpg |
| TSJ_selected_all_json_kp | 144 | .jpg |
| Tufts_complete | 383 | .JPG |

我们用数据集 1 常规组与数据集 2 分别训练模型。极端缺牙测试集被用于数据集 1 训练的模型，数据集 3 和 4 作为完整牙列外部测试集，使用数据集 2 训练的模型。三组测试均在模型冻结后进行，不参与训练、调参或检查点选择。

## 标注格式

### COCO Keypoints

- `Tooth` 框覆盖一组牙位。每条记录包含一个 `bbox` 和 64 个关键点槽位。框以左上角横坐标、纵坐标、宽、高表示。
- 前 32 个槽位为 `_centroid`，后 32 个为 `_jaw`。两组均按 11–18、21–28、31–38、41–48 排列。读取时以 `categories[].keypoints` 为准。
- `keypoints` 按每点三个数排列，依次为像素坐标 x、y 和标志 v。当前文件中 v 取 0 或 2。计算坐标误差时跳过 v=0 的槽位。不能仅凭 v 推断牙齿是否存在。

### LabelMe 风格逐图 JSON

读取 `imageWidth`、`imageHeight` 和 `shapes`。按 `shape_type` 区分矩形框和点。关键点名称取自 `label`，坐标取自 `points[0]`。矩形可能由两个对角点或四个角点表示，可取各轴最小值和最大值还原边界。

## License

本项目新增的牙位双关键点标注采用 [CC BY 4.0（知识共享署名 4.0 国际许可协议）](https://github.com/github/choosealicense.com/blob/gh-pages/_licenses/cc-by-4.0.txt) 发布。该许可仅适用于本项目新增的标注，不涵盖第三方原始图像或原有标注。
