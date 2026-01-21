---
name: mcdonald-info-query
description: 麦当劳账户信息查询工具。当用户需要查询麦当劳相关信息时使用，包括：(1) 查询可领取的优惠券，(2) 查看已有的优惠券，(3) 查看活动日历，(4) 查询麦当劳账户的任何信息。自动调用MCP工具获取数据，保存为JSON文件，并生成美观的HTML展示页面。
---

# McDonald's Info Query Skill

## Workflow

When user requests McDonald's account information, follow these steps:

### 1. Fetch Data from MCP Tools

Call all McDonald's MCP tools in parallel to gather complete information:

```
- mcp__mcd-mcp__now-time-info (get current time)
- mcp__mcd-mcp__campaign-calender (get activity calendar)
- mcp__mcd-mcp__available-coupons (get available coupons to claim)
- mcp__mcd-mcp__my-coupons (get user's claimed coupons)
```

### 2. Save Data as JSON

Save the fetched data to a JSON file named `mcdonald_data_{timestamp}.json` with this structure:

```json
{
  "update_time": "2026-01-20 14:30:00",
  "calendar": [...],
  "available_coupons": [...],
  "my_coupons": [...]
}
```

### 3. Generate HTML Display Page

Use the template from `assets/template.html` and replace placeholders:

- `{{UPDATE_TIME}}` - Current time from now-time-info
- `{{CALENDAR_CONTENT}}` - Format calendar data as HTML calendar items
- `{{AVAILABLE_COUPONS}}` - Format available coupons as coupon cards
- `{{MY_COUPONS}}` - Format user's coupons as coupon cards

#### HTML Formatting Guidelines

**Calendar Items:**
```html
<div class="calendar-item">
    <div class="calendar-date">2026-01-20</div>
    <div class="calendar-activity">活动名称和描述</div>
</div>
```

**Coupon Cards:**
```html
<div class="coupon-card">
    <div class="coupon-title">优惠券名称</div>
    <div class="coupon-price">¥9.9</div>
    <div class="coupon-validity">有效期: 2026-01-20 至 2026-01-25</div>
    <span class="coupon-status status-available">可领取</span>
</div>
```

For claimed coupons, use `status-claimed` class instead.

### 4. Save HTML File

Save the generated HTML as `mcdonald_info_{timestamp}.html` in the current directory.

### 5. Inform User

Tell the user:
- JSON data file location
- HTML display page location
- Brief summary of findings (number of available coupons, upcoming activities, etc.)

## Notes

- Always fetch all data sources to provide complete information
- Use parallel tool calls when possible for efficiency
- Handle missing or empty data gracefully with appropriate empty state messages
- Ensure HTML output is properly formatted and all placeholders are replaced