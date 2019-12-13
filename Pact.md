# What
关于工程的约定。


# Terminology

Define the scope of the word(property, option, ect).

## Config

- `description`：外部传入至内部的运行数据
- `keep-in-memory`：false

## Parameter

- `description`：程序真正运行的依据，由配置和当前环境组成数据。
- `keep-in-memory`：true
- `immutable`：true

## ParameterSet

- `description`: 某方面一致的`Parameter`集合
- `keep-in-memory`：true
- `immutable`：true

## Workflow

- `description`: 控制，管理和组织程序路径（类似与event-souring的方式）
- `keep-in-memory`：false

## Work

- `description`: 定义任务，是组成`Workflow`的最小单位
- `keep-in-memory`：false

## WorkLocal

- `description`: 提供存储`Workflow`变量，获取`Parameter`入口，发布事件等等
- `keep-in-memory`：false

## Group

- `description`: 相同实例的集合
- `keep-in-memory`：true
- `suffix`：true



