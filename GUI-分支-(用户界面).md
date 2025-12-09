## 使用方法
1. 从Release下载运行：
    1. 下载**本分支**最新Release版本
    2. 解压到任意文件夹
    3. 运行exe文件

2. 从源码运行：
    1. 下载项目代码
      ```bash
      git clone https://github.com/oplivilqo/manosaba_text_box.git
      git switch gui # 切换到本分支
      ```
    2. 安装依赖：
      ```bash
      pip install -r requirements.txt
      ```
    3. 运行程序：
      ```bash
      python main.py
      ```

3. 操作说明
   - 切换角色 - 使用选框选择目标角色和表情，也可以使用快捷键，具体请看设置
   - 输入文本 - 在聊天框或文本编辑器中输入想要添加的文本
   - 图片预览 - 在发送前预览图片效果
   - 生成图片 - 按下 `Ctrl+E` 键自动生成并发送

4. 字体字号及颜色说明：
   - 字体文件放置在`<根目录>/assets/fonts`文件夹中，然后打开设置即可修改
   - 字体大小和颜色可以在设置中修改
   - 关于强调字体颜色，如下图所示：
   <img width="800" alt="43ba3c2e-e3cd-420f-8672-b6b16a1b74a8" src="https://github.com/user-attachments/assets/159eedfb-2659-4dc0-ad96-53778dffe2bd" />

5. 表情匹配设置：
   - 表情匹配功能默认关闭，需要在设置中开启
   - 可以下载ollama运行本地模型，也可以使用deepseek的api，需要其它模型的话请自行在setting.yml里面添加
   - 情感匹配推荐使用ollama运行OmniDimen-4B-Emotion模型（我感觉又快又准）

6. ollama本地模型配置：
   - 下载并安装[ollama](https://ollama.com/download)
   - 如果不希望ollama把模型下载在c盘或者需要模型一直运行，需要设置环境变量，如：

    ```yaml
    OLLAMA_KEEP_ALIVE: 24h
    OLLAMA_MODELS: E:\Models
    ```

   - 运行`ollama run hf.co/OmniDimen/OmniDimen-4B-Emotion-GGUF-q4_K_M:Q4_K_M`然后等待模型下载完毕，这个模型在情感分析方面效率较高，推荐使用（分析时间大概500ms）
   - 模型下载完毕后，在cmd执行`ollama serve`，程序有开着似乎也行
   - 在设置内选择使用ollama，模型名称填写为`hf.co/OmniDimen/OmniDimen-4B-Emotion-GGUF-q4_K_M:Q4_K_M`，然后点击测试链接，或在主界面点击情感匹配并等待连接即可

## 自定义角色相关
### 添加自定义角色
#### 第1步
请下载需要的角色图片，放置于`<根目录>/assets/chara/<角色名>`文件夹中，
并统一命名格式为`<角色名> (<差分编号>)`，如：

```yaml
manosaba_text_box:
  assets:
    chara:
      warden:
        - warden (1).png
        - warden (2).jpg
```

> 注意角色名与编号之间的空格

#### 第2步
修改**2个**配置文件，位于`<根目录>/config`文件夹：
1. `chara_meta.yml`: 包含角色元数据及表情情感标注，在末尾添加：
```yaml
ema:                  # 填写角色名（与你的文件夹名相同）
  full_name: 樱羽艾玛  # 填写角色全名（仅用于可读性显示）
  emotion_count: 8    # 填写差分数量
  font: font3.ttf     # 填写使用的字体
  "无感情": [2,3]     # 填写无感情差分的编号，当与其它情感均不匹配时会选择这个发送
  "愤怒": [1,3]
  "嫌弃": [5]
  "疑惑": [5]
  "惊讶": [7]
  "伤心": [5]
  "害羞": [4,8]
  "开心": [2,6]
  "恐惧": [5]
  "无语": [5,3]
  "大笑": [6]
```
其中表情的情感标注不是必须的，如果不使用ai来自动匹配的话，可以整段删除（没有可选表情会回退回随机选择表情）

2. `text_configs.yml`: 包含角色名称的显示方法，在末尾添加：
```yaml
warden:
  - text: 典 # 文字内容
    position: [ 759, 63 ]  # 绝对坐标
    font_color: [ 195, 209, 231 ]  # 颜色RGB值
    font_size: 196  # 文字大小
  - text: 狱 # 下面以此类推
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

## To-Do List
1. 添加全局配置实例，统一管理所有配置 (v1.5)
2. 调整部分逻辑，比如启用情感匹配后预览不该随机刷新？ (v1.5)
3. 调整情感列表(感觉目前的分类不是很好用) (v1.5)
4. 程序界面外观优化? (v1.6)
5. 支持编辑人物名字的文字样式以及微调人物位置(v1.8)

## 已知 BUG
1. 强调字符只有半边时着色有问题（暂时没想着修）
2. 复杂的组合emoji无法正常显示，比如 👨‍👩‍👧‍👦 👨🏻‍👩🏼‍👧🏽‍👦🏾
3. 快捷键编辑页无法用滚轮滚动
