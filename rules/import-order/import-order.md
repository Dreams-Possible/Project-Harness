# 依赖引入顺序规范

依赖从上到下按来源分组，项目内部依赖按文件位置由远及近排列。本规范适用于各语言的导入、包含和依赖引入语句。

## 分组顺序

1. **系统库和文件**：语言标准库、运行时或操作系统提供的库和文件。
2. **第三方库和文件**：由包管理器安装或随项目引入的外部依赖。
3. **项目内跨目录依赖**：当前文件之外目录中的项目库和文件，距离较远的在前。
4. **项目内同目录依赖**：与当前文件位于同一目录的项目库和文件，放在最后。

## 项目路径的远近

- 判断项目依赖时看它最终解析到的位置。相对路径、项目路径别名和工作区包名都按实际目录归类。
- 先引入需要向上跨越更多目录的依赖，例如 `../../` 在 `../` 之前。向上跨越的层数相同时，先引入还需要向下进入更多层目录的依赖。当前目录下的子目录依赖因此也排在同目录文件之前。
- 仅导入类型的语句按依赖来源归入对应组。依赖初始化或样式覆盖确实要求固定顺序时，保留必要顺序，并在相邻注释中说明原因。

## 示例

### C

```c
#include <stdio.h>

#include <curl/curl.h>

#include "../../core/config.h"
#include "../shared/log.h"

#include "view.h"
```

### Python

```python
from pathlib import Path

import requests

from ...config import app_config
from ..shared import format_path
from .panels import search

from .labels import format_label
```

### JSX / TSX

```tsx
import { readFile } from "node:fs/promises";

import { useState } from "react";

import type { AppConfig } from "../../config/AppConfig";
import { Container } from "../Container";
import { Panel } from "./panels/Panel";

import { formatLabel } from "./formatLabel";
```
