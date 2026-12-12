# English Yomitan 词典（商业词典修订版）

社区转换的英语商业词典，经 Fushi 修订后重新打包：补全词性 rules（Yomitan 才能把 `abandoned`、`took off` 等变形还原到词头）、把可匹配的变形改成 formOf 跳转、删掉垃圾和重复词头、修复坏词头、清理正文里残留的 HTML（修订于 2026-12-07～08）。Yomitan、Fushi 都能直接导入，zip 不用解压；每本都带 Yomitan 更新地址，可以直接检查更新。

开源词典（词频、分级、IPA、ECDICT、维基词典清理版）见 [english-yomitan](https://github.com/W1ght/english-yomitan)；从物書堂数据重新转换的词典见 [monokakido-yomitan](https://github.com/W1ght/monokakido-yomitan)。

## 下载

在 [Releases](https://github.com/W1ght/english-yomitan-commercial/releases/latest) 下载。

| 文件 | 词典 | 来源 |
| --- | --- | --- |
| `ldoce5pp.zip` | 朗文 LDOCE5++（英汉双解） | FreeMdict LDOCE5++ V2.15，社区 Yomitan 转换 |
| `oald10.zip` / `oald10-immersion.zip` | 牛津高阶 OALD 10（双解 / 沉浸版纯英） | shoujocyber 的 OALD10 转换 |
| `lighthouse-7.zip` | ライトハウス英和辞典 第7版 | Caoimhe 转换 |
| `kenkyusha-new-en-ja-6.zip` | 研究社 新英和大辞典 第6版 | Caoimhe 转换 |
| `level-oald-cefr.zip` | OALD 分级（Oxford 3000/5000、CEFR、OPAL） | 取自 OALD10 的标签 |
| `freq-coca60k.zip` | COCA 词频（6 万词，补变形） | COCA 60k 词表 |

### 已被新版取代（只在 [v2026.12.08](https://github.com/W1ght/english-yomitan-commercial/releases/tag/v2026.12.08) 里保留，建议改装新版）

| 文件 | 改装 |
| --- | --- |
| `cobuild8.zip`（柯林斯高阶双解第 8 版） | [柯林斯高阶英汉双解（物書堂版）](https://github.com/W1ght/monokakido-yomitan)：版本更新，带 CEFR 等级、句型和同类词 |
| `ced24.zip` | [Collins English Dictionary 2024（重新转换）](https://github.com/W1ght/monokakido-yomitan)：保留原版排版，派生词和习语单独成条 |
| `oxford-collocations.zip` | [Oxford Collocations Dictionary（重新转换）](https://github.com/W1ght/monokakido-yomitan) |
| `oxford-thesaurus-ja.zip`（オックスフォード英語類語辞典，日语讲解） | [Oxford Learner's Thesaurus（英文原版）](https://github.com/W1ght/monokakido-yomitan) |

## 版权

词典内容的版权归各出版方所有（Pearson、Oxford University Press、HarperCollins、研究社等），这里的文件仅供个人学习使用。
