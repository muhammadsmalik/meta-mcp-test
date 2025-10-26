# Meta Ads Report Generator - Documentation Index

## 📚 Available Documentation

### 1. **QUICK-START-GUIDE.md** ⚡ (START HERE)
**For:** Users who want to understand and use the system quickly
**Length:** ~3 pages
**Contains:**
- What it does (elevator pitch)
- MCP-only data collection principle
- 3-step process overview
- Quick commands
- Key features
- Example usage

**Use when:** You want a fast overview before diving in

---

### 2. **FRAMEWORK.md** 📖 (COMPREHENSIVE)
**For:** Agencies implementing the full system, developers extending it
**Length:** ~60 pages (1000+ lines)
**Contains:**
- Complete Phase 1: Template Learning (Steps 1-4)
- Complete Phase 2: Client Setup & Data Collection (Steps 5-7)
- **NEW Phase 2.5: Data Compilation (Step 8)** - "Ammunition File"
- **NEW Phase 2.75: Structure Planning (Step 9)** - Report Architecture
- Complete Phase 3: AI Analysis & Insights (Steps 10-11)
- **NEW Phase 3.5: HTML Generation (Step 12)** - Interactive Report
- Complete Phase 4: Review & Delivery (Steps 13-14)
- Complete Phase 5: Continuous Improvement (Step 15)
- Advanced features (batch processing, white-label, scheduling, integrations)
- Usage scenarios
- Pricing models

**Use when:** You need complete technical documentation or want to customize the system

---

### 3. **/.skills/meta-ads-report-generator.md** 🤖 (EXECUTABLE)
**For:** Claude Code to execute report generation
**Length:** ~10 pages
**Contains:**
- ⚠️ **MCP-ONLY enforcement rules** (CRITICAL section)
- When to invoke this skill
- Question handling protocol (explore before answering)
- Detailed workflow (8 steps with exact MCP calls)
- Key metrics to collect
- Chart specifications
- AI analysis prompts
- Error handling
- Best practices

**Use when:** Claude Code needs to know exactly how to generate a report

---

## 🔑 Key Principles (ALL DOCS)

### 1. MCP-Only Data Collection
```
✅ ONLY USE:
- mcp__meta-ads__search (find accounts)
- mcp__meta-ads__fetch (get details)
- mcp__meta-ads__get_insights (all performance data)
- mcp__meta-ads__get_ad_image (creative downloads)
- Write tool (final output only)

❌ NEVER USE:
- Bash/shell commands
- File system operations (cat, grep, find, ls, mkdir)
- Python/Node scripts
- Any command-line tools
```

### 2. Explore Before Answering
```
When uncertain about ANYTHING:
1. Use mcp__meta-ads__search to explore
2. Use mcp__meta-ads__fetch for details
3. Present findings to user with options
4. Wait for user confirmation
5. Never guess or assume
```

### 3. Data Flow
```
MCP Tools → In-Memory Structure → AI Analysis → HTML Generation → Write to File

NO intermediate file operations
NO bash commands during data collection
NO assumptions without MCP verification
```

---

## 🚀 Quick Start for New Users

```bash
# 1. Read the Quick Start Guide
cat QUICK-START-GUIDE.md

# 2. Generate your first report
"Generate a report for [Client Name] for [Month Year]"

# 3. System will:
   - Search for accounts via MCP
   - Show you options
   - Collect data via MCP only
   - Generate HTML report
   - Save using Write tool

# 4. Review output
open /path/to/report.html
```

---

## 📊 Generated Report Contents

Every report includes:
1. **Executive Summary** - Key metrics, snapshot, top insight
2. **ROI & Conversions** - Funnel, efficiency, cost analysis
3. **Campaign Performance** - Top/underperformers, recommendations
4. **Demographics** - Age, gender, audience insights
5. **Geographic** - Regional performance, efficiency
6. **Creative Analysis** - Top ads with images, format insights
7. **Trend Analysis** - Daily/weekly performance
8. **A/B Tests** - Results and recommendations (if applicable)
9. **Action Plan** - Prioritized recommendations

---

## 🎯 Example Output

**Input:**
```
"Generate a report for Corvan for October 2025"
```

**System Actions:**
1. ✅ `mcp__meta-ads__search` → finds "Corvan Shopee CPAS"
2. ✅ Confirms with user
3. ✅ 8 parallel `mcp__meta-ads__get_insights` calls
4. ✅ Downloads 5 ad images via `mcp__meta-ads__get_ad_image`
5. ✅ AI analyzes 127 data points
6. ✅ Generates 14-page HTML report
7. ✅ Saves via Write tool

**Output:**
- `corvan-october-2025-report.html` (interactive, print-ready)
- 12 embedded interactive charts
- 5 ad creative images
- 18 strategic insights
- 6 prioritized recommendations

**Time:** ~4 minutes total

---

## 🔧 Technical Architecture

### Data Collection (Steps 1-7)
```
User Input
    ↓
MCP: Search Accounts
    ↓
MCP: Fetch Account Details
    ↓
MCP: Get Insights (account/campaign/ad/demographics/geo)
    ↓
MCP: Get Ad Images
    ↓
In-Memory Data Structure
```

### Data Processing (Steps 8-9)
```
In-Memory Data
    ↓
Compile "Ammunition File" (structured JSON)
    ↓
Plan Report Structure
    ↓
Map Charts & Assets
```

### Report Generation (Steps 10-12)
```
AI Analysis Engine
    ↓
Generate Insights & Recommendations
    ↓
Create HTML with Embedded Charts
    ↓
Write to File (final step only)
```

---

## 🎓 Best Practices

### For Users:
1. Always specify exact time periods
2. Confirm account selection when multiple found
3. Review insights before delivery
4. Provide feedback for continuous learning

### For Developers:
1. **Always use MCP tools** - never bash/shell
2. **Explore before assuming** - use search/fetch
3. **Keep data in memory** - no intermediate files
4. **Validate with user** - confirm before proceeding
5. **Show progress** - let user see what's happening

---

## 📞 Support

- **Questions?** Read QUICK-START-GUIDE.md
- **Deep dive?** Read FRAMEWORK.md
- **Issues?** Check skill file for execution details
- **Feedback?** Update via continuous learning (Step 15)

---

## 🔄 Recent Updates

### v2.0 (Current)
- ✅ Added Step 8: Data Compilation ("Ammunition File")
- ✅ Added Step 9: Structure Planning (report architecture)
- ✅ Added Step 12: HTML Generation (interactive reports)
- ✅ Emphasized MCP-only data collection throughout
- ✅ Added "Explore Before Answering" protocol
- ✅ Created executable skill file for Claude Code

### v1.0
- Initial framework with 5 phases
- Template learning system
- Basic data collection
- Markdown report generation

---

**Next Steps:** Start with QUICK-START-GUIDE.md, then try generating your first report!
