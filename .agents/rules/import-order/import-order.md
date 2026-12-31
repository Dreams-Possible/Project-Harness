# 依赖引入与顺序规范

本规范适用于各语言的导入、包含和依赖引入语句。所有依赖必须在文件开头的顶层静态声明，再按来源分组，项目内部依赖由远及近排列。

## 导入位置与方式（强制）

- 所有导入必须集中在文件开头，位于常量、变量、函数、类和可执行逻辑之前。导入区之前只能放文件头、注释、模块文档字符串及语言要求的前置声明。
- 禁止在函数、方法、类、回调、条件分支、循环、异常处理块或其他局部作用域中引入依赖。仅供类型检查的导入同样遵守此规则。
- 禁止任何形式的延迟导入、动态导入和按需加载代码模块，包括在文件顶层调用动态加载接口。禁止通过别名、反射、字符串执行、包装函数或运行时拼接模块路径变相加载依赖。
- Python 禁止 `__import__()`、`importlib.import_module()` 和惰性导入。JavaScript / TypeScript 禁止 `import()` 和运行时 `require()`。C / C++ 的头文件在文件开头集中包含，禁止按运行路径加载代码库。
- 遇到循环依赖、可选依赖或启动环境尚未就绪时，调整模块边界或拆分启动入口。不要为这些情况延后导入。普通的配置、图片、语言文本等数据读取不属于代码导入。

## 分组顺序

1. **系统库和文件**：语言标准库、运行时或操作系统提供的库和文件。
2. **第三方库和文件**：由包管理器安装或随项目引入的外部依赖。
3. **项目内跨目录依赖**：当前文件之外目录中的项目库和文件，距离较远的在前。
4. **项目内同目录依赖**：与当前文件位于同一目录的项目库和文件，放在最后。

## 项目路径的远近

- 除语言、运行环境或构建工具明确要求使用相对路径的特殊情况外，项目内依赖统一从当前项目根目录导入，同目录文件也遵守此规则。不得使用 `../`、`./` 或其他语言中等效的相对导入写法。
- 按依赖实际所在目录判断远近。使用路径别名或工作区包名时，先解析到实际目录再排序。
- 先引入从当前目录出发需要向上跨越更多层级的依赖。向上层数相同时，先引入向下进入层级更多的依赖。例如，当前文件位于 `src/features/search/` 时，依次引入 `src/config/`、`src/features/shared/`、`src/features/search/panels/` 中的依赖，最后引入同目录依赖。
- 仅导入类型的语句按依赖来源归入对应组。依赖初始化或样式覆盖确实要求固定顺序时，在文件顶部的导入区内保留必要顺序，并在相邻注释中说明原因。

## 示例

### C

```c
#include <stdio.h>

#include <curl/curl.h>

#include "src/core/config.h"
#include "src/features/shared/log.h"

#include "src/features/search/view.h"
```

### Python

```python
from pathlib import Path

import requests

from src.config import app_config
from src.features.shared import format_path
from src.features.search.panels import search

from src.features.search.labels import format_label
```

### JSX / TSX

```tsx
import { readFile } from "node:fs/promises";

import { useState } from "react";

import type { AppConfig } from "src/config/AppConfig";
import { Container } from "src/features/Container";
import { Panel } from "src/features/search/panels/Panel";

import { formatLabel } from "src/features/search/formatLabel";
```
