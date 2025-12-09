## 自定义角色
### 添加自定义角色
#### 第1步
在`<根目录>/assets/chara/`文件夹中创建一个以角色名命名的文件夹，

如`warden`，然后将角色的所有表情图片放置于该文件夹中。

> refresh分支下，文件名即为显示的表情名，同时支持jpg和png格式。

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