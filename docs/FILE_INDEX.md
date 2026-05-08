# 文件索引

这份索引只做一件事：用简短说明告诉你每个主要文件和文件夹是干什么的。

## 根目录文件

| 文件 | 作用 |
| --- | --- |
| `.gitignore` | Git 忽略规则，排除本机状态、生成物和临时文件。 |
| `README.md` | 仓库首页说明。 |
| `AGENTS.md` | 给 AI 工具读取的维护说明。 |
| `default.yaml` | Rime 全局配置入口。 |
| `rime_ice.schema.yaml` | 当前主方案，雾凇拼音全拼。 |
| `rime_ice.dict.yaml` | 雾凇拼音中文词库入口。 |
| `melt_eng.schema.yaml` | 英文和中英混输辅助方案。 |
| `melt_eng.dict.yaml` | 英文词库入口。 |
| `radical_pinyin.schema.yaml` | 部件拆字反查方案。 |
| `radical_pinyin.dict.yaml` | 部件拆字反查词典。 |
| `custom_phrase.txt` | 个人自定义短语和短码词库。 |
| `symbols_v.yaml` | 当前启用的 `v` 模式符号表。 |
| `squirrel.yaml` | 指向 `platforms/macos/squirrel.yaml` 的软链接。 |
| `squirrel.custom.yaml` | 指向 `platforms/macos/squirrel.custom.yaml` 的软链接。 |
| `installation.yaml` | 本机 Rime 安装元数据，不进 Git。 |
| `user.yaml` | 本机 Rime 用户元数据，不进 Git。 |
| `.DS_Store` | macOS Finder 状态文件，不进 Git。 |

## 核心目录

| 文件夹 | 作用 |
| --- | --- |
| `cn_dicts/` | 中文词库。 |
| `en_dicts/` | 英文和中英混输词库。 |
| `lua/` | Lua 脚本，提供日期、计算器、候选过滤、纠错等功能。 |
| `opencc/` | OpenCC 转换数据，主要用于 emoji 等转换。 |

## 词库文件

| 文件 | 作用 |
| --- | --- |
| `cn_dicts/8105.dict.yaml` | 常用字表。 |
| `cn_dicts/41448.dict.yaml` | 大字表，当前未启用。 |
| `cn_dicts/base.dict.yaml` | 基础中文词库。 |
| `cn_dicts/ext.dict.yaml` | 扩展中文词库。 |
| `cn_dicts/tencent.dict.yaml` | 腾讯词向量大词库。 |
| `cn_dicts/others.dict.yaml` | 杂项中文词条。 |
| `en_dicts/en.dict.yaml` | 英文主词库。 |
| `en_dicts/en_ext.dict.yaml` | 英文扩展词库。 |
| `en_dicts/cn_en.txt` | 当前全拼中英混输词库。 |
| `en_dicts/cn_en_*.txt` | 其他拼音/双拼方案的中英混输映射。 |

## Lua 脚本

| 文件 | 作用 |
| --- | --- |
| `lua/select_character.lua` | 以词定字。 |
| `lua/date_translator.lua` | 日期、时间、星期、时间戳输入。 |
| `lua/lunar.lua` | 农历相关输入。 |
| `lua/unicode.lua` | Unicode 输入。 |
| `lua/number_translator.lua` | 数字和金额大写。 |
| `lua/calc_translator.lua` | 计算器。 |
| `lua/corrector.lua` | 错音错字提示。 |
| `lua/autocap_filter.lua` | 英文自动大写。 |
| `lua/v_filter.lua` | `v` 模式符号优先。 |
| `lua/pin_cand_filter.lua` | 置顶指定候选。 |
| `lua/long_word_filter.lua` | 长词优先。 |
| `lua/reduce_english_filter.lua` | 降低部分英文候选优先级。 |
| `lua/search.lua` | 部件拆字辅码搜索。 |
| `lua/force_gc.lua` | Lua 垃圾回收辅助。 |
| `lua/*spacer.lua` | 空格处理相关脚本，当前不是主线重点。 |
| `lua/cold_word_drop/` | 冷词过滤相关脚本，当前不是主线重点。 |

## OpenCC 文件

| 文件 | 作用 |
| --- | --- |
| `opencc/emoji.json` | emoji 转换配置。 |
| `opencc/emoji.txt` | emoji 映射词表。 |
| `opencc/others.txt` | 其他 OpenCC 映射。 |

## 平台目录

| 文件夹或文件 | 作用 |
| --- | --- |
| `platforms/macos/` | macOS 鼠须管配置。 |
| `platforms/macos/squirrel.yaml` | 鼠须管主前端配置。 |
| `platforms/macos/squirrel.custom.yaml` | 鼠须管本机补丁和主题选择。 |
| `platforms/macos/squirrel-themes/` | 鼠须管皮肤参考图和说明。 |
| `platforms/windows/` | Windows 小狼毫配置。 |
| `platforms/windows/weasel.yaml` | 小狼毫前端配置。 |
| `platforms/linux/` | Linux 配置预留目录。 |
| `platforms/ios/` | iOS iRime 配置示例。 |
| `platforms/android/` | Android Hamster 配置示例。 |

## 可选目录

| 文件 | 作用 |
| --- | --- |
| `optional/t9.schema.yaml` | 九宫格输入方案，当前未启用。 |
| `optional/key_bindings.yaml` | 快捷键模板。 |
| `optional/punctuation.yaml` | 标点模板。 |
| `optional/pinyin.yaml` | 拼音规则模板。 |
| `optional/symbols.yaml` | 原始符号表。 |
| `optional/symbols_caps_v.yaml` | 大写 V 符号表。 |

## 文档目录

| 文件 | 作用 |
| --- | --- |
| `docs/FILE_INDEX.md` | 当前文件索引。 |
| `docs/Rime配置说明.md` | 更完整的配置说明和历史记录。 |

## 生成物和本机状态

| 文件夹或文件 | 作用 |
| --- | --- |
| `build/` | Rime 部署生成的编译缓存。 |
| `rime_ice.userdb/` | 本机输入习惯数据库。 |
| `installation.yaml` | 本机安装元数据。 |
| `user.yaml` | 本机用户元数据。 |
| `.DS_Store` | Finder 状态文件。 |

这些内容不适合进 Git，已经由 `.gitignore` 排除。
