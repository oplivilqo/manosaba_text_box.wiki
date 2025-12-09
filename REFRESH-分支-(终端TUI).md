## 安装与使用：

### 环境要求：

- **Git** 用于克隆仓库
- **Python** 3.11 或更高版本
- **uv** 包管理器（可选）


### 使用脚本快速启动
运行项目`script`目录下的`start_tui.sh`（Linux/macOS）或`start_tui.bat`（Windows）脚本
> 首次启动时，在配置好环境后需要重新启动脚本

### 手动安装
在安装之前，先克隆仓库：
```bash
# 克隆仓库
git clone https://github.com/oplivilqo/manosaba_text_box.git
cd manosaba_text_box
# 切换到 TUI 分支
git switch refresh
```

#### 方案一：使用 uv 安装（推荐）

1. 安装 uv

如果还没有安装 uv，请先安装：
```bash
curl -LsSf https://astral. sh/uv/install.sh | sh
```

或访问 [uv 官网](https://github.com/astral-sh/uv) 查看其他安装方式。

2. 创建虚拟环境并安装依赖

```bash
# 创建虚拟环境
uv venv

# 激活虚拟环境
# 根据你的系统在下面两条命令二选一
source . venv/bin/activate  # Linux/macOS
. venv\Scripts\activate  # Windows

# 安装依赖
uv sync
```

### 方案二：使用 pip 安装（兼容性）

1. 创建虚拟环境

```bash
# 创建虚拟环境
python -m venv .venv

# 激活虚拟环境
# 根据你的系统在下面两条命令二选一
source . venv/bin/activate  # Linux/macOS
. venv\Scripts\activate  # Windows
```

2. 安装依赖

```bash
pip install -r requirements.txt
```

#### 启动程序

安装完依赖后，在项目的 `src` 目录选择以下方式之一启动程序：

**TUI 界面版**

```bash
uv run python tui.py  # uv环境
python tui.py  # python 虚拟环境
```

**命令行版**

```bash
uv run python main.py  # uv环境
python main. py  # python 虚拟环境
```

## 自定义角色
### 添加自定义角色
#### 第1步
在 `<根目录>/assets/chara/` 文件夹中创建一个以角色名命名的文件夹，

如 `warden` ，然后将角色的所有表情图片放置于该文件夹中。

> `refresh` 分支下，文件名即为显示的表情名，同时支持jpg和png格式。

```yaml
manosaba_text_box:
  assets:
    chara:
      warden:
        - warden (1).png
        - warden (2).jpg
```

#### 第2步
在角色文件夹中新建配置文件`meta.yml`，格式如下：
```yaml
# 新角色信息，依次为全名、使用的字体
full_name: 典狱长
font: font3.ttf
# 新角色的文字配置（对话框上方角色的名字显示）
# 依次为文字内容、位置（x, y）、字体颜色（R, G, B）、字体大小
text_config:
  - text: 典
    position: [ 759, 63 ]
    font_color: [ 195, 209, 231 ]
    font_size: 196
  - text: 狱
    position: [ 948, 175 ]
    font_color: [ 255, 255, 255 ]
    font_size: 92
  - text: 长
    position: [ 1053, 117 ]
    font_color: [ 255, 255, 255 ]
    font_size: 147
  - text: ""
    position: [ 0, 0 ]
    font_color: [ 255, 255, 255 ]
    font_size: 1
```

### 删除自定义角色
直接删除`<根目录>/assets/chara/`中对应角色的文件夹即可

## 快捷键配置
按键映射配置位于 `<根目录>/config/keymap.yml` 文件中：

**注意:** 此分支的 `switch_character`(角色切换), `get_expression`(表情切换) 在以 `tui` 启动时不起作用

> 由于 `refresh` 分支支持多个平台，而库的支持不同，故不同平台需要分开配置。

```yaml
# Windows热键配置
win32:
  # 角色切换
  switch_character:
    - key: "ctrl+shift+1"
      param: 1
    - key: "ctrl+shift+2"
      param: 2
    - key: ...
      param: ...

  # 表情切换
  get_expression:
    - key: "ctrl+alt+1"
      param: 1
    - key: "ctrl+alt+2"
      param: 2
    - key: ...
      param: ...

  # 启动生成
  start_generate: "ctrl+e"
  # 发送图片
  send_image: "enter"
  # 删除缓存
  delete_cache: "ctrl+d"
  # 退出程序
  quit: "ctrl+q"
  # 暂停/继续
  pause: "ctrl+p"
  # 刷新角色列表
  reload: "ctrl+r"

# macOS热键配置
# control键表示为<ctrl>, option键表示为<alt>, command键表示为<cmd>
darwin:
  # 角色切换
  switch_character:
    - key: "<ctrl>+<shift>+1"
      param: 1
    - key: "<ctrl>+<shift>+2"
      param: 2
    - key: ...
      param: ...

  # 表情切换 (Alt+数字键)
  get_expression:
    - key: "<ctrl>+<alt>+1"
      param: 1
    - key: "<ctrl>+<alt>+2"
      param: 2
    - key: ...
      param: ...

  # 功能键
  start_generate: "<cmd>+e"
  send_image: "<enter>"
  delete_cache: "<ctrl>+d"
  quit: "<esc>"
  pause: "<ctrl>+<cmd>+r"
  reload: "<ctrl>+<cmd>+p"
```

## 进程白名单
修改 `<根目录>/config/process_whitelist.yml` 文件：

```yaml
# 进程名称不区分大小写
# windows
win32:
  - TIM.exe
  - QQ.exe
  - WeChat.exe
  - WeChatApp.exe
  - Weixin.exe

# macOS
darwin:
  - QQ
  - WeChat
```

## 常见问题 FAQ

**Q: 我应该选择 uv 还是 pip？**

A: 推荐使用 uv，因为：
- 安装速度快 10 倍
- 依赖解析更准确
- 内存占用更低
- 但如果你已经熟悉 pip，两者都可以用

**Q: 按快捷键没有反应？**

A: 请确保目标窗口在白名单中（在 TUI 界面中配置）

**Q: macOS 上无法运行？**

A: 请检查 `设置 > 隐私和安全 > 辅助功能 / 输入监控` 启用 `Python.app`
