# 词序 · 数据来源与署名

2026 年 12 月整理。程序原创代码与插图采用 MIT 许可。独立词汇数据集及对该数据集的改编按 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 分享，© 2026 Folia contributors。原始材料的许可与署名继续保留。见本目录 CC-BY-SA-4.0.txt 和各来源的许可文件。若重新分发或修改词汇数据，请保留下列来源、注明改动并按相同许可分享相应改编材料。

## 词目、分级和音标

* [skywind3000/ECDICT](https://github.com/skywind3000/ECDICT) 的 ecdict.csv，MIT，Copyright © 2025 Linwei。提取部分单词、释义、词形、音标、考试标签和常用度数据。去除大部分专科长释义，统一词性及音标格式，结合课内用法调整部分常用义与音标。原文见 ECDICT-LICENSE.txt。
* [Reichen13/DictionaryByGPT4-Curriculum-Levels](https://github.com/Reichen13/DictionaryByGPT4-Curriculum-Levels)，基于 [CeeLog/DictionaryByGPT4](https://github.com/Ceelog/DictionaryByGPT4)，CC BY-SA 4.0。只参考 data/official_curriculum_vocab.json 与 data/official_senior_high_vocab.json 中的词形分级。上游参考《义务教育英语课程标准（2022 年版）》与《普通高中英语课程标准（2017 年版 2020 年修订）》。本项目另做了去重、词形和大小写处理、筛选和增补，未采用该仓库的释义页面、音频、图像或生成式词卡。
* 美式参考音标来自 [open-dict-data/ipa-dict](https://github.com/open-dict-data/ipa-dict) 的 en_US 数据，MIT，Copyright © 2016 dohliam。采用首个可用读音，归一部分符号，修订部分常用读音。上游感谢 [Lingliang Zhang 的 cmudict-ipa](https://github.com/lingz/cmudict-ipa)、[CMUdict](https://github.com/cmusphinx/cmudict) 与 [Kyle Gorman 的 syllabify](https://github.com/kylebgorman/syllabify)。见 IPA-LICENSE.txt、CMU-IPA-LICENSE.txt 与 CMUDICT-LICENSE.txt。英式音标根据 ECDICT 整理，另行补写缺失项。
* 搭配和中英例句由本项目编写，使用 AI 辅助整理。前四本中小学词书的每个词条都有配套例句。部分单词共享同一个语境，拼写提示会按当前目标词挖空。词条中的音标是参考读音，部分多音、多词性单词只列常见音。朗读由系统或浏览器提供。没有从商业学习软件提取词卡、资源或用户数据。

## 词库口径

“高考核心 3500”是综合训练选集，包含小学和初中常用词。“高中重点 800”取自该库，优先纳入高中阅读及表达词。大学和留学书主要按 ECDICT 标签筛选。各书可交叉，同一拼写共用学习记录。词数按独立拼写统计，不表示教学大纲规定的词族数量。所有词书与词汇量估测仅供教学参考，不能保证考试覆盖率或逐条无误。

## 软件与字体

网页构建时会将依赖许可汇入 licenses.txt，单机版可在“关于词序”中导出。应用使用 React、React DOM、scheduler、lucide-react，并通过 Fontsource 自托管 DM Sans 与 Lora。Windows 应用另外分发 Microsoft Edge WebView2 的部分可再发行组件，详见 desktop/WebView2-LICENSE.txt 与 desktop/WebView2-NOTICE.txt。
