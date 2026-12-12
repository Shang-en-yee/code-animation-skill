> **历史快照**　本仓库为 2026 年 11–12 月的存档，后续维护迁移至 [github.com/Shaun-wei-ly](https://github.com/Shaun-wei-ly)。

---

# code-animation-skill（历史快照）

面向 agent 的动画生产流程包：由 `storyboard.json` 生成 1–2 分钟短片的完整链路，含校验、渲染与自动质检。

由《引力》一片的生产流程抽取而成，目标是将该流程的**验收标准**而非渲染代码移交给其他执行者。

## 背景

首片制作中的主要返工来源为验收标准缺失，具体表现为三类：

| 现象 | 实际原因 |
|---|---|
| 「运动感不足」 | 信息密度不足，而非运动幅度不足 |
| 结构与标注投入最大 | 二者对观感的贡献低于预期，但影响信息密度指标 |
| 更换编码器后指标下降 | 测量对象为编码产物而非源帧 |

因此本包的核心内容为判定标准，代码量次之。

## 组成

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 完整流程、六层架构、五条实现约束 |
| `reference/thresholds.json` | 四项可量化验收阈值 |
| `reference/findings.md` | 指标设计与校准依据 |
| `reference/palette.json` | 配色与各层 alpha 校准值 |
| `templates/shots/*.json` | 八个镜头模板参数 |
| `examples/gravity.storyboard.json` | 一支 117 秒成片的完整分镜 |

## 流程

```bash
python scripts/lint.py storyboard.json                          # 1. 校验分镜
python scripts/build.py storyboard.json out.html                # 2. 注入分镜
python scripts/render.py --html out.html --duration 117 \
       --fps 30 --out film.mp4                                  # 3. 渲染（约 0.5 秒/帧）
python scripts/measure.py --frames frames/                      # 4. 质检（测源帧）
python scripts/make_audio.py score.wav --storyboard storyboard.json
python scripts/mux.py --video film.mp4 --audio score.wav --out final.mp4
```

`measure.py` 未达阈值时返回非零退出码，用于无人值守流水线。

## 验收阈值

```json
{ "frame_diff_min": 1.5, "moving_ratio_min": 0.70,
  "coverage_min": 0.20, "luma_range": [16, 30] }
```

| 指标 | 定义 | 未达标后果 |
|---|---|---|
| `frame_diff` | 相邻帧平均差 | 画面近似幻灯片 |
| `moving_ratio` | 存在运动的帧占比 | 呈现卡顿 |
| `coverage` | 存在局部结构的像素占比 | 画面信息量不足 |
| `luma` | 平均亮度 | 低于 16 时结构不可辨；高于 30 时失去暗调 |

测量对象必须为源帧。编码后测量结果不可用于判定。

## 镜头模板

| kind | 画面 |
|---|---|
| `title` / `outro` | 开篇 / 落版 |
| `orbit` | 椭圆轨道与极坐标网格 |
| `precess` | 进动花瓣线与角度盘 |
| `elevator` | 三维线框舱与下落粒子 |
| `warp` | 透视时空网格与引线标注 |
| `evidence` | 透镜同心环与啁啾波形 |
| `blackhole` | 三维吸积盘与光子环 |

新镜头仅需实现 L2 主体层；L1 结构层与 L3 标注层复用 `polarGrid` / `ringTicks` / `drawInstrument` / `drawLeader`。

## 五条实现约束

1. 不使用 `ctx.shadowBlur`：软件渲染下约 5 秒/帧；改用 1/6 降采样 bloom
2. 路径与端点的驱动参数必须同源，否则元素逸出边界
3. 颗粒决定文件体积：α = 0.03 时 1080p30 约 50 KB/帧
4. 帧格式使用 JPEG：带颗粒的 PNG 编码耗时约为前者四倍
5. 亮度应通过内容层 alpha 调整，不使用 CSS `brightness`

## 安装与依赖

将目录置于 agent 的 skills 路径下即可，结构符合 `SKILL.md` 约定。

依赖：Python 3、opencv-python、numpy、scipy（配乐合成）；渲染需 Edge 或 Chrome；混音需 ffmpeg（`mux.py` 自动查找常见路径，亦可用 `FFMPEG` 环境变量指定）。

MIT License
