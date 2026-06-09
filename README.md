# Image Prompt Reverse Skill

一个强大的 AI 图片反推提示词工具，能将图片转换为结构化的、高质量的生成提示词（Prompt）。

专为 Grok / xAI 技能系统设计，也适合作为独立提示工程模板使用。

## 特性
- **低交集、弱连接**：使用精确、独立的关键词和艺术术语
- **结构化输出**：清晰分块，便于直接组合成完整 Prompt
- **精确像素尺寸**：自动识别图片宽高
- **纯描述词**：无多余结构名称，干净可直接复制

## 输出结构
1. 画面质感 + 人物审美 + 服饰材质
2. 动作姿态
3. 视觉重点
4. 光线方式
5. 互动对象
6. 人物状态
7. 场景氛围
8. 图片尺寸 (如 1344*896)

## 使用方法
在 Grok 中输入：
- “用 image-prompt-reverse 分析这张图”
- “反推这张图片”
- 或直接上传图片后说 “反推prompt”

## 示例输出
```
cinematic glossy, ethereal beauty, porcelain skin, glitter highlight, pink crystal ornate headdress, feather boa, sheer fabric

prone reclining, head tilt, direct gaze, hand under chin

face close-up, eyes, crystal dangling ornaments, braided hair

soft window light, rim lighting, warm glow, sparkling highlights

white fluffy fur

serene, seductive, youthful

dreamy boudoir, luxurious soft, pastel fantasy

1344*896
```

## 部署到 Grok
1. 将 `SKILL.md` 放入你的 Grok 技能目录
2. 重启或刷新技能

## License
MIT License - 详见 LICENSE 文件
