# What
关于工程的约定。


# Terminology

Define the scope of the word(property, option, ect).

## Config

- `description`：外部传入至内部的运行数据
- `in-memory`：false

## ConfigSet

- `description`：某方面一致的`Config`集合
- `in-memory`：false

## Parameter

- `description`：程序真正运行的依据，由配置和当前环境组成数据。
- `in-memory`：true
- `immutable`：true

## ParameterSet

- `description`: 某方面一致的`Parameter`集合
- `in-memory`：true
- `immutable`：true




