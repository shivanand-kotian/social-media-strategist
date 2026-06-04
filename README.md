# Liminal Social Media Strategist — Claude Skill

A Claude skill that acts as Liminal's LinkedIn editorial director. It decides what's worth posting, who it's for, and what angle to take — and pushes back when an idea doesn't meet the bar.

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/shivanand-kotian/social-media-strategist.git
   ```

2. Copy the skill folder to your Claude skills directory:
   ```bash
   cp -r social-media-strategist/liminal-social-strategist ~/.claude/skills/
   ```

3. Restart Claude Desktop.

## Usage

The skill is invoked by telling Claude to use the Liminal Social Media Strategist, or by referencing it in your prompt.

**Required inputs every time:**
- **Segment** — Tier 1 (fintech, PSP, cross-border, neobank), Tier 2 (exchanges, OTC, market makers), or Tier 3 (funds, family offices, banks)
- **Trigger** — what prompted the content: a product update, milestone, regulatory event, report, or calendar week

**Example prompt:**
> Use the Liminal Social Media Strategist. Segment: Tier 1 fintech. Trigger: We just published a stablecoin infrastructure report co-authored with PwC.

## Updating

When the skill is updated, pull the latest version and re-copy:
```bash
cd social-media-strategist && git pull
cp -r liminal-social-strategist ~/.claude/skills/
```

## Related Skills

- `liminal-brand-voice` — tone, writing rules, verified facts, and product language. The social media strategist references this skill for all copy execution.
