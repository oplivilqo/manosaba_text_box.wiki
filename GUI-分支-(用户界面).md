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
   - 字体文件放置在`<根目录>/assets/fonts`文件夹中，然后打开样式编辑页面即可修改
   - 关于强调字体颜色，如下图所示：
   <img width="800" alt="43ba3c2e-e3cd-420f-8672-b6b16a1b74a8" src="https://github.com/user-attachments/assets/159eedfb-2659-4dc0-ad96-53778dffe2bd" />

5. 表情匹配设置：
   - 表情匹配功能默认关闭，需要在设置中开启
   - 如果没有相关设置项，请先在`settings.yml`中修改：
   ```yaml
   sentiment_matching:
      display: true
   ```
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

7. 自定义图片样式：
   - 在样式编辑页面中选择一个配置文件然后开始编辑即可
   - 如果需要新建新的配置，需要在`styles.yml`中新建，可以复制一段现有的配置然后再在程序里编辑

8. 预加载设置说明：
    - 开启预加载能提升合成预览图的速度，但是会增加程序的内存占用，对于图片合成速度没有过高追求的话可以关闭
    - 关闭预加载只会让图片不会提前缓存，所以不需要随机表情或背景的话可以关闭对应的预加载设置，相应的图片在使用过一次后就能被正常缓存了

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
        - warden (3).webp
```

> 注意角色名与编号之间的空格

#### 第2步
修改**2个**配置文件，位于`<根目录>/config`文件夹：
1. `chara_meta.yml`: 包含角色元数据及表情情感标注，在末尾添加：
```yaml
ema:                  # 填写角色名（与你的文件夹名相同）
  full_name: 樱羽艾玛  # 填写角色全名（仅用于可读性显示）
  emotion_count: 11   # 填写差分数量
  font: font3.ttf     # 填写角色名字使用的字体
  offset: [-50,200]   # 填写偏移量，如果发现角色位置需要微调可以调这个
  scale: 0.65         # 填写缩放比例
  offsetX:            # 特定表情X轴偏移量
    "1": 0            # 键名为表情编号，值为偏移量
  offsetY:            # 特定表情Y轴偏移量
    "1": 0
  "平静": [3]
  "喜悦": [3,8]
  "喜爱": [6,11,10]
  "惊讶": [9]
  "困惑": [7]
  "无语": [4,7]
  "悲伤": [2,6,10,11]
  "愤怒": [1,4]
  "恐惧": [2,5]
```
其中表情的情感标注不是必须的，如果不使用ai来自动匹配的话，可以整段删除（没有可选表情会回退回随机选择表情）

2. `text_configs.yml`: 包含角色名称的显示方法，在末尾添加：
```yaml
warden:
  - text: 典 # 文字内容
    font_color: [ 195, 209, 231 ]  # 颜色RGB值
    font_size: 196  # 文字大小
  - text: 狱 # 下面以此类推
    font_color: [ 255, 255, 255 ]
    font_size: 92
  - text: 长
    font_color: [ 255, 255, 255 ]
    font_size: 147
  - text: ""
    font_color: [ 255, 255, 255 ]
    font_size: 1
```