# Sportswear Video Ad Skills

**运动鞋服短视频广告的 AI 制作流水线** — a 7-role agent skill pipeline for
making 15-second sportswear e-commerce video ads, by
[Ailsy](https://ailsy.asia).

Instead of one giant prompt, production is split into seven specialist
roles that hand work to each other with explicit inputs, outputs and
quality gates — the same way a small ad studio actually runs:

| Role | Skill | Job |
| --- | --- | --- |
| 00 | [`outfit-mood-00-production`](skills/outfit-mood-00-production/SKILL.md) | 总控调度：三窗流程、逐岗衔接、质量门与返修回流 |
| 01 | [`outfit-mood-01-product-analyzer`](skills/outfit-mood-01-product-analyzer/SKILL.md) | 商品解析：款色结构、原图附件锁、卖点与可见响应 |
| 02 | [`outfit-mood-02-ad-director`](skills/outfit-mood-02-ad-director/SKILL.md) | 导演：内容策划、人物定妆、生活切片单片方案 |
| 03 | [`outfit-mood-03-cinematographer`](skills/outfit-mood-03-cinematographer/SKILL.md) | 摄影：机位、光影、可辨分面、专项镜头 |
| 04 | [`outfit-mood-04-storyboard`](skills/outfit-mood-04-storyboard/SKILL.md) | 分镜：15 秒六字段实战分镜表、时轴与步态相位 |
| 05 | [`outfit-mood-05-video-prompt`](skills/outfit-mood-05-video-prompt/SKILL.md) | 出词：把核准分镜编译成视频模型中文提示词 |
| 06 | [`outfit-mood-06-reviewer`](skills/outfit-mood-06-reviewer/SKILL.md) | 质检：独立只读双审、阻断/返修分级、机械 Diff 核验 |

> Also available free on
> [Agensi](https://www.agensi.io/skills/sportswear-video-ad-pipeline-15s-e-commerce-ad-planner)
> as an 8-skill pack with an English entry skill that orchestrates the
> seven roles in a single session and delivers in your language.

## How it works

Production runs in three windows so context stays clean:

1. **内容策划** — read the product page and photos, verify real selling
   points, plan scene / outfit / activity per season.
2. **人物定妆** — generate a four-view character sheet (21:9) with a
   text-only prompt; the product itself always comes from real photos,
   never from the character image.
3. **视频出词** — product lock → director's plan → cinematography →
   timed storyboard → video prompt, with an independent reviewer gate
   before and after prompt compilation.

Default spec: **3:4, 15.00s**, every shot has a person in frame, natural
sound and action audio, no voiceover. Specs are parameters — change them
in the 00 skill for your platform.

## Quick start

Copy the `skills/` folders into your agent's skills directory
(e.g. `.agents/skills/`), then start from the production skill:

```text
使用 outfit-mood-00-production。
商品：[上传全套商品实图]，SKU 与配色：……
卖点：……
规格：3:4，15 秒。
先走窗 1 内容策划。
```

You will need: full product photos (all sides + outsole for shoes), the
product page or a selling-point brief, an image model for character
sheets, and a video model with multi-reference support. The skills are
tool-agnostic — swap in your own stack.

See [`examples/fictional-sneaker-brief.md`](examples/fictional-sneaker-brief.md)
for a worked example with an invented product.

## Design principles

- **一货一策** — every SKU/colorway gets its own scene, outfit and shot
  plan; batch jobs are actively de-duplicated against each other.
- **原图保真** — product structure, logos and details come from locked
  reference photos with an explicit attachment map; the model is never
  asked to invent product details.
- **卖点必须可见** — every selling point must map to a visible physical
  response on screen, or it does not ship.
- **独立质检** — the reviewer never creates; it only audits against the
  locked inputs, with blocking / rework / polish severity levels.
- **局部返修不推倒重来** — patch rules freeze approved shots and verify
  revisions with a mechanical diff.

## Roadmap

- [ ] Apparel variant (tops & pants structure checks)
- [ ] Sports-performance pipeline (fixed 8-shot athletic module)
- [ ] Daily-story pipeline (two-person dialogue module)
- [ ] English translation of the skill files

## License

MIT — use it for your own ads. A link back to
[ailsy.asia](https://ailsy.asia) is appreciated.

Built and maintained by [Ailsy](https://ailsy.asia), an AI advertising
studio making 15-second e-commerce video ads. Questions or collaboration:
czr5066@ailsy.asia
