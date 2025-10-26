# Meta Ads Report Generator Skill

## Description
Automatically generate comprehensive, data-driven Meta Ads performance reports by learning from existing templates and pulling real-time data via MCP. Transforms 8 hours of manual reporting into 4 minutes of automated intelligence.

## ⚠️ CRITICAL: MCP-ONLY DATA COLLECTION

### Absolute Rules for This Skill:

**✅ ALLOWED TOOLS ONLY:**
1. **mcp__meta-ads__search** - Find accounts by name
2. **mcp__meta-ads__fetch** - Get account details
3. **mcp__meta-ads__get_insights** - Get performance data (account/campaign/ad/demographic/geographic)
4. **mcp__meta-ads__get_ad_image** - Download ad creative images
5. **mcp__meta-ads__get_account_info** - Get account metadata
6. **Write** - Create final report HTML file(s)
7. **Read** - Only if reading existing template files

**❌ NEVER USE:**
- Bash/shell commands (no `cat`, `grep`, `find`, `ls`, `mkdir`, etc.)
- File system operations via command line
- Python/Node scripts
- Any data processing commands
- Directory creation commands

### Why MCP-Only?
- All Meta Ads data is accessible through MCP tools
- MCP provides structured, validated data
- No need for file system operations during collection
- Keep data in memory until final HTML generation
- Use Write tool only for final output

### When Uncertain:
1. **Search first**: Use `mcp__meta-ads__search` to explore
2. **Fetch details**: Use `mcp__meta-ads__fetch` for specifics
3. **Ask user**: Present options and wait for confirmation
4. **Never guess**: Don't assume account IDs or data structure

## When to Use This Skill
- User asks to "generate a performance report"
- User mentions "create a client report" for Meta Ads
- User wants to "analyze campaign performance" in report format
- User needs "monthly reporting" for Meta Ads accounts
- User says "report on" a specific account or time period

## Question Handling Protocol
**When uncertain about ANY detail:**
1. Use `mcp__meta-ads__search` to explore available data
2. Use `mcp__meta-ads__fetch` to get detailed information
3. Present findings to user with clear options
4. Wait for user confirmation before proceeding

**DO NOT:**
- Guess account IDs or details
- Assume data structure without checking
- Proceed without user confirmation
- Use bash/command-line to "check" or "verify" anything

## Core Capabilities

### 1. Template Learning (One-Time)
- Analyze uploaded example reports
- Extract structure, metrics, chart types, and style
- Identify required data points and visualizations
- Configure branding and terminology

### 2. Data Collection
- Connect to Meta Ads via MCP
- Fetch account, campaign, ad, demographic, and geographic data
- Download top-performing ad creative images
- Validate data completeness and quality

### 3. Report Generation
- Compile data into organized "ammunition file"
- Plan report structure and chart specifications
- Generate AI-powered insights and recommendations
- Create interactive HTML report with embedded charts
- Output print-ready PDF version

## Workflow Steps

### Step 1: Account Identification
```
IMPORTANT: If account name/ID is ambiguous or unknown:

1. Use mcp__meta-ads__search with the client name
2. For each returned account ID, use mcp__meta-ads__fetch to get details
3. Present all matching accounts to user with key details:
   - Account name
   - Account ID
   - Currency
   - Total lifetime spend
4. Ask user: "Which account should I use for the report?"
5. Wait for user selection

DO NOT:
- Guess the account ID
- Use bash commands to "check" accounts
- Proceed without clear confirmation
```

```
Ask user:
- Which account ID? (act_XXXXXXXXX) [or search if unknown]
- What time period? (e.g., "October 2025", "last 30 days")
- Any special requirements? (A/B tests, competitor benchmarks, etc.)
```

### Step 2: Data Collection Plan
```
Show user:
- Required API calls: 7-10
- Data points to collect: ~127
- Assets to download: 5+ images
- Estimated time: 2-3 minutes

Get confirmation to proceed
```

### Step 3: Execute Collection
```
⚠️ USE ONLY MCP TOOLS - NO BASH OR FILE COMMANDS

Required MCP calls (run in parallel when possible):

1. mcp__meta-ads__get_insights
   - object_id: act_XXXXXXXXX
   - level: "account"
   - time_range: {"since": "YYYY-MM-DD", "until": "YYYY-MM-DD"}
   - limit: 1

2. mcp__meta-ads__get_insights
   - object_id: act_XXXXXXXXX
   - level: "campaign"
   - time_range: {"since": "YYYY-MM-DD", "until": "YYYY-MM-DD"}
   - limit: 100

3. mcp__meta-ads__get_insights
   - object_id: act_XXXXXXXXX
   - level: "ad"
   - time_range: {"since": "YYYY-MM-DD", "until": "YYYY-MM-DD"}
   - limit: 50

4. mcp__meta-ads__get_insights
   - object_id: act_XXXXXXXXX
   - level: "account"
   - breakdown: "age"
   - time_range: {"since": "YYYY-MM-DD", "until": "YYYY-MM-DD"}
   - limit: 100

5. mcp__meta-ads__get_insights
   - object_id: act_XXXXXXXXX
   - level: "account"
   - breakdown: "gender"
   - time_range: {"since": "YYYY-MM-DD", "until": "YYYY-MM-DD"}
   - limit: 100

6. mcp__meta-ads__get_insights
   - object_id: act_XXXXXXXXX
   - level: "account"
   - breakdown: "region"
   - time_range: {"since": "YYYY-MM-DD", "until": "YYYY-MM-DD"}
   - limit: 10

7. For top 5 ads (by clicks or CTR):
   mcp__meta-ads__get_ad_image
   - ad_id: [from step 3 results]
   - access_token: [optional]

Show progress to user as each MCP call completes
```

### Step 4: Data Compilation
```
⚠️ Data organization happens IN MEMORY - NO file system operations

Store collected MCP data in structured format:
{
  "raw_data": {
    "account_summary": [MCP response from step 1],
    "campaigns": [MCP response from step 2],
    "ads": [MCP response from step 3],
    "demographics_age": [MCP response from step 4],
    "demographics_gender": [MCP response from step 5],
    "geographic_regions": [MCP response from step 6]
  },
  "assets": {
    "ad_images": [Base64 or URLs from step 7]
  },
  "processed_data": {
    "key_metrics": {...},  // Calculated from raw data
    "top_performers": {...},
    "chart_data": {...}
  },
  "metadata": {
    "account_id": "act_XXX",
    "report_period": {...},
    "data_completeness": "100%",
    "total_campaigns": X,
    "total_ads": X
  }
}

Present summary to user:
✅ X campaigns analyzed
✅ X ads evaluated
✅ X demographic segments
✅ X geographic regions
✅ X ad images collected
```

### Step 5: Structure Planning
```
Based on collected data, plan:
- Report sections (9 main sections)
- Chart types (12 visualizations)
- Asset placement (images, logos)
- Content dependencies (what needs AI analysis)

Show user the planned outline
```

### Step 6: AI Analysis
```
Generate insights:
- Top performers (why winning)
- Underperformers (what's wrong)
- Opportunities (untapped potential)
- Strategic recommendations (prioritized)

Use collected data to produce:
- 18+ insight paragraphs
- 6 recommendation sections
- 3 priority-based action lists
```

### Step 7: HTML Generation
```
⚠️ Use Write tool to create the final HTML report file

Generate complete, self-contained HTML report:
- Responsive HTML5 structure with inline CSS/JS
- Embedded Chart.js/D3.js visualizations
- Ad creative images (embedded as base64 or external URLs)
- Sticky navigation with smooth scrolling
- Print-to-PDF functionality

Write to file:
- Single index.html file (self-contained)
- OR separate files if assets are large:
  - /report-folder/index.html
  - /report-folder/assets/images/* (using Write tool for each)
  - /report-folder/data/report-data.json (optional, using Write tool)

DO NOT use bash/shell commands to create files or directories
ONLY use the Write tool for file operations
```

### Step 8: Review & Delivery
```
Present to user:
- Preview link (open in browser)
- Quick stats summary
- Key insights highlight
- Export options (PDF, PowerPoint, etc.)

Ask: "Would you like to make any edits before delivery?"
```

## Key Metrics to Collect

