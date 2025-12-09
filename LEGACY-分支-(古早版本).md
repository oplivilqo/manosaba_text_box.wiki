此分支为项目的古早版本，虽然没什么新功能，但是没BUG

## 自定义角色
#### 第1步
在项目根目录，新建一个以角色名命名的文件夹，然后将角色的所有表情图片放置于该文件夹中，如图：

**注意:** 图片文件需要统一命名为 `<角色名> (<差分编号>).png` 

> 注意角色名和差分编号之间的空格
> 
> legacy 分支当前只支持png格式图片

```yaml
manosaba_text_box:
  hiro:    # 其她角色
    - hiro (1).png
    - hiro (2).png
    - ... 
  warden:  # 新角色
    - warden (1).png
    - warden (2).png
```

#### 第2步
在 `main.py` 的第 80 行，修改 `mahoshojo` 字典：

字段为 `emotion_count` 表情计数，`font` 使用的字体。

```python
# 角色配置字典
mahoshojo = {
    "ema": {"emotion_count": 8, "font": "font3.ttf"},     # 其她角色
    "warden": {"emotion_count": 2, "font": "font3.ttf}    # 新角色
}
```

#### 第3步
在 `main.py` 的第 100 行，修改 `text_configs_dict` 字典：

字段为 `text` 文本， `position` 位置，`font_color` 颜色，`font_size` 字体大小。

```python
# 角色文字配置字典 - 每个角色对应4个文字配置
text_configs_dict = {
    "nanoka": [  # 黑部奈叶香
        {"text":"黑","position":(759,63),"font_color":(131,143,147),"font_size":196},
        {"text":"部","position":(955,175),"font_color":(255, 255, 255),"font_size":92},
        {"text":"奈","position":(1053,117),"font_color":(255, 255, 255),"font_size":147},
        {"text":"叶香","position":(1197,175),"font_color":(255, 255, 255),"font_size":92}
    ],
}
```

## 快捷键配置
### 默认热键映射：
```yaml
- 1:	樱羽艾玛	Ctrl+1
- 2:	二阶堂希罗	Ctrl+2 
- 3:	橘雪莉	Ctrl+3
- 4:	远野汉娜	Ctrl+4
- 5:	夏目安安	Ctrl+5
- 6:	月代雪	Ctrl+6
- 7:	冰上梅露露	Ctrl+7
- 8:	城崎诺亚	Ctrl+8
- 9:	莲见蕾雅	Ctrl+9
- 10:	佐伯米莉亚	Ctrl+q
- 11:	黑部奈叶香	Ctrl+e
- 12:	宝生玛格	Ctrl+r
- 13:	紫藤亚里沙	Ctrl+t
- 14:	泽渡可可	Ctrl+y


- Enter: 自动生成图片并发送
- Alt+1-9: 切换角色本次表情(月代雪的差分多达18张因此无法自主切换到后9张）
- Ctrl+0: 查看当前角色
- Ctrl+Tab: 清除已加载的图片，释放空间
- Esc: 退出
```

### 修改按键映射
修改 `main.py` 的第 326 行起：
```python
# 发送消息快捷键
# 有些人会把发送消息的键设为 `ctrl+enter` ...
HOTKEY= "enter"

# 全选快捷键, 此按键并不会监听, 而是会作为模拟输入
# 此值为字符串, 代表热键的键名, 格式同 HOTKEY
SELECT_ALL_HOTKEY= "ctrl+a"

# 剪切快捷键, 此按键并不会监听, 而是会作为模拟输入
# 此值为字符串, 代表热键的键名, 格式同 HOTKEY
CUT_HOTKEY= "ctrl+x"

# 黏贴快捷键, 此按键并不会监听, 而是会作为模拟输入
# 此值为字符串, 代表热键的键名, 格式同 HOTKEY
PASTE_HOTKEY= "ctrl+v"

# 发送消息快捷键, 此按键并不会监听, 而是会作为模拟输入
# 此值为字符串, 代表热键的键名, 格式同 HOTKEY
SEND_HOTKEY= "enter"

# 是否阻塞按键, 如果热键设置为阻塞模式, 则按下热键时不会将该按键传递给前台应用
# 如果生成热键和发送热键相同, 则强制阻塞, 防止误触发发送消息
# 此值为布尔值, True 或 False
BLOCK_HOTKEY= False
```

## 进程白名单
_legacy分支暂不支持进程白名单功能_