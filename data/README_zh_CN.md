# colortty 中文说明

一个轻量级、零依赖的 Python 终端样式构造工具。它通过组合 ANSI 转义序列（颜色/样式）来返回带样式的字符串。

- [English README](../README.md)

## 要求

- Python 3.11+

## 安装

- 从 PyPI（发布后）：

```cmd
pip install colortty
```

- 从源码（当前仓库）：

```cmd
pip install .
```

## 使用

两种常见方式：

- 直接构造并应用到字符串：

```python
from src.colortty import colortty, ColorTTY

print(
    colortty("Hello")
    .set(ColorTTY.Color.red())
    .set(ColorTTY.BackgroundColor.blue())
    .make()
)
# -> "\033[31;44mHello\033[0m"
```

- 先构造可复用样式，之后应用：

```python
from src.colortty import colortty, ColorTTY

red_text = colortty().set(ColorTTY.Color.red())
print(red_text.make("Error:"))
print(red_text.set(ColorTTY.BackgroundColor.white(lighter=True)).make("Critical"))
```

### 更多示例

- 明亮（lighter）8 色：

```python
colortty("Bright red").set(ColorTTY.Color.red(lighter=True)).make()
```

- 256 色与真彩色（RGB）：

```python
colortty("Indexed").set(ColorTTY.Color.color_256(208)).make()
colortty("RGB").set(ColorTTY.Color.color(255, 128, 64)).make()
```

- 文本属性与背景：

```python
from src.colortty import bold, underline, sparking, inverse, invisible

colortty("Styled").set(bold()).set(underline()).set(sparking()).set(inverse()).set(invisible(False)).make()
colortty("Warn").set(ColorTTY.BackgroundColor.yellow(lighter=True)).set(bold()).make()
```

## API（简要）

- `colortty(s: str | None = None) -> Statement`
- `Statement.set(step) -> Statement`
- `Statement.make(s: str | None = None) -> str`
- `ColorTTY.Color`：`.black/.red/.green/.yellow/.blue/.magenta/.cyan/.white(lighter=False)`，`.color_256(index)`，`.color(r,g,b)`
- `ColorTTY.BackgroundColor`：与 `ColorTTY.Color` 相同方法
- 属性函数：`bold(enable=True)`，`underline(enable=True)`，`sparking(enable=True)`，`inverse(enable=True)`，`invisible(enable=True)`

## 许可证

MIT。参见 [LICENSE](../LICENSE)。
