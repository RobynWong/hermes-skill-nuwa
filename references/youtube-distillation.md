# YouTube Content Distillation Notes

**Date**: 2026-05-02
**Context**: Using nuwa-skill to distill YouTube/Bilibili content creators

## Quick Start for YouTube/Bilibili Creators

### Step 1: Prepare Source Material

For best results with YouTube/Bilibili creators, prepare local materials:

| Material Type | Use |
|---------------|-----|
| Video subtitles (SRT/VTT) | Extract conversation style, terminology |
| Full video files | For videos without subtitles - use whisper for transcript |
| Creator's articles/blogs | Supplement with written content |

### Step 2: Download Subtitles

```bash
# Using yt-dlp with proxy
export http_proxy="http://172.23.192.1:7890"
export https_proxy="http://172.23.192.1:7890"

# Download Chinese subtitles
yt-dlp --write-subs --write-auto-subs --sub-lang zh \
  --skip-download -o "subtitle" "https://www.youtube.com/watch?v=VIDEO_ID"

# For Bilibili
yt-dlp --cookies-from-browser chrome "https://www.bilibili.com/video/BVxxxxx"
```

### Step 3: Trigger nuwa-skill

```
> 蒸馏一个B站的加密货币分析师"大镖客"
> 造一个[YouTube博主名字]的Skill
> 帮我蒸馏这个YouTube频道：[频道URL]
```

### Step 4: Provide Local Materials

nuwa-skill supports local materials - if you have better quality source material than web search provides, tell nuwa:

```
我这里有这个博主最近一个月的视频字幕，在 /path/to/subtitles/ 目录下
```

## Example Workflows

### Example 1: Distill "大镖客" (Crypto Analyst)

```bash
# Download recent videos
yt-dlp --download-sections "*2024-04*" \
  "https://www.bilibili.com/video/BVxxxxx" \
  --write-subs --write-auto-subs -o "dabiaoke"

# Then trigger nuwa
> 蒸馏一个B站的加密货币分析师大镖客
> 我有他的视频字幕素材，想基于这些蒸馏
```

### Example 2: Distill YouTube Tech Reviewer

```bash
# Get channel videos
yt-dlp --flat-playlist "https://www.youtube.com/@ChannelName" -o "channel"

# Download selected videos
yt-dlp --write-subs "https://www.youtube.com/watch?v=VIDEO_ID"

# Trigger distillation
> 蒸馏一个YouTube技术博主，他的内容主要是[主题]
```

## Key Points

1. **Local materials are higher quality** - User-provided PDFs, transcripts, and videos are weighted highest in nuwa's information source priority

2. **Chinese content**: For Chinese creators (Bilibili, Chinese YouTube), nuwa automatically prioritizes B站 video/xiao宇宙 podcast over zhihu/wechat sources

3. **Incremental updates**: After initial distillation, use nuwa's update mode to add new content:
   ```
   > 更新大镖客的skill，这是他最近的新视频
   ```

4. **Then optimize with darwin**: After distillation and some use:
   ```
   > 优化大镖客的skill
   ```

## Related Installed Skills

- **video-summarizer**: Quick content summary (different from distillation)
- **youtube-render-pdf**: Convert to structured PDF notes (different from thinking distillation)
- **bilibili-render-pdf**: Same for Bilibili
- **nuwa-skill**: Thinking framework distillation (THIS is the right one for "how X thinks")
- **darwin-skill**: Skill quality optimization

## References

- nuwa-skill GitHub: https://github.com/alchaincyf/nuwa-skill
- darwin-skill GitHub: https://github.com/alchaincyf/darwin-skill
- Author: 花叔 (alchaincyf)