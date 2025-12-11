# sogou-pinyin-dictionary

搜狗拼音词典集合，基于官方词库转换，专为Python分词设计。

## 📊 项目统计
- **8,598个词库文件** | **351MB** | **12个分类**
- **格式**: `拼音 词汇` (UTF-8)

## 📋 分类目录

| 编号 | 分类名称 | 文件数 | 主要内容 |
|------|----------|--------|----------|
| 167 | 🗺️ 地理地名 | 2,362 | 城市、地名、旅游景点 |
| 436 | 🎮 游戏娱乐 | 1,224 | 网页游戏、手机游戏 |
| 403 | 🎭 娱乐时尚 | 1,008 | 动漫、明星、影视 |
| 31 | 📚 人文社科 | 947 | 文学、语言、历史 |
| 96 | ⚙️ 工程技术 | 823 | 计算机、建筑、机械 |
| 389 | 🏠 生活百科 | 770 | 日常、饮食、家居 |
| 76 | 🏛️ 社会科学 | 364 | 经济、法律、教育 |
| 132 | 🏥 医学健康 | 352 | 中医、西药、医学 |
| 1 | 🔬 科学技术 | 309 | 生物、物理、化学 |
| 154 | 🎨 文化艺术 | 171 | 音乐、绘画、摄影 |
| 367 | ⚽ 体育运动 | 167 | 球类、棋牌、奥运 |
| 127 | 🌾 农林牧渔 | 101 | 农业、畜牧、林业 |

##  使用方法

### 下载词库

**完整下载**:
```bash
git clone https://github.com/your-repo/sogou-pinyin-dict.git
```

**选择性下载** (推荐):
```bash
git clone --no-checkout https://github.com/your-repo/sogou-pinyin-dict.git
cd sogou-pinyin-dict
git sparse-checkout init --cone

# 下载特定分类
git sparse-checkout set "167" "31"

# 或者下载分类中的特定子文件夹
git sparse-checkout set "167/广东"  # 只下载广东地区
git sparse-checkout set "167/广东" "167/北京"  # 下载多个地区

git checkout master
```

**精确下载示例**:
```bash
# 只下载广东地区的地理数据
git clone --no-checkout https://github.com/your-repo/sogou-pinyin-dict.git
cd sogou-pinyin-dict
git sparse-checkout init --cone
git sparse-checkout set "167/广东"
git checkout master

# 下载多个特定地区
git sparse-checkout set "167/广东" "167/江苏" "167/浙江"
```

### Python分词示例

```python
import jieba

# 安装: pip install jieba

# 读取词库
with open('167/北京/北京.txt', 'r', encoding='utf-8') as f:
    lines = f.readlines()

# 添加到jieba
for line in lines:
    parts = line.strip().split()
    if len(parts) >= 2:
        jieba.add_word(parts[1])

# 分词测试
text = "北京是中国的首都"
words = jieba.lcut(text)
print(words)  # ['北京', '是', '中国', '的', '首都']
```

### 其他分词库
```python
# HanLP 示例
from hanlp_restful import HanLPClient
client = HanLPClient('https://www.hanlp.com/api', auth='your_token')
```

## � 数据格式
```
拼音 词汇
```
例: `bei'jing 北京`

## 🤝 贡献指南
- **格式**: 每行 `拼音 词汇`
- **质量**: 确保拼音正确，去除重复
- **分类**: 按内容放置到相应文件夹

## 📄 许可证
MIT License - 自由使用、修改和分发

