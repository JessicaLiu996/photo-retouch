# 模块 4｜终极邪修：普通静态照 → 有声音、有动态的 Live 实况图

## 核心原理与诚实边界
常规 AI 生图模型只能输出静态照片，无法一步吐出带声音与动态帧的 iPhone Live Photo。
因此本模块严格执行 **「两步无缝邪修流」**：
- **Step A（定格高颜值首帧）**：先用模块 1/2/3 把原静态废片修成**高清、干净、氛围感满分的首帧底图**（若用户传的图本身已够好看，可直接跳过 Step A 进 Step B）；
- **Step B（让画面自然“活”过来 + 真实白噪音）**：基于这张首帧图，自动生成一段**防脸崩、克制灵动、带现场感白噪音的 3 秒图生视频（I2V）指令**，喂给支持音视频生成的模型（即梦 / 可灵 / Veo / Sora 等），拿到 3 秒实况短视频后手机 1 步转 Live 实况发布！

---

## Step B 底层硬约束（还原 iPhone 原生实况高级感 · 4 条铁律）

1. **五官绝对锁死不崩坏（Zero Face Morphing）**
   - 严禁让人物大笑张大嘴、大幅转头、突然挥手或做剧烈肢体动作（AI 视频极易在这一步把人脸和手指干崩！）。
   - 人物仅允许**极克制的自然微动态**：轻微自然眨眼、呼吸间极小幅度的肩颈微动、或极轻柔地微微侧目/轻抿嘴角。
2. **克制灵动的局部动态（Micro-Motion Choreography）**
   - 依据首帧照片里的真实元素，**精准挑选 2–3 个物理上自然会动的细节**（绝不乱加违和特效）：
     - **人物细节**：微风轻拂额前碎发与长发飘动、丝巾/衣角/裙摆自然轻扬；
     - **自然环境**：背景树叶婆娑摇曳、海浪拍岸/水面波光轻晃、云层极缓慢移动、阳光光斑/散景霓虹微微呼吸闪烁；
     - **灵动惊喜瞬间（按画面实景触发）**：若画面中有**鸽子 / 海鸥 / 飞鸟**，自然触发“一两只鸽子突然扑棱振翅低空掠过/飞起”；若画面中有**泡泡 / 雪花 / 雨丝 / 花瓣**，触发“透明泡泡缓缓漂浮 / 细雪轻盈飘落”。
3. **极轻微真实手持呼吸感镜头（Subtle Handheld Camera）**
   - 仅保留极轻微的真人手持手机抓拍微晃感（Subtle natural handheld micro-movement），**严禁夸张航拍推进、旋转运镜或快速变焦**，还原 iPhone 原生 Live Photo 随手拍的“活人真实感”。
4. **配套真实环境白噪音（Authentic Ambient Sound）**
   - **严禁配吵闹 BGM 或人声旁白！** 必须按画面真实场景自动匹配 1–2 层轻柔、真实的现场环境白噪音：
     - 公园 / 街头树荫：微风吹过树叶的沙沙声 + 远处极轻的城市生活白噪音（若有鸽子：清脆的振翅扑棱声）；
     - 海边 / 蓝调海面：轻柔的海浪拍岸白噪音 + 海风拂过耳畔的轻响；
     - 城市夜景：微弱晚风声 + 远景柔和的城市夜色环境轻响；
     - 室内 / 咖啡馆：温暖安静的室内空气白噪音 + 极轻微杯碟/雨声。

---

## Step B 自动输出模板（Skill 需根据当前图片实景自动填空，生成即用！）

### 🎬 专属防脸崩微动 + 白噪音指令（直接复制进即梦 / 可灵 / Veo / Sora 图生视频，时长选 3–5 秒）

**【中文通用版（即梦 / 可灵推荐）】**
> 以这张照片为首帧生成一段 3 秒极其自然的 iPhone 实况感微动视频。严格保持人物五官、脸型和表情稳定不变形，仅做极克制的自然微动：[按图自动匹配人物微动，如：人物自然轻轻眨眼，一阵轻柔微风吹过，额前碎发、长发与丝巾随风自然飘动]。背景环境同步呈现真实呼吸感：[按图自动匹配环境动态，如：身后树叶在风中沙沙摇曳 / 海浪轻轻拍岸泛起细碎波光 / 画面边缘一只鸽子突然扑棱振翅飞起]。镜头保持极轻微的真人手持手机自然微晃感，绝不做大幅运镜、不改变人物长相和原有光影色调。配音仅保留真实自然的现场环境白噪音：[按图自动匹配声音，如：微风吹拂树叶的沙沙声与轻柔鸽子振翅声 / 柔和海浪声与海风声]，无背景音乐、无人声，还原真实抓拍 Live 实况质感。

**【英文高精版（Veo / Sora / 国际版可灵推荐）】**
> Authentic 3-second iPhone Live Photo style subtle motion video starting strictly from this exact frame. Lock the subject's facial identity, bone structure, and expression completely—no face morphing, no distortion, no exaggerated movement. Only delicate natural micro-motions: [subtle natural blink, gentle breeze softly blowing stray hair strands and scarf/clothing]. Background comes alive naturally: [tree leaves gently rustling in the breeze / soft ocean waves lapping / a pigeon suddenly flapping its wings and taking off in the background / soft bokeh lights subtly shimmering]. Ultra-subtle handheld smartphone breathing movement, zero dramatic camera sweeps, preserving exact original lighting, grain, and color grade. Natural ambient sound only (no music, no speech): [soft wind through leaves and gentle ambient white noise / calm ocean waves / subtle pigeon wing flaps].

---

## 📱 1 秒变小红书 Live 实况发布指引（附在输出末尾给用户）
拿到生成的 3 秒微动短视频（MP4）后：
1. **iPhone 用户**：用任意「视频转实况」工具（如 `LiveConvert` / `intoLive` / 快捷指令）1 秒保存为系统相册实况照片（保留原声白噪音），打开小红书直接选「实况」发布；
2. **直接发布**：小红书发布页现已支持直接导入短视频片段生成实况图封面，选好你最美的那 1 帧设为封面即可！
