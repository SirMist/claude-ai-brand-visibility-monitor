[Claude AI Brand Visibility Monitor](https://apify.com/opspilot.cc/claude-ai-brand-visibility-monitor?fpr=data)

# Claude Brand Visibility Monitor

Track your brand's presence specifically on Claude AI (Anthropic).

## Features

- **Claude-Focused** - Dedicated monitoring for Claude AI
- **Brand Detection** - Find mentions of your keywords
- **Source Analysis** - See which sources Claude cites
- **Visibility Scoring** - Understand your brand presence level
- **Bulk Monitoring** - Track multiple keywords at once

## How It Works

1. Enter brand names or keywords to monitor
2. Receive visibility analysis for Claude AI
3. Get source citations and context

## Input

```
{
  "keywords": "your brand\nproduct name"
}
```

| Field | Required | Description |
| --- | --- | --- |
| Keywords | Yes | Brands/keywords to monitor |

## Output

```
{
  "keyword": "your brand",
  "platform": "claude",
  "mentioned": true,
  "sources": ["example.com"],
  "context": "mentioned in context..."
}
```

Each result shows mention status, sources, and context.

## How to Run

**On Apify:**

1. Go to the actor page
2. Fill in the input fields
3. Click "Start"

**Locally:**

```
npm install
APIFY_API_KEY=your_key node src/main.js
```

## Use Cases

- Claude-specific brand monitoring
- Anthropic ecosystem analysis
- Brand visibility on Claude
- Competitive research on Claude

## Free Tier Limits

Free users are limited to **5 runs per day** (reset at midnight UTC).

When the limit is reached, you'll see:

```
⚠️ Free tier limit reached (5 runs/day). Please upgrade to continue.
Visit https://apify.com/pricing to upgrade your plan.
```

Upgrade to a paid Apify plan to get unlimited runs.

## Limitations & Notes

- Claude API has higher costs - use selectively
- Results depend on Claude availability
- Some fields may be null

## License

MIT License - Free to use and modify.