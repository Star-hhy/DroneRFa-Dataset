# DroneRFa 低空无人机射频信号数据集

[中文](#中文) · [English](#english)

## 中文

**[百度网盘下载 DroneRFa](https://pan.baidu.com/s/15NUMCwsQAsS6PMjFUeNCfQ?pwd=9999)**　提取码 `9999`　·　[ScienceDB 原始数据](https://doi.org/10.57760/sciencedb.18475)　·　[配套论文](https://doi.org/10.11999/JEIT230570)

DroneRFa 记录了无人机与遥控器之间的射频通信信号，涵盖 **9 类室外飞行信号、15 类室内信号和 1 类环境背景**。可用于无人机信号检测、机型分类，以及评估接收距离变化对识别效果的影响。

百度网盘提供已解压的社区副本。打开 `DroneRFa/` 即可按文件名选择数据，无需下载整个压缩包。[ScienceDB V1](https://doi.org/10.57760/sciencedb.18475) 原包约 **615.96 GB**，解压后约 **641.80 GB**，包含 **630 个 MATLAB 数据文件**和 **1 篇配套论文 PDF**。

### 按实验选择文件

| 场景 | 文件名示例 | 文件数 | 适合的实验 |
| --- | --- | ---: | --- |
| 环境背景 | `T0000_D00_S0000.mat` | 16 | 用含蓝牙、Wi-Fi 的背景信号评估误报率 |
| 室外飞行 | `T0010_D01_S1110.mat` | 432 | 比较同一机型在近、中、远三档距离下的识别效果 |
| 室内采集 | `T1010_S0000.mat` | 182 | 区分不同无人机和飞控器的射频信号 |

<details>
<summary>展开查看全部 25 类信号的编码与文件数</summary>

类别名称见[论文表 3](https://www.sciengine.com/cfs/files/pdfs/view/1009-5896/39B200E0DB2042BCB1A7DCEA59D18468.pdf#page=3)，文件数按 V1 原包目录统计。

| 类别编码 | 信号来源 | 文件数 |
| --- | --- | ---: |
| `T0000` | 背景（含蓝牙、Wi-Fi） | 16 |
| `T0001` | DJI Phantom 3 | 48 |
| `T0010` | DJI Phantom 4 Pro | 48 |
| `T0011` | DJI MATRICE 200 | 48 |
| `T0100` | DJI MATRICE 100 | 48 |
| `T0101` | DJI Air 2S | 48 |
| `T0110` | DJI Mini 3 Pro | 48 |
| `T0111` | DJI Inspire 2 | 48 |
| `T1000` | DJI Mavic Pro | 48 |
| `T1001` | DJI Mini 2 | 48 |
| `T1010` | DJI Mavic 3 | 12 |
| `T1011` | DJI MATRICE 300 | 13 |
| `T1100` | DJI Phantom 4 Pro RTK | 12 |
| `T1101` | DJI MATRICE 30T | 12 |
| `T1110` | DJI AVATA | 12 |
| `T1111` | 搭载 DJI 通信模块的自组机 | 12 |
| `T10000` | DJI MATRICE 600 Pro | 12 |
| `T10001` | VBar 飞控器 | 12 |
| `T10010` | FrSky X20 飞控器 | 12 |
| `T10011` | Futaba T6IZ 飞控器 | 12 |
| `T10100` | Taranis Plus 飞控器 | 13 |
| `T10101` | RadioLink AT9S 飞控器 | 12 |
| `T10110` | Futaba T4SG 飞控器 | 12 |
| `T10111` | 云卓 T12 飞控器 | 12 |
| `T11000` | 云卓 T10 飞控器 | 12 |

</details>

### 如何读懂文件名

以 `T0010_D01_S1110.mat` 为例，这段信号来自距离接收机 **40–80 米**的 **DJI Phantom 4 Pro**。论文注明该片段的工作频段为 **5.8 GHz**。

- **`T0010` 表示信号类别。** 匹配机型时请保留后面的下划线。例如，搜索 `T1010_` 可选出 DJI Mavic 3，避免同时匹配 `T10100_` 和 `T10101_`。
- **`D01` 表示距离档位。** 室外记录中，`D00` 为 20–40 米，`D01` 为 40–80 米，`D10` 为 80–150 米。室内文件省略此字段。背景文件中的 `D00` 不代表无人机距离。
- **`S1110` 表示片段编号。** 频段需结合设备支持的频段和论文表 3 判断。解析文件名时建议按 `_` 拆分，部分 `T` 和 `S` 编码有五位二进制数字。

### 读取信号

[原论文第 2、3 节](https://www.sciengine.com/cfs/files/pdfs/view/1009-5896/39B200E0DB2042BCB1A7DCEA59D18468.pdf#page=3)介绍了双通道采集方式。采样率为 **100 MS/s**，数据集覆盖 **915 MHz、2.4 GHz 和 5.8 GHz** 三个频段。可用 MATLAB 或 Python 的 `h5py` 读取每个文件中的两路复信号。

| 接收通道 | 同相分量 I | 正交分量 Q | 默认中心频率 |
| --- | --- | --- | --- |
| RF0 | `RF0_I` | `RF0_Q` | 2440 MHz |
| RF1 | `RF1_I` | `RF1_Q` | 5800 MHz |

`T10010` 和 `T10100` 使用另一组中心频率，RF0 为 915 MHz，RF1 为 2440 MHz。做连续时序分析时请留意，每 1,000 万个采样点为一块，相邻块之间可能存在时间间断。

### 来源与许可

原始数据集采用 [CC BY-NC-SA 4.0（署名、非商业性使用、相同方式共享）](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)，详见 [DataCite 许可记录](https://api.datacite.org/dois/10.57760/sciencedb.18475)。请仅作非商业使用，保留作者署名、来源和许可链接，注明所做的修改，并以相同许可分享改编后的数据。使用数据发表论文或学术报告时，请引用原论文。

- **数据集**　俞宁宁、毛盛健、周成伟、孙国威、史治国、陈积明．[DroneRFa：用于侦测低空无人机的大规模无人机射频信号数据集](https://doi.org/10.57760/sciencedb.18475)．V1，科学数据银行，2024．
- **论文**　俞宁宁、毛盛健、周成伟、孙国威、史治国、陈积明．[DroneRFa：用于侦测低空无人机的大规模无人机射频信号数据集](https://doi.org/10.11999/JEIT230570)．《电子与信息学报》，2024，46(4)，1147–1156．

---

## English

**[Download DroneRFa from Baidu Netdisk](https://pan.baidu.com/s/15NUMCwsQAsS6PMjFUeNCfQ?pwd=9999)** · Access code `9999` · [Original dataset on ScienceDB](https://doi.org/10.57760/sciencedb.18475) · [Paper](https://doi.org/10.11999/JEIT230570)

DroneRFa captures radio frequency (RF) signals exchanged between drones and their controllers. It covers **9 outdoor flight classes, 15 indoor classes, and 1 background class**. Researchers can use these recordings to detect drone signals, classify drone models, and measure how recognition performance changes with distance.

The Baidu Netdisk community mirror provides extracted files. Open `DroneRFa/` to download individual recordings by filename. The [ScienceDB V1](https://doi.org/10.57760/sciencedb.18475) archive is approximately **615.96 GB** and expands to **641.80 GB** across **630 MATLAB files** and **1 PDF of the paper**.

### Choose recordings by task

| Setting | Example filename | Files | Suggested experiment |
| --- | --- | ---: | --- |
| Background | `T0000_D00_S0000.mat` | 16 | Measure false alarms on Bluetooth and Wi-Fi traffic |
| Outdoor flight | `T0010_D01_S1110.mat` | 432 | Compare recognition across three distance ranges for the same model |
| Indoor recordings | `T1010_S0000.mat` | 182 | Distinguish signals from different drones and controllers |

<details>
<summary>Show all 25 class codes and file counts</summary>

Labels follow [Table 3 of the paper](https://www.sciengine.com/cfs/files/pdfs/view/1009-5896/39B200E0DB2042BCB1A7DCEA59D18468.pdf#page=3). Counts come from the V1 archive directory.

| Class code | Signal source | Files |
| --- | --- | ---: |
| `T0000` | Background (Bluetooth and Wi-Fi) | 16 |
| `T0001` | DJI Phantom 3 | 48 |
| `T0010` | DJI Phantom 4 Pro | 48 |
| `T0011` | DJI MATRICE 200 | 48 |
| `T0100` | DJI MATRICE 100 | 48 |
| `T0101` | DJI Air 2S | 48 |
| `T0110` | DJI Mini 3 Pro | 48 |
| `T0111` | DJI Inspire 2 | 48 |
| `T1000` | DJI Mavic Pro | 48 |
| `T1001` | DJI Mini 2 | 48 |
| `T1010` | DJI Mavic 3 | 12 |
| `T1011` | DJI MATRICE 300 | 13 |
| `T1100` | DJI Phantom 4 Pro RTK | 12 |
| `T1101` | DJI MATRICE 30T | 12 |
| `T1110` | DJI AVATA | 12 |
| `T1111` | Custom drone with a DJI communication module | 12 |
| `T10000` | DJI MATRICE 600 Pro | 12 |
| `T10001` | VBar controller | 12 |
| `T10010` | FrSky X20 controller | 12 |
| `T10011` | Futaba T6IZ controller | 12 |
| `T10100` | Taranis Plus controller | 13 |
| `T10101` | RadioLink AT9S controller | 12 |
| `T10110` | Futaba T4SG controller | 12 |
| `T10111` | Skydroid T12 controller | 12 |
| `T11000` | Skydroid T10 controller | 12 |

</details>

### Decode a filename

The paper identifies `T0010_D01_S1110.mat` as a **DJI Phantom 4 Pro** communicating at **5.8 GHz**, recorded **40–80 m** from the receiver.

- **`T0010` identifies the signal class.** Include the trailing underscore when selecting a model. For example, `T1010_` selects DJI Mavic 3 recordings without matching `T10100_` or `T10101_`.
- **`D01` gives the distance range.** Outdoor recordings use `D00` for 20–40 m, `D01` for 40–80 m, and `D10` for 80–150 m. Indoor filenames omit this field. In background recordings, `D00` has no physical drone distance.
- **`S1110` identifies the segment.** To interpret the operating band, check the device’s supported bands and Table 3 of the paper. Split filenames on `_` because some `T` and `S` codes contain five binary digits.

### Read the signals

[Sections 2 and 3 of the paper](https://www.sciengine.com/cfs/files/pdfs/view/1009-5896/39B200E0DB2042BCB1A7DCEA59D18468.pdf#page=3) describe the two-channel receiver. The sampling rate is **100 MS/s**, and the dataset spans **915 MHz, 2.4 GHz, and 5.8 GHz**. Each file contains two complex signals that can be read with MATLAB or Python’s `h5py`.

| Receiver channel | In-phase component | Quadrature component | Default center frequency |
| --- | --- | --- | --- |
| RF0 | `RF0_I` | `RF0_Q` | 2440 MHz |
| RF1 | `RF1_I` | `RF1_Q` | 5800 MHz |

For `T10010` and `T10100`, RF0 is centered at 915 MHz and RF1 at 2440 MHz. For time-series analysis, keep in mind that the receiver recorded blocks of 10 million samples. Adjacent blocks may have gaps in time.

### Attribution and license

The original dataset is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), as listed in the [DataCite record](https://api.datacite.org/dois/10.57760/sciencedb.18475). Use the data for noncommercial purposes, credit the creators, link to the source and license, and indicate any changes. Share adaptations under the same license. Please cite the original paper in publications and academic reports that use the data.

- **Dataset** — Ningning Yu, Shengjian Mao, Chengwei Zhou, Guowei Sun, Zhiguo Shi, and Jiming Chen (2024). [DroneRFa: A Large-scale Dataset of Drone Radio Frequency Signals for Detecting Low-altitude Drones](https://doi.org/10.57760/sciencedb.18475). V1. Science Data Bank.
- **Paper** — Ningning Yu, Shengjian Mao, Chengwei Zhou, Guowei Sun, Zhiguo Shi, and Jiming Chen (2024). [DroneRFa: A Large-scale Dataset of Drone Radio Frequency Signals for Detecting Low-altitude Drones](https://doi.org/10.11999/JEIT230570). *Journal of Electronics & Information Technology*, 46(4), 1147–1156.
