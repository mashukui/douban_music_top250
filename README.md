# 豆瓣音乐 TOP250 数据爬取

> 用 Python 爬取豆瓣音乐 TOP250 榜单：247 张专辑、9 个字段，一键导出 CSV。

> *A Python scraper for Douban Music Top 250 — 247 albums × 9 fields, exported to CSV.*

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/mashukui/douban_music_top250?style=social)](https://github.com/mashukui/douban_music_top250/stargazers)

如果这个项目对你有帮助，欢迎点个 ⭐️ **Star** 支持一下，这是我持续更新的动力。

## 目录

- [项目简介](#项目简介)
- [视频讲解](#视频讲解)
- [快速开始](#快速开始)
- [数据说明](#数据说明)
- [项目结构](#项目结构)
- [核心代码讲解](#核心代码讲解)
- [免责声明](#免责声明)
- [更新记录](#更新记录)
- [作者](#作者)

## 项目简介

今天我们分享一期 python 爬虫案例讲解。爬取对象是**豆瓣音乐 TOP250** 排行榜数据。

爬取对象：<https://music.douban.com/top250>

![豆瓣音乐TOP250页面](static/screenshot-douban-music-top250.png)

开发好 python 爬虫代码后，爬取成功后的 csv 数据如下：

![数据前20行](static/screenshot-result-csv.png)

代码是怎样实现的爬取呢？下面逐一讲解 python 实现。

## 视频讲解

本人录制的代码讲解视频，不想看代码的话可以直接跟着视频走：

[![点击封面观看完整讲解视频](static/cover.png)](https://www.zhihu.com/zvideo/1466448922634244096)

> 📺 **知乎观看**：<https://www.zhihu.com/zvideo/1466448922634244096>

## 快速开始

**环境要求**：Python 3.8 及以上

安装依赖：

```bash
pip install -r requirements.txt
```

运行爬虫：

```bash
python DoubanMusic250.py
```

运行期间终端会打印每一页的抓取进度，**共 10 页 × 每页 25 条**，页间隔 2 秒（防反爬），全程约 20~30 秒。

> 📌 需要说明的是，豆瓣页面上第 4、5、6 页只有 24 首（不是 25 首），所以**总数量是 247，不是 250**。
> 不是爬虫代码有问题，是豆瓣页面上就只有 247 条数据。

运行结束后，当前目录下会生成 `musicDouban250.csv`。

## 数据说明

数据采集于 **2023 年 6 月**，为固定快照，不会随豆瓣榜单变化自动更新。

共 **247 条**记录，包含 9 个字段：

| 字段 | 说明 | 示例 |
|---|---|---|
| 专辑名称 | 专辑中文名 | We Sing. We Dance. We Steal Things. |
| 专辑链接 | 豆瓣条目详情页 | https://music.douban.com/subject/2995812/ |
| 专辑评分 | 十分制 | 9.1 |
| 评分人数 | 评价人数 | 116870 |
| 歌手 | 表演者 | Jason Mraz |
| 发行日期 | 发行时间 | 2008-05-13 |
| 类型 | 专辑类型 | Import |
| 介质 | 发行介质 | Audio CD |
| 曲风 | 音乐风格 | 民谣 |

> 📌 **关于 CSV 的两个细节**
>
> - 第一列是 pandas 默认写出的**索引列**（`0, 1, 2...`），表头为空。用 pandas 读回时需要加 `index_col=0`，否则会多出一列 `Unnamed: 0`
> - 文件编码为 **UTF-8 with BOM**，用 Excel 双击打开不会乱码；用 Python 读取时建议指定 `encoding='utf-8-sig'`

## 项目结构

```
.
├── DoubanMusic250.py              # 爬虫主程序
├── musicDouban250.csv             # 爬取结果（247 行数据）
├── requirements.txt               # 依赖清单
├── static/                        # README 配图
├── LICENSE
└── README.md
```

## 核心代码讲解

完整代码见仓库根目录的 [`DoubanMusic250.py`](./DoubanMusic250.py)，下面只挑核心逻辑讲解。

首先，导入需要用到的库：

```python
import requests  # 发送请求
from bs4 import BeautifulSoup  # 解析网页
import pandas as pd  # 存取csv
from time import sleep  # 等待时间
```

然后，向豆瓣音乐网页发送请求：

```python
res = requests.get(url, headers=headers)
```

利用 BeautifulSoup 库解析响应页面：

```python
soup = BeautifulSoup(res.text, 'html.parser')
```

用 BeautifulSoup 的 select 函数（CSS 解析的方法）编写代码逻辑，部分核心代码：

```python
name = music.select('.pl2 a')[0].text.replace('\n', '').replace('                ', ' ').strip()  # 专辑名称
music_name.append(name)
url = music.select('.pl2 a')[0]['href']  # 专辑链接
music_url.append(url)
star = music.select('.rating_nums')[0].text  # 音乐评分
music_star.append(star)
star_people = music.select('.pl')[1].text  # 评分人数
star_people = star_people.strip().replace(' ', '').replace('人评价', '').replace('(\n', '').replace('\n)', '')  # 数据清洗
music_star_people.append(star_people)
music_infos = music.select('.pl')[0].text.strip()  # 歌手、发行日期、类型、介质、曲风
```

最后，将爬取到的数据保存到 csv 文件中：

```python
def save_to_csv(csv_name):
    """
    数据保存到csv
    :return: None
    """
    df = pd.DataFrame()  # 初始化一个DataFrame对象
    df['专辑名称'] = music_name
    df['专辑链接'] = music_url
    df['专辑评分'] = music_star
    df['评分人数'] = music_star_people
    df['歌手'] = music_singer
    df['发行日期'] = music_pub_date
    df['类型'] = music_type
    df['介质'] = music_media
    df['曲风'] = music_style
    df.to_csv(csv_name, encoding='utf_8_sig')  # 将数据保存到csv文件
```

其中，把各个 list 赋值为 DataFrame 的各个列，就把 list 数据转换为了 DataFrame 数据，然后直接 to_csv 保存。

这样，爬取的数据就持久化保存下来了。

## 免责声明

本项目仅用于 **Python 爬虫技术的学习与交流**，请勿用于商业用途。

- 脚本已做基础限速：**每次翻页间隔 2 秒，单次运行仅发起 10 次请求**，请勿把间隔改小或增加抓取页数
- 请遵守目标网站的 `robots` 协议与用户协议，不要绕过任何反爬机制
- 爬取所得数据的版权归豆瓣及相应权利人所有，请勿二次分发或商用
- 使用本项目产生的任何后果由使用者自行承担

## 更新记录

- **2026-11-30**：重构 README 结构，新增依赖清单、数据说明、目录与更新记录；外链截图迁移至仓库内；视频封面补充播放按钮
- **2022-01**：首发版本，完成豆瓣音乐 TOP250 数据爬取

## 作者

本源码首发公众号“**老男孩的平凡之路**”，后台回复“**豆瓣音乐250**”免费即可获取。

![公众号二维码](https://github.com/user-attachments/assets/74c114a1-bc14-4561-8c79-7c7290c960f2)

---

源码免费开源。如对你有帮助，请给项目点个 star ⭐️，或者打赏作者 ❤️。

用户的支持将是我持续创作的最大动力！

| 微信 (WeChat) | 支付宝 (Alipay) |
|:---:|:---:|
| <img src="static/skm_wechat.png" alt="微信收款码" width="200"> | <img src="static/skm_alipay.png" alt="支付宝收款码" width="200"> |

---

我是 [@马哥python说](https://github.com/mashukui) ，一名 10 年程序猿，持续分享 Python 干货中！
