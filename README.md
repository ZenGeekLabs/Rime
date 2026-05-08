# Rime Configuration

这是我的个人 Rime 输入法配置，当前主力方案是 **雾凇拼音全拼 `rime_ice`**，当前主要使用平台是 **macOS 鼠须管 Squirrel**。

这个仓库的目标是：

- 根目录保留跨平台 Rime 核心配置。
- `platforms/` 保存不同平台的前端配置。
- `optional/` 保存暂时不用的可选方案和模板。
- 本机生成物、用户数据库和系统垃圾文件不进入 Git。

## 当前结构

![Rime 配置目录分类图](docs/assets/rime-config-structure.png)

```text
.
├── default.yaml
├── rime_ice.schema.yaml
├── rime_ice.dict.yaml
├── melt_eng.schema.yaml
├── melt_eng.dict.yaml
├── radical_pinyin.schema.yaml
├── radical_pinyin.dict.yaml
├── custom_phrase.txt
├── symbols_v.yaml
├── squirrel.yaml -> platforms/macos/squirrel.yaml
├── squirrel.custom.yaml -> platforms/macos/squirrel.custom.yaml
├── cn_dicts/
├── en_dicts/
├── lua/
├── opencc/
├── platforms/
├── optional/
└── docs/
```

## 核心配置

- `default.yaml`：全局配置，控制启用方案、候选词数量、中英文切换、通用标点和快捷键。
- `rime_ice.schema.yaml`：当前主输入方案，雾凇拼音全拼。
- `rime_ice.dict.yaml`：中文词库入口，挂载 `cn_dicts/`。
- `melt_eng.schema.yaml` / `melt_eng.dict.yaml`：英文和中英混输支持。
- `radical_pinyin.schema.yaml` / `radical_pinyin.dict.yaml`：部件拆字反查支持。
- `custom_phrase.txt`：个人短语和自定义词，适合手动维护。
- `symbols_v.yaml`：当前启用的 `v` 模式符号表。

## 平台配置

- `platforms/macos/`：macOS 鼠须管配置和皮肤资料。
- `platforms/windows/`：Windows 小狼毫配置。
- `platforms/linux/`：Linux 平台配置预留目录。
- `platforms/ios/`：iOS iRime 配置示例。
- `platforms/android/`：Android Hamster 配置示例。

根目录下的 `squirrel.yaml` 和 `squirrel.custom.yaml` 是软链接，用来让鼠须管仍然从 Rime 根目录读取配置。

## 可选配置

`optional/` 里的文件当前不生效，只作为备用或参考：

- `t9.schema.yaml`：九宫格输入方案。
- `key_bindings.yaml`：快捷键模板。
- `punctuation.yaml`：标点模板。
- `pinyin.yaml`：拼音规则模板。
- `symbols.yaml`：原始符号表。
- `symbols_caps_v.yaml`：大写 V 符号表。

## 个人加词

少量个人词、项目名、人名、邮箱、常用短语，放在：

```text
custom_phrase.txt
```

格式：

```text
词条<Tab>编码<Tab>可选权重
```

示例：

```text
ZenGeekLabs	zgl	100
我的邮箱	wdyx	100
```

不要直接改 `cn_dicts/base.dict.yaml`、`cn_dicts/ext.dict.yaml`、`cn_dicts/tencent.dict.yaml` 这类上游大词库。

## 不进 Git 的内容

这些是本机状态或生成物，已经在 `.gitignore` 中排除：

```text
.DS_Store
build/
*.userdb/
installation.yaml
user.yaml
```

说明：

- `build/` 是部署生成物，重新部署会生成。
- `rime_ice.userdb/` 是本机输入习惯数据库，不建议上传。
- `installation.yaml` 和 `user.yaml` 是本机元数据。

## 部署

macOS 鼠须管重新部署：

```sh
"/Library/Input Methods/Squirrel.app/Contents/MacOS/Squirrel" --deploy
```

轻量重载：

```sh
"/Library/Input Methods/Squirrel.app/Contents/MacOS/Squirrel" --reload
```

## 文档

- `AGENTS.md`：给 AI 工具读取的维护说明。
- `docs/FILE_INDEX.md`：当前仓库文件索引。
- `docs/Rime配置说明.md`：较完整的历史说明文档。