**Account Level:**
- spend, impressions, clicks, reach, frequency
- ctr, cpc, cpm
- video_views, landing_page_views, link_clicks
- conversions, actions

**Campaign Level:**
- Same as account, plus campaign names and objectives
- Budget information
- Start/end dates

**Ad Level:**
- Same as campaign, plus ad names and creative IDs
- Ad format types
- Creative URLs for image download

**Demographics:**
- Age groups: 18-24, 25-34, 35-44, 45-54, 55-64, 65+
- Gender: Female, Male, Unknown
- Performance by segment (CTR, CPC, reach, spend)

**Geographic:**
- Top 10 regions by spend
- Regional CTR, CPC, reach
- Efficiency comparisons

## Chart Types to Generate

1. **Key Metrics Table** - Executive summary comparison
2. **Conversion Funnel** - SVG diagram
3. **Campaign Bars** - Horizontal bar chart (by spend)
4. **CTR vs CPC Scatter** - Performance quadrant analysis
5. **Age Performance Bars** - Demographic breakdown
6. **Gender Donut** - Audience distribution
7. **Demographic Heatmap** - Age × Gender matrix
8. **Regional Bars** - Geographic performance
9. **Ad Gallery** - Image grid with metrics
10. **Daily Trend Line** - Time series (CTR, CPC)
11. **Weekly Summary** - Bar chart by week
12. **Budget Reallocation** - Comparison table

## AI Analysis Prompts

### For Top Performers:
```
Analyze this data: [campaign/ad metrics]
Why is this performing well? Consider:
- Creative format and messaging
- Targeting strategy
- Timing and placement
- Competitive advantages

Provide: 2-3 sentence explanation
```

### For Underperformers:
```
Analyze this underperforming campaign: [metrics]
Identify:
- Root cause (targeting, creative, competition, etc.)
- Specific issues to address
- Actionable recommendation

Provide: Problem + Solution (2-3 sentences each)
```

### For Opportunities:
```
Based on this performance data: [full dataset]
Identify 3 untapped opportunities:
- Segment showing high efficiency but low budget
- Format/creative type with strong engagement
- Geographic region with potential

For each: Current state + Recommendation + Expected impact
```

### For Recommendations:
```
Based on all analysis, generate prioritized recommendations:

High Priority (implement in 48 hours):
- 3 actions with highest expected ROI
- Include: what to do, expected impact, resources needed

Medium Priority (implement this week):
- 5 optimization actions

Low Priority (implement this month):
- 3 strategic initiatives
```

## Output Format

### HTML Report Structure:
```html
<!DOCTYPE html>
<html>
<head>
    <title>[Client Name] - [Period] Performance Report</title>
    <!-- Tailwind CSS, Chart.js, D3.js -->
</head>
<body>
    <nav><!-- Sticky navigation --></nav>

    <section id="executive-summary">
        <!-- Key metrics table, summary, top insight -->
    </section>

    <section id="campaigns">
        <!-- Campaign analysis + charts --></section>

    <section id="demographics">
        <!-- Age/gender breakdown + heatmap -->
    </section>

    <section id="creatives">
        <!-- Ad gallery with images + metrics -->
    </section>

    <section id="recommendations">
        <!-- Prioritized action cards -->
    </section>

    <footer><!-- Report metadata --></footer>

    <script>
        <!-- Interactive chart code -->
    </script>
</body>
</html>
```

## Error Handling

### If account not found:
```
Search for accounts matching: [user input]
Show: list of found accounts
Ask: "Which account did you mean?"
```

### If data incomplete:
```
Warn: "Missing data for: [X]"
Options:
- Proceed with available data (mark sections as "insufficient data")
- Try alternative date range
- Check account permissions
```

### If no ad images available:
```
Skip creative gallery section
Note in report: "Ad creative images not available for this period"
```

## Best Practices

1. **Always show progress** during data collection (don't leave user waiting silently)
2. **Validate date ranges** (ensure they're in the past and not too far back)
3. **Check for zero spend** campaigns/ads (exclude from analysis)
4. **Confirm before downloading** large numbers of images
5. **Offer preview** before final generation
6. **Save compilation data** for quick re-generation with edits

## Example Interaction

```
User: "Generate a report for Corvan for October 2025"