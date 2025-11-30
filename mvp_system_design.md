# CampaignGuard AI - MVP System Design Document
## Phase 1: "The Campaign Safety Net" (Months 1-6)

---

## Executive Summary

**Product Vision:** "Autopilot for Campaign QA - Prevent million-dollar mistakes before they happen"

**MVP Objective:** Prevent catastrophic budget waste for Google Ads + Meta campaigns through automated validation and real-time monitoring.

**Target:** 50 performance marketing agencies ($500K-$2M annual ad spend)

**Core Value Prop:** Reduce campaign QA from 2-4 hours to 5 minutes while preventing 95% of configuration errors.

---

## Strategic Alignment

### From Refined Product Strategy:

**Phase 1 MVP Goals (Months 1-6):**
- Prevent catastrophic budget waste
- Platforms: Google Ads + Meta only
- Target: Performance marketing agencies
- Outcome: 50 customers, $50K MRR

**Top 3 Pain Points to Solve:**
1. ✅ Manual campaign setup takes 2-4 hours
2. ✅ Single misconfigured campaign can waste entire monthly budget in hours
3. ✅ No validation until campaign is live = reactive damage control

---

## MVP Agent Architecture

### Core Philosophy: **PREVENTION > CURE**

Instead of 9 agents, MVP focuses on **4 ESSENTIAL AGENTS** that directly prevent budget waste:

```
┌─────────────────────────────────────────────┐
│     ORCHESTRATOR AGENT (Claude 4.5)        │
│   Coordinates 4 specialized agents          │
└──────────────────┬──────────────────────────┘
                   │
       ┌───────────┼───────────┐
       │           │           │
┌──────▼─────┐ ┌──▼────┐ ┌───▼──────┐
│ PREVENTION │ │ SETUP │ │ MONITOR  │
│   TIER     │ │ TIER  │ │   TIER   │
└────────────┘ └───────┘ └──────────┘
```

---

## The 4 MVP Agents

### 1. Validation Agent 🛡️ [CORE - P0]

**Role:** Pre-launch campaign validation - the "TSA security checkpoint" before campaigns go live

**Why First:** This is THE killer feature. Prevents errors BEFORE any money is spent.

**Responsibilities:**

#### Critical Validation Checks (Must Have - MVP):

**Budget & Pacing Validation:**
```
Check: Will this budget exhaust too quickly?
Logic:
  - Estimate impressions based on audience size
  - Calculate estimated CPM from similar campaigns
  - Predict time to budget exhaustion
  - Alert if < 24 hours

Example Output:
❌ CRITICAL: Budget will exhaust in 2.3 hours
💡 Recommendation: Increase to $500/day OR reduce audience by 80%
📊 Evidence: Similar campaigns with 2.4M audience averaged $650/day
```

**Targeting Configuration Validation:**
```
Checks:
✅ Geographic targeting matches business locations
✅ Language settings align with target markets
✅ Device targeting appropriate for product type
✅ Age/gender demographics set (not defaulting to "all")
✅ Audience size within acceptable range (not too broad/narrow)

Example Output:
⚠️ WARNING: Location targeting set to "All countries"
💡 Your previous campaigns only converted in: US, CA, UK
📉 This will waste ~60% of budget on non-converting geos
[Fix Now] → Apply US, CA, UK targeting
```

**Tracking & Attribution Validation:**
```
Checks:
✅ Conversion tracking pixel installed
✅ UTM parameters properly formatted
✅ Conversion goals defined
✅ Google Analytics 4 linked (if applicable)
✅ Attribution window configured

Example Output:
❌ CRITICAL: No conversion tracking detected
⚠️ Impact: You won't know which ads drive results
🔧 Fix: Install conversion pixel on checkout page
[Generate Pixel Code] [Send to Developer]
```

**Creative & Landing Page Validation:**
```
Checks:
✅ Landing page URL is live (not 404)
✅ Landing page loads in <3 seconds
✅ Mobile-responsive (for mobile campaigns)
✅ Ad copy meets character limits
✅ Images meet platform specs (size, format)
✅ No policy violations (trademark, prohibited content)

Example Output:
❌ Landing page returns 404 error
❌ Ad image: 1200x800px (Required: 1200x628px)
✅ Ad copy length: OK
⚠️ Landing page load time: 4.2s (>3s threshold)
```

**Compliance & Policy Validation:**
```
Checks:
✅ GDPR consent mechanism (for EU campaigns)
✅ CCPA compliance (for CA campaigns)
✅ Ad policy compliance
✅ Trademark usage approved
✅ Age-gated content properly configured

Example Output:
❌ CRITICAL: EU targeting without GDPR consent banner
⚠️ Risk: Legal penalties up to 4% annual revenue
🔧 Required: Add consent management platform
```

**Bid Strategy Validation:**
```
Checks:
✅ Bid strategy appropriate for campaign goal
✅ Target CPA/ROAS realistic based on history
✅ Budget sufficient for bid strategy to learn
✅ Conversion tracking required for auto-bidding

Example Output:
⚠️ Target CPA bidding selected but no conversion tracking
💡 This won't work. Auto-bidding needs conversion data.
[Switch to Manual CPC] OR [Set up conversion tracking first]
```

#### Total Validation Checks: 47+ automated checks

**Technical Implementation:**

```python
class ValidationAgent:
    """
    Pre-launch campaign validator
    Uses Claude 4.5 with custom validation rules
    """

    def __init__(self):
        self.client = anthropic.Anthropic()
        self.rules_engine = ValidationRulesEngine()

    async def validate_campaign(self, campaign_data: dict) -> ValidationReport:
        """
        Main validation orchestration
        Returns: ValidationReport with severity levels
        """

        # Run parallel validations
        results = await asyncio.gather(
            self.validate_budget_pacing(campaign_data),
            self.validate_targeting(campaign_data),
            self.validate_tracking(campaign_data),
            self.validate_creative(campaign_data),
            self.validate_compliance(campaign_data),
            self.validate_bid_strategy(campaign_data)
        )

        # Use Claude to analyze patterns and provide insights
        analysis = await self.ai_analysis(campaign_data, results)

        return ValidationReport(
            health_score=self.calculate_health_score(results),
            critical_issues=[r for r in results if r.severity == "critical"],
            warnings=[r for r in results if r.severity == "warning"],
            recommendations=analysis.recommendations,
            prevent_launch=any(r.severity == "critical" for r in results)
        )

    async def validate_budget_pacing(self, campaign: dict) -> ValidationResult:
        """
        Predict if budget will exhaust too quickly
        """
        audience_size = campaign.get("targeting", {}).get("audience_size")
        daily_budget = campaign.get("budget", {}).get("daily_amount")

        # Estimate from similar campaigns in vector DB
        similar_campaigns = await self.vector_db.find_similar(campaign)
        avg_cpm = calculate_avg_cpm(similar_campaigns)

        estimated_impressions = (daily_budget / avg_cpm) * 1000
        hours_to_exhaust = (audience_size / estimated_impressions) * 24

        if hours_to_exhaust < 24:
            return ValidationResult(
                severity="critical",
                check="budget_pacing",
                message=f"Budget will exhaust in {hours_to_exhaust:.1f} hours",
                recommendation=f"Increase to ${calculate_recommended_budget(campaign)}/day",
                evidence=f"Based on {len(similar_campaigns)} similar campaigns"
            )

        return ValidationResult(severity="pass", check="budget_pacing")
```

**Agent Output Format:**

```json
{
  "campaign_id": "camp_123",
  "health_score": 76,
  "overall_status": "NEEDS_ATTENTION",
  "prevent_launch": true,
  "validation_timestamp": "2025-01-15T14:30:00Z",
  "critical_issues": [
    {
      "severity": "critical",
      "category": "tracking",
      "title": "No conversion tracking detected",
      "impact": "Cannot measure campaign success or optimize",
      "estimated_cost": "$2,234/month in untracked spend",
      "fix_action": "install_conversion_pixel",
      "fix_complexity": "medium",
      "fix_time_minutes": 15
    },
    {
      "severity": "critical",
      "category": "budget",
      "title": "Budget will exhaust in 2.3 hours",
      "impact": "Entire daily budget wasted before optimization possible",
      "estimated_cost": "$890 wasted per day",
      "fix_action": "increase_budget",
      "recommended_value": 500,
      "fix_complexity": "easy",
      "fix_time_minutes": 1
    }
  ],
  "warnings": [
    {
      "severity": "warning",
      "category": "targeting",
      "title": "Location targeting too broad",
      "impact": "60% of budget wasted on non-converting regions",
      "estimated_cost": "$340/week wasted",
      "fix_action": "narrow_targeting",
      "recommended_locations": ["US", "CA", "UK"]
    }
  ],
  "passed_checks": 23,
  "total_checks": 47,
  "recommendations": [
    "Focus targeting on top 3 performing geos",
    "Add negative keywords from previous campaigns",
    "Increase budget to allow 7-day learning period"
  ]
}
```

---

### 2. Guardian Agent ⚡ [CORE - P0]

**Role:** 24/7 real-time monitoring with auto-pause capability - the "circuit breaker" that prevents catastrophic waste

**Why Essential:** Single misconfigured campaign can waste entire monthly budget in hours (validated pain point)

**Responsibilities:**

#### Real-Time Monitoring (Every 5 Minutes):

**Budget Velocity Monitoring:**
```
Logic:
- Calculate spend rate: $/hour
- Compare to expected pacing
- Detect anomalies using ML model

Triggers:
❌ Spending >150% of expected rate
❌ Budget 50% exhausted but <25% of day elapsed
❌ Sudden spike in spend (>3 standard deviations)

Actions:
1. Send immediate alert (SMS + Email + Slack)
2. Auto-pause campaign (if enabled)
3. Log incident for analysis
```

**Performance Anomaly Detection:**
```
Monitors:
- Click-through rate (CTR) drops >30%
- Cost per click (CPC) increases >50%
- Conversion rate drops >40%
- Quality score degradation

Example Output:
⚠️ ALERT: Campaign "Brand Search" spending 3.2x faster than expected
📊 Current: $450/hour | Expected: $140/hour
⏰ Budget will exhaust in 1.4 hours
🛑 Auto-paused campaign to prevent waste
💰 Saved: ~$4,200
```

**Invalid Traffic Detection:**
```
Checks:
- Bot traffic patterns
- Click fraud indicators
- Geographic anomalies
- Time-of-day anomalies

Alert Example:
🚨 FRAUD ALERT: 73% of clicks from suspicious IPs
🤖 Bot traffic detected from data center ranges
🛑 Auto-paused campaign
💡 Action: Add IP exclusions, review placement reports
```

**Tracking Breakage Detection:**
```
Monitors:
- Conversion pixel firing
- GA4 data flow
- UTM parameter consistency
- Attribution data quality

Alert:
❌ Conversion tracking stopped firing
⏱️ Last conversion: 6 hours ago (expected: every 30 min)
⚠️ Impact: Currently running blind, wasting ~$200/hour
```

**Technical Implementation:**

```python
class GuardianAgent:
    """
    24/7 real-time monitoring with auto-pause
    Runs every 5 minutes for active campaigns
    """

    def __init__(self):
        self.client = anthropic.Anthropic()
        self.alert_channels = AlertChannels()  # SMS, Email, Slack
        self.auto_pause_enabled = True

    async def monitor_active_campaigns(self):
        """
        Main monitoring loop - runs every 5 minutes
        """
        active_campaigns = await db.get_active_campaigns()

        for campaign in active_campaigns:
            # Fetch real-time metrics from ad platform APIs
            current_metrics = await self.fetch_current_metrics(campaign)
            historical_metrics = await db.get_historical_metrics(campaign)

            # Run anomaly detection
            anomalies = await self.detect_anomalies(
                current_metrics,
                historical_metrics
            )

            # Assess severity
            critical_anomalies = [a for a in anomalies if a.severity == "critical"]

            if critical_anomalies:
                # Send immediate alerts
                await self.send_alerts(campaign, critical_anomalies)

                # Auto-pause if enabled and criteria met
                if self.should_auto_pause(critical_anomalies):
                    saved_amount = await self.pause_campaign(campaign)
                    await self.log_incident(campaign, critical_anomalies, saved_amount)

    async def detect_anomalies(self, current: dict, historical: dict) -> List[Anomaly]:
        """
        Use statistical methods + AI to detect anomalies
        """
        anomalies = []

        # Budget velocity check
        expected_hourly_spend = historical["avg_hourly_spend"]
        actual_hourly_spend = current["spend_last_hour"]

        if actual_hourly_spend > expected_hourly_spend * 1.5:
            anomalies.append(Anomaly(
                severity="critical",
                type="budget_velocity",
                message=f"Spending {actual_hourly_spend/expected_hourly_spend:.1f}x faster than normal",
                current_value=actual_hourly_spend,
                expected_value=expected_hourly_spend,
                action="auto_pause_recommended"
            ))

        # Performance degradation
        if current["ctr"] < historical["avg_ctr"] * 0.7:
            anomalies.append(Anomaly(
                severity="warning",
                type="performance_drop",
                message=f"CTR dropped {((1 - current['ctr']/historical['avg_ctr']) * 100):.0f}%",
                action="review_creatives"
            ))

        # Use Claude for pattern analysis
        ai_insights = await self.ai_pattern_analysis(current, historical)
        anomalies.extend(ai_insights)

        return anomalies

    async def should_auto_pause(self, anomalies: List[Anomaly]) -> bool:
        """
        Decision logic for auto-pausing
        """
        # Auto-pause if:
        # 1. Budget velocity >200% AND <4 hours since launch (likely misconfigured)
        # 2. Fraud detection score >70%
        # 3. Conversion tracking broken AND spent >$500 since breakage

        for anomaly in anomalies:
            if anomaly.type == "budget_velocity" and anomaly.velocity_ratio > 2.0:
                return True
            if anomaly.type == "fraud_detected" and anomaly.confidence > 0.7:
                return True
            if anomaly.type == "tracking_broken" and anomaly.untracked_spend > 500:
                return True

        return False

    async def pause_campaign(self, campaign: dict) -> float:
        """
        Pause campaign via platform API
        Calculate amount saved
        """
        # Pause via Google Ads API or Meta API
        await ad_platform_api.pause_campaign(campaign["platform_id"])

        # Calculate saved amount
        remaining_budget = campaign["daily_budget"] - campaign["spent_today"]
        estimated_waste = calculate_projected_waste(campaign)

        await db.log_auto_pause(
            campaign_id=campaign["id"],
            reason="budget_velocity_anomaly",
            saved_amount=estimated_waste
        )

        return estimated_waste
```

**Alert Examples:**

```
SMS Alert (Critical):
🚨 CampaignGuard ALERT
Campaign "Spring Sale" paused
Reason: Budget burning 3.2x too fast
Saved: ~$4,200
Login to review: app.campaignguard.ai/alerts/123

Email Alert (Warning):
⚠️ Performance Alert: Campaign "Brand Search"

Issue: CTR dropped 42% in last hour
Current: 1.3% | Normal: 2.2%
Likely cause: Ad fatigue or placement issue

Action needed:
→ Review ad creative performance
→ Check placement reports
→ Consider pausing low-performing ads

[View Details] [Pause Campaign]

Slack Alert:
🛑 AUTO-PAUSE TRIGGERED
Campaign: "Retargeting - Cart Abandoners"
Reason: Invalid traffic detected (73% bot clicks)
Amount saved: $2,340
Time: 2:34 PM PST
[View Report] [Resume Campaign] [Adjust Settings]
```

---

### 3. Setup Agent ⚙️ [IMPORTANT - P1]

**Role:** Intelligent campaign creation from media plans - the "assembly line" that builds campaigns correctly the first time

**Why Needed:** Reduces 90-120 min manual setup to 10 minutes

**Responsibilities:**

#### Campaign Configuration from Media Plans:

**Input Formats Supported:**
- Excel/CSV media plan
- Google Sheets
- Manual form input
- API data

**Setup Agent Workflow:**

```
Step 1: Ingest Media Plan
 ↓
Step 2: Extract structured data (AI parsing)
 ↓
Step 3: Apply best practices + naming conventions
 ↓
Step 4: Generate platform-specific configurations
 ↓
Step 5: Validate via Validation Agent
 ↓
Step 6: Create campaigns via platform APIs
```

**What It Creates:**

**Campaign Structure:**
```
Parses media plan and creates:
├── Campaign Level
│   ├── Name (following naming convention)
│   ├── Budget & schedule
│   ├── Bid strategy
│   └── Conversion goals
├── Ad Set/Ad Group Level (Meta/Google)
│   ├── Targeting (geo, demo, interests)
│   ├── Placement settings
│   ├── Device preferences
│   └── Scheduling
└── Ad Level
    ├── Ad copy variations
    ├── Creative assets
    ├── Landing pages
    └── UTM parameters
```

**Naming Convention Enforcement:**
```
Input: "spring sale campaign"
Output: "2025-Q1-SpringSale-Search-Brand-US"

Format: {Year}-{Quarter}-{Product}-{Channel}-{Type}-{Geo}
Why: Enables automated reporting and analysis
```

**UTM Parameter Generation:**
```
Auto-generates consistent tracking:
utm_source=google
utm_medium=cpc
utm_campaign=2025-q1-springsale-search-brand-us
utm_content={ad_variant}
utm_term={keyword} (for search)
```

**Technical Implementation:**

```python
class SetupAgent:
    """
    Intelligent campaign creation from media plans
    Reduces setup time from 90min to 10min
    """

    def __init__(self):
        self.client = anthropic.Anthropic()
        self.validation_agent = ValidationAgent()

    async def create_campaign_from_media_plan(
        self,
        media_plan: MediaPlan
    ) -> CampaignCreationResult:
        """
        Main orchestration method
        """

        # Step 1: Parse media plan using Claude
        structured_data = await self.parse_media_plan(media_plan)

        # Step 2: Apply best practices
        optimized_config = await self.apply_best_practices(structured_data)

        # Step 3: Generate platform-specific configs
        platform_configs = await self.generate_platform_configs(optimized_config)

        # Step 4: Validate before creation
        validation_results = await self.validation_agent.validate_campaign(
            platform_configs
        )

        if validation_results.prevent_launch:
            return CampaignCreationResult(
                status="validation_failed",
                issues=validation_results.critical_issues,
                message="Fix these issues before creating campaign"
            )

        # Step 5: Create campaigns via APIs
        created_campaigns = await self.create_campaigns_in_platforms(
            platform_configs
        )

        return CampaignCreationResult(
            status="success",
            campaigns=created_campaigns,
            validation_report=validation_results
        )

    async def parse_media_plan(self, media_plan: MediaPlan) -> dict:
        """
        Use Claude to intelligently parse media plan
        Handles various formats (Excel, CSV, Google Sheets, PDF)
        """

        prompt = f"""
        Parse this media plan and extract campaign configurations.

        Media Plan Data:
        {media_plan.content}

        Extract:
        - Campaign names and objectives
        - Budgets (daily/lifetime)
        - Flight dates (start/end)
        - Targeting parameters (geo, demo, interests)
        - Creative requirements
        - Conversion goals
        - Bid strategies

        Return structured JSON.
        """

        response = await self.client.messages.create(
            model="claude-sonnet-4.5",
            messages=[{"role": "user", "content": prompt}],
            temperature=0
        )

        return json.loads(response.content[0].text)

    async def apply_best_practices(self, config: dict) -> dict:
        """
        Apply industry best practices automatically
        """

        # Naming convention
        config["campaign_name"] = self.format_campaign_name(config)

        # Budget recommendations
        if config.get("audience_size") and config.get("daily_budget"):
            recommended_budget = calculate_min_budget_for_learning(
                config["audience_size"]
            )
            if config["daily_budget"] < recommended_budget:
                config["budget_warning"] = {
                    "current": config["daily_budget"],
                    "recommended": recommended_budget,
                    "reason": "Insufficient budget for ad platform learning phase"
                }

        # Bid strategy recommendations
        if config.get("goal") == "conversions" and not config.get("conversion_tracking"):
            config["bid_strategy_warning"] = (
                "Conversion goal requires conversion tracking. "
                "Falling back to click-based bidding."
            )
            config["bid_strategy"] = "maximize_clicks"

        # UTM parameters
        config["utm_parameters"] = self.generate_utm_params(config)

        return config
```

**Example Usage:**

```
User uploads Excel media plan:
| Campaign | Budget | Start | End | Geo | Audience |
|----------|--------|-------|-----|-----|----------|
| Spring Sale | $5000 | 2/1 | 2/28 | US | 25-45 Female |

Setup Agent creates:
✅ Campaign: "2025-Q1-SpringSale-Search-Brand-US"
✅ Daily budget: $179/day (calculated for 28 days)
✅ Targeting: US, Female, 25-45
✅ UTM tracking: Properly formatted
✅ Conversion goal: Purchase event
✅ Bid strategy: Target ROAS (based on historical data)

Validation Agent checks:
✅ 47 validation checks passed
⚠️ 1 warning: Consider A/B testing ad copy

Result: Campaign ready to launch in 8 minutes
```

---

### 4. Analytics Agent 📊 [IMPORTANT - P1]

**Role:** Unified reporting across Google + Meta - the "single source of truth"

**Why Needed:** 91% cite poor data quality as causing wasted spend (validated stat)

**Responsibilities:**

#### Cross-Platform Reporting:

**Data Aggregation:**
```
Pulls data from:
- Google Ads API
- Meta Marketing API
- Google Analytics 4
- User's conversion tracking

Normalizes metrics:
- Spend (standardized currency)
- Impressions, Clicks, CTR
- Conversions, CPA, ROAS
- Custom events
```

**Key Reports:**

**1. Campaign Performance Dashboard:**
```
┌────────────────────────────────────────┐
│ All Campaigns - Last 30 Days           │
├────────────────────────────────────────┤
│ Total Spend: $47,234                   │
│ Total Conversions: 1,247               │
│ Average CPA: $37.87                    │
│ Average ROAS: 3.2x                     │
│                                         │
│ Top Performers:                        │
│ 1. Brand Search (Google)    4.8x ROAS │
│ 2. Retargeting (Meta)       3.9x ROAS │
│ 3. Lookalike (Meta)         3.4x ROAS │
│                                         │
│ Underperformers:                       │
│ 1. Display Prospecting      0.8x ROAS │
│    🔴 Pause recommended                │
│                                         │
│ 💰 Estimated waste: $4,234             │
│ [View Recommendations]                 │
└────────────────────────────────────────┘
```

**2. Waste Analysis Report:**
```
Where is your budget being wasted?

Total Waste Detected: $4,234 (9% of spend)

Breakdown:
├── Low-performing campaigns: $2,100
│   → "Display Prospecting": $1,890
│   → Action: Pause and reallocate budget
│
├── Invalid traffic: $1,234
│   → "Retargeting Campaign": 23% bot clicks
│   → Action: Add IP exclusions
│
├── Tracking issues: $900
│   → "Search - Product": Untracked conversions
│   → Action: Fix conversion pixel
│
└── Targeting inefficiency: $890
    → "Lookalike Audience": 60% spend in non-converting geos
    → Action: Exclude low-performing regions

[Download Full Report] [Apply All Fixes]
```

**3. Attribution Report:**
```
How do your channels work together?

Conversion Path Analysis:
1. First Touch → Last Touch → Conversions
   Meta Display → Google Search → 347 conversions

2. Average touches to conversion: 3.2
   Typical path: Display → Search → Retargeting → Convert

3. Channel value:
   Google Search: 52% of conversions (first or last touch)
   Meta Retargeting: 34% of conversions (assist or close)
   Meta Prospecting: 14% of conversions (first touch)

Insight: Meta prospecting drives awareness, Google Search closes
Recommendation: Don't judge Meta Display on last-click conversions
```

**Technical Implementation:**

```python
class AnalyticsAgent:
    """
    Unified reporting across platforms
    Detects waste and provides optimization insights
    """

    def __init__(self):
        self.client = anthropic.Anthropic()
        self.google_ads_client = GoogleAdsClient()
        self.meta_ads_client = MetaAdsClient()

    async def generate_performance_report(
        self,
        account_id: str,
        date_range: DateRange
    ) -> PerformanceReport:
        """
        Generate unified performance report
        """

        # Fetch data from all platforms in parallel
        google_data, meta_data, ga4_data = await asyncio.gather(
            self.fetch_google_ads_data(account_id, date_range),
            self.fetch_meta_ads_data(account_id, date_range),
            self.fetch_ga4_data(account_id, date_range)
        )

        # Normalize metrics
        normalized_data = self.normalize_metrics({
            "google": google_data,
            "meta": meta_data,
            "ga4": ga4_data
        })

        # Calculate aggregates
        aggregates = self.calculate_aggregates(normalized_data)

        # Detect waste using Claude
        waste_analysis = await self.detect_waste(normalized_data)

        # Generate insights
        insights = await self.generate_insights(normalized_data, waste_analysis)

        return PerformanceReport(
            date_range=date_range,
            aggregates=aggregates,
            top_performers=self.rank_campaigns(normalized_data, "desc"),
            underperformers=self.rank_campaigns(normalized_data, "asc"),
            waste_analysis=waste_analysis,
            insights=insights
        )

    async def detect_waste(self, data: dict) -> WasteAnalysis:
        """
        Use AI to identify wasted spend
        """

        waste_sources = []

        # Statistical analysis
        for campaign in data["campaigns"]:
            # Low ROAS campaigns
            if campaign["roas"] < 1.0:
                waste_sources.append(WasteSource(
                    type="low_performance",
                    campaign_id=campaign["id"],
                    amount=campaign["spend"],
                    explanation=f"ROAS {campaign['roas']:.1f}x below break-even",
                    action="pause_and_reallocate"
                ))

            # High bounce rate (from GA4)
            if campaign.get("bounce_rate", 0) > 0.8:
                estimated_waste = campaign["spend"] * campaign["bounce_rate"]
                waste_sources.append(WasteSource(
                    type="poor_traffic_quality",
                    campaign_id=campaign["id"],
                    amount=estimated_waste,
                    explanation=f"{campaign['bounce_rate']*100:.0f}% bounce rate",
                    action="improve_landing_page_or_targeting"
                ))

        # Use Claude for pattern analysis
        ai_waste_detection = await self.ai_waste_analysis(data)
        waste_sources.extend(ai_waste_detection)

        return WasteAnalysis(
            total_waste=sum(w.amount for w in waste_sources),
            waste_percentage=(sum(w.amount for w in waste_sources) / data["total_spend"]) * 100,
            sources=waste_sources
        )
```

---

## Agent Interaction Flow

### Example: New Campaign Launch

```
┌──────────────────────────────────────────────┐
│ User uploads media plan                      │
└──────────────────┬───────────────────────────┘
                   │
                   ↓
┌──────────────────────────────────────────────┐
│ Setup Agent                                  │
│ • Parses media plan                          │
│ • Creates campaign configuration             │
│ • Applies naming conventions                 │
│ • Generates UTM parameters                   │
└──────────────────┬───────────────────────────┘
                   │
                   ↓
┌──────────────────────────────────────────────┐
│ Validation Agent                             │
│ • Runs 47 validation checks                  │
│ • Identifies 2 critical issues               │
│ • Blocks launch until fixed                  │
└──────────────────┬───────────────────────────┘
                   │
                   ↓ (User fixes issues)
┌──────────────────────────────────────────────┐
│ Setup Agent                                  │
│ • Creates campaign in Google Ads             │
│ • Creates campaign in Meta                   │
│ • Confirms successful creation               │
└──────────────────┬───────────────────────────┘
                   │
                   ↓ (Campaign goes live)
┌──────────────────────────────────────────────┐
│ Guardian Agent                               │
│ • Monitors every 5 minutes                   │
│ • Detects spend velocity 3x too high         │
│ • Sends alert + auto-pauses                  │
│ • Saves $4,200                               │
└──────────────────┬───────────────────────────┘
                   │
                   ↓ (After 7 days)
┌──────────────────────────────────────────────┐
│ Analytics Agent                              │
│ • Generates performance report               │
│ • Identifies $2,100 in wasted spend          │
│ • Recommends pausing 2 underperforming ads   │
└──────────────────────────────────────────────┘
```

---

## Orchestrator Agent Architecture

### Role: Central coordinator for all 4 specialized agents

**When Orchestrator Is Needed:**

```python
class OrchestratorAgent:
    """
    Coordinates multi-agent workflows
    Uses Claude 4.5 as reasoning engine
    """

    def __init__(self):
        self.client = anthropic.Anthropic()
        self.setup_agent = SetupAgent()
        self.validation_agent = ValidationAgent()
        self.guardian_agent = GuardianAgent()
        self.analytics_agent = AnalyticsAgent()

    async def handle_user_request(self, request: UserRequest) -> Response:
        """
        Intelligent routing to appropriate agent(s)
        """

        # Use Claude to understand intent
        intent = await self.classify_intent(request)

        if intent == "create_campaign":
            # Sequential: Setup → Validation
            return await self.workflow_create_campaign(request)

        elif intent == "check_campaign_health":
            # Single agent: Validation
            return await self.validation_agent.validate_campaign(request.campaign_data)

        elif intent == "generate_report":
            # Single agent: Analytics
            return await self.analytics_agent.generate_performance_report(
                request.account_id,
                request.date_range
            )

        elif intent == "complex_optimization":
            # Multi-agent: Analytics → Validation → Setup
            return await self.workflow_optimize_account(request)

    async def workflow_create_campaign(self, request: UserRequest) -> Response:
        """
        Multi-step workflow with agent coordination
        """

        # Step 1: Setup Agent creates initial config
        setup_result = await self.setup_agent.create_campaign_from_media_plan(
            request.media_plan
        )

        # Step 2: Validation Agent checks config
        validation_result = await self.validation_agent.validate_campaign(
            setup_result.campaign_config
        )

        # Step 3: If validation fails, get fix recommendations
        if validation_result.prevent_launch:
            # Use Claude to translate technical issues into user-friendly fixes
            fix_instructions = await self.generate_fix_instructions(
                validation_result.critical_issues
            )

            return Response(
                status="validation_failed",
                message="Campaign has critical issues that must be fixed",
                issues=validation_result.critical_issues,
                fix_instructions=fix_instructions
            )

        # Step 4: If validation passes, create campaign
        created_campaigns = await self.setup_agent.publish_campaigns(
            setup_result.campaign_config
        )

        # Step 5: Enable Guardian monitoring
        for campaign in created_campaigns:
            await self.guardian_agent.start_monitoring(campaign["id"])

        return Response(
            status="success",
            campaigns=created_campaigns,
            validation_report=validation_result,
            message=f"Created {len(created_campaigns)} campaigns. Monitoring enabled."
        )
```

---

## MVP Technical Stack

### Infrastructure:

```
┌─────────────────────────────────────────────┐
│ FRONTEND                                    │
│ • Next.js 14 (React)                        │
│ • TypeScript                                │
│ • TailwindCSS                               │
│ • Hosted: Vercel                            │
└─────────────────┬───────────────────────────┘
                  │ HTTPS
                  ↓
┌─────────────────────────────────────────────┐
│ BACKEND API                                 │
│ • FastAPI (Python 3.11+)                    │
│ • Async/await for performance               │
│ • Hosted: AWS ECS Fargate                   │
└─────────────────┬───────────────────────────┘
                  │
      ┌───────────┼───────────┐
      │           │           │
┌─────▼─────┐ ┌──▼──────┐ ┌─▼────────┐
│ DATABASE  │ │ VECTOR  │ │  CACHE   │
│ Postgres  │ │ Pinecone│ │  Redis   │
│ (RDS)     │ │         │ │ (Elasti) │
└───────────┘ └─────────┘ └──────────┘
```

### AI Infrastructure:

```
┌─────────────────────────────────────────────┐
│ ANTHROPIC CLAUDE API                        │
│ • Model: Claude Sonnet 4.5                  │
│ • All 4 agents powered by Claude            │
│ • Structured outputs for reliability        │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│ RAG KNOWLEDGE BASE (Pinecone)               │
│ • Historical campaign data (vectors)        │
│ • Best practices library                    │
│ • Error patterns & solutions                │
│ • Industry benchmarks                       │
└─────────────────────────────────────────────┘
```

### External Integrations:

```
┌─────────────────────────────────────────────┐
│ GOOGLE ADS API                              │
│ • Campaign CRUD operations                  │
│ • Real-time metrics                         │
│ • OAuth 2.0 authentication                  │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│ META MARKETING API                          │
│ • Campaign management                       │
│ • Insights & metrics                        │
│ • OAuth 2.0 authentication                  │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│ GOOGLE ANALYTICS 4 API                      │
│ • Conversion data                           │
│ • User behavior metrics                     │
│ • Attribution reporting                     │
└─────────────────────────────────────────────┘
```

---

## Data Models

### Core Entities:

```python
# User & Account Management
class User(BaseModel):
    id: str
    email: str
    name: str
    role: Literal["owner", "admin", "member"]
    created_at: datetime
    last_login: datetime

class Organization(BaseModel):
    id: str
    name: str
    plan: Literal["starter", "professional", "enterprise"]
    monthly_ad_spend: float
    users: List[User]

class AdAccount(BaseModel):
    id: str
    organization_id: str
    platform: Literal["google_ads", "meta_ads"]
    platform_account_id: str
    oauth_token: str  # encrypted
    connected_at: datetime
    last_sync: datetime

# Campaign Data
class Campaign(BaseModel):
    id: str
    ad_account_id: str
    platform: Literal["google_ads", "meta_ads"]
    platform_campaign_id: str
    name: str
    status: Literal["draft", "active", "paused", "completed"]
    objective: str
    daily_budget: float
    lifetime_budget: Optional[float]
    start_date: date
    end_date: Optional[date]
    targeting: dict  # JSON blob with targeting params
    created_at: datetime
    updated_at: datetime

# Validation & Monitoring
class ValidationReport(BaseModel):
    id: str
    campaign_id: str
    health_score: int  # 0-100
    overall_status: Literal["healthy", "needs_attention", "critical"]
    prevent_launch: bool
    critical_issues: List[ValidationIssue]
    warnings: List[ValidationIssue]
    passed_checks: int
    total_checks: int
    created_at: datetime

class ValidationIssue(BaseModel):
    severity: Literal["critical", "warning"]
    category: str
    title: str
    description: str
    impact: str
    estimated_cost: Optional[float]
    fix_action: str
    fix_complexity: Literal["easy", "medium", "hard"]
    fix_time_minutes: int

class MonitoringAlert(BaseModel):
    id: str
    campaign_id: str
    alert_type: Literal["budget_velocity", "performance_drop", "fraud", "tracking_broken"]
    severity: Literal["critical", "warning", "info"]
    message: str
    detected_at: datetime
    auto_paused: bool
    amount_saved: Optional[float]
    acknowledged: bool
    acknowledged_at: Optional[datetime]

# Analytics
class PerformanceMetrics(BaseModel):
    campaign_id: str
    date: date
    spend: float
    impressions: int
    clicks: int
    conversions: int
    ctr: float
    cpc: float
    cpa: float
    roas: float
    revenue: float
```

---

## User Flows for MVP

### Flow 1: Agency Onboarding (First-Time User)

```
┌─────────────────────────────────────────────┐
│ Step 1: Sign Up                             │
│ • Email + password OR Google OAuth          │
│ • Company name: "Acme Marketing Agency"     │
│ • Estimated monthly ad spend: $500K-$1M     │
│ • Primary use case: "Campaign QA"           │
│                                              │
│ [Continue] →                                │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│ Step 2: Connect Ad Accounts                 │
│                                              │
│ Connect your advertising accounts:          │
│                                              │
│ [Connect Google Ads] ← OAuth               │
│ [Connect Meta Ads]   ← OAuth               │
│                                              │
│ Why we need this:                           │
│ • Scan existing campaigns for issues        │
│ • Enable real-time monitoring               │
│ • Generate performance reports              │
│                                              │
│ 🔒 Your data is encrypted & never shared    │
│                                              │
│ [Skip for now] [Continue] →                │
└──────────────────┬──────────────────────────┘
                   │
                   ↓ (User connects Google Ads)
┌─────────────────────────────────────────────┐
│ Step 3: Initial Scan                        │
│                                              │
│ 🔍 Scanning your campaigns...               │
│ Found: 47 active campaigns                  │
│                                              │
│ [Progress bar: 34/47 campaigns analyzed]    │
│                                              │
│ Estimated time: 1 minute remaining          │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│ Step 4: Initial Report                      │
│                                              │
│ 🎯 Your Campaign Health Report              │
│                                              │
│ 🚨 We found issues that could be            │
│    costing you $4,234/month                 │
│                                              │
│ Overview:                                    │
│ • 47 campaigns scanned                      │
│ • 3 critical issues found                   │
│ • 12 warnings                               │
│ • Average health score: 76/100              │
│                                              │
│ Top Issues:                                  │
│ ❌ 2 campaigns missing conversion tracking  │
│ ⚠️ 5 campaigns with budget pacing issues    │
│ ⚠️ 8 campaigns with targeting inefficiency  │
│                                              │
│ [View Full Report] [Start Free Trial] →    │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│ Step 5: Dashboard (First View)              │
│                                              │
│ Welcome to CampaignGuard! 👋                │
│                                              │
│ Your campaigns are now being monitored.     │
│ We'll alert you if any issues are detected. │
│                                              │
│ Next steps:                                  │
│ ✅ Connected: Google Ads (47 campaigns)     │
│ ⏸️  Not connected: Meta Ads                 │
│                                              │
│ ✅ Monitoring enabled for active campaigns  │
│ 📊 View your performance dashboard →        │
│ 🚀 Create a new validated campaign →        │
│                                              │
│ [Take Product Tour] [Go to Dashboard]       │
└─────────────────────────────────────────────┘
```

**Time to Value: 3 minutes** from signup to seeing issues found

---

### Flow 2: Creating a New Campaign (Core Workflow)

```
┌─────────────────────────────────────────────┐
│ Dashboard: User clicks "Create Campaign"    │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│ Step 1: Upload Media Plan (Optional)        │
│                                              │
│ Do you have a media plan to import?         │
│                                              │
│ [Upload File] ← Excel, CSV, Google Sheets   │
│ [Create Manually] ← Form input              │
│                                              │
│ Supported formats:                          │
│ • Excel (.xlsx, .xls)                       │
│ • CSV                                        │
│ • Google Sheets (paste link)                │
└──────────────────┬──────────────────────────┘
                   │ (User uploads Excel)
                   ↓
┌─────────────────────────────────────────────┐
│ Step 2: AI Parsing Media Plan               │
│                                              │
│ 🤖 Setup Agent is reading your media plan...│
│                                              │
│ Extracted:                                   │
│ ✅ Campaign name: "Spring Sale 2025"        │
│ ✅ Budget: $5,000 (lifetime)                │
│ ✅ Dates: Feb 1 - Feb 28                    │
│ ✅ Target: US, Female, 25-45                │
│ ✅ Objective: Conversions                   │
│                                              │
│ [Looks correct] [Edit] →                    │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│ Step 3: Campaign Configuration              │
│                                              │
│ Platform: [Google Ads ▼]                    │
│                                              │
│ Campaign Name: [2025-Q1-SpringSale...]      │
│ 💡 Auto-generated using naming convention   │
│                                              │
│ Campaign Type: [Search ▼]                   │
│                                              │
│ Budget:                                      │
│ ( ) Daily: [$_____]                         │
│ (•) Lifetime: [$5,000] for 28 days          │
│     → Daily: $179/day (calculated)          │
│                                              │
│ Dates:                                       │
│ Start: [Feb 1, 2025]                        │
│ End: [Feb 28, 2025]                         │
│                                              │
│ Conversion Goal: [Purchase ▼]               │
│ ✅ Conversion tracking verified              │
│                                              │
│ [Continue to Targeting] →                   │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│ Step 4: Targeting Configuration             │
│                                              │
│ Location:                                    │
│ [United States ▼] [+ Add location]          │
│                                              │
│ Demographics:                                │
│ Age: [25-45]                                 │
│ Gender: [Female]                             │
│                                              │
│ Interests: (Google Ads will auto-populate)  │
│                                              │
│ 📊 Estimated audience: 1.2M users           │
│ ✅ Audience size: Optimal                    │
│                                              │
│ Keywords: (for Search campaigns)            │
│ [spring sale]                                │
│ [spring clearance]                           │
│ [seasonal sale]                              │
│                                              │
│ 💡 Suggested negative keywords:             │
│ • "free" (high CPC, low conversion)         │
│ • "DIY" (not your target)                   │
│ [Add All] [Skip]                            │
│                                              │
│ [Continue to Creative] →                    │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│ Step 5: Creative Assets                     │
│                                              │
│ Ad Copy:                                     │
│ Headline 1: [Spring Sale - Up to 50% Off]  │
│ Headline 2: [Limited Time Offers]           │
│ Description: [Shop now and save big...]     │
│                                              │
│ ✅ Character limits: OK                      │
│ ✅ No policy violations detected             │
│                                              │
│ Landing Page:                                │
│ [https://example.com/spring-sale]           │
│                                              │
│ 🔍 Checking landing page...                 │
│ ✅ Page is live (200 OK)                     │
│ ✅ Load time: 1.8s (good)                    │
│ ✅ Mobile-responsive                         │
│                                              │
│ UTM Tracking: (auto-generated)              │
│ utm_source=google                            │
│ utm_medium=cpc                               │
│ utm_campaign=2025-q1-springsale...          │
│                                              │
│ [Continue to Review] →                      │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│ Step 6: Pre-Launch Validation 🛡️            │
│                                              │
│ 🤖 Validation Agent is checking campaign... │
│                                              │
│ [Progress: Running 47 checks...]            │
│                                              │
│ ✅ Budget & pacing: OK                       │
│ ✅ Targeting configuration: OK               │
│ ✅ Conversion tracking: OK                   │
│ ✅ Landing page: OK                          │
│ ✅ Creative assets: OK                       │
│ ⚠️ Bid strategy: 1 warning                  │
│ ✅ Compliance: OK                            │
│                                              │
│ Campaign Health: 94/100 🟢                  │
└──────────────────┬──────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────┐
│ Step 7: Validation Results                  │
│                                              │
│ 🎉 Campaign ready to launch!                │
│                                              │
│ Health Score: 94/100                         │
│ ✅ 46 checks passed                          │
│ ⚠️ 1 warning (non-blocking)                 │
│                                              │
│ Warning:                                     │
│ ⚠️ Target CPA set to $50                    │
│ Your historical average is $37. Consider    │
│ lowering target CPA for better efficiency.  │
│                                              │
│ [Adjust Target CPA] [Launch Anyway]         │
│                                              │
│ ──────────────────────────────────────────  │
│                                              │
│ Campaign Summary:                            │
│ • Platform: Google Ads                      │
│ • Budget: $5,000 (lifetime)                 │
│ • Duration: Feb 1-28 (28 days)              │
│ • Daily pacing: $179/day                    │
│ • Target: US, Female, 25-45                 │
│ • Conversion goal: Purchase                 │
│                                              │
│ After launch:                                │
│ ✅ Guardian Agent will monitor 24/7         │
│ ✅ Auto-pause if issues detected            │
│ ✅ Alerts via email + SMS + Slack           │
│                                              │
│ [Cancel] [🚀 Launch Campaign]               │
└──────────────────┬──────────────────────────┘
                   │ (User clicks Launch)
                   ↓
┌─────────────────────────────────────────────┐
│ Step 8: Campaign Launched ✅                │
│                                              │
│ 🎉 Campaign created successfully!           │
│                                              │
│ "2025-Q1-SpringSale-Search-Brand-US"        │
│                                              │
│ ✅ Live in Google Ads                        │
│ ✅ Guardian monitoring enabled               │
│ ✅ Real-time alerts configured               │
│                                              │
│ What happens next:                           │
│ • Guardian Agent monitors every 5 minutes   │
│ • You'll get alerts if issues are detected  │
│ • After 7 days, Analytics Agent generates   │
│   performance report                         │
│                                              │
│ [View Campaign Dashboard]                   │
│ [Create Another Campaign]                   │
└─────────────────────────────────────────────┘
```

**Time to Launch: 8-10 minutes** (vs 90-120 minutes manual)

---

### Flow 3: Real-Time Alert & Auto-Pause

```
Campaign has been running for 2 hours...
 ↓
Guardian Agent detects anomaly
 ↓
┌─────────────────────────────────────────────┐
│ 🚨 CRITICAL ALERT                           │
│                                              │
│ Campaign Auto-Paused                         │
│                                              │
│ Campaign: "2025-Q1-SpringSale-Search..."    │
│ Issue: Budget burning 3.2x faster than      │
│        expected                              │
│                                              │
│ Details:                                     │
│ • Expected spend: $15/hour                  │
│ • Actual spend: $47/hour                    │
│ • Time to exhaustion: 1.4 hours             │
│                                              │
│ Action taken:                                │
│ ✅ Campaign automatically paused             │
│ 💰 Estimated amount saved: ~$4,200          │
│                                              │
│ Likely causes:                               │
│ 1. Audience targeting too broad             │
│ 2. Bid too aggressive                       │
│ 3. High competition in auction              │
│                                              │
│ Recommended fixes:                           │
│ [Narrow targeting to top geos]              │
│ [Reduce bid by 30%]                         │
│ [Increase daily budget]                     │
│                                              │
│ [View Full Report] [Resume Campaign]        │
└─────────────────────────────────────────────┘

User also receives:
• SMS: "🚨 Campaign auto-paused. Budget burning 3.2x too fast. Saved $4,200. Login to review."
• Email: Full alert details with fix recommendations
• Slack: Alert in connected workspace channel
```

---

## Success Metrics for MVP

### Product Metrics:

**Error Prevention (Primary Goal):**
- ✅ **Target: Catch 95% of configuration errors before launch**
- Measure: Issues detected by Validation Agent / Total known error types

**Time Savings (Primary Goal):**
- ✅ **Target: Reduce setup time from 120min to 10min**
- Measure: Time from "Create Campaign" to "Launch" click

**Budget Protection (Primary Goal):**
- ✅ **Target: Prevent >90% of catastrophic budget waste**
- Measure: Auto-pause events / Total spend velocity anomalies

### Business Metrics:

**Customer Acquisition:**
- 50 paying customers by Month 6
- $50K MRR by Month 6
- CAC < $3,000

**Customer Success:**
- <5% monthly churn
- >80% feature adoption (all 4 agents used)
- NPS > 50

---

## Next Steps for Development

### Week 1-2: Foundation
- Set up infrastructure (AWS, Postgres, Redis, Pinecone)
- Implement OAuth for Google Ads + Meta Ads
- Build basic data sync from ad platforms

### Week 3-4: Validation Agent (P0)
- Implement 47 validation checks
- Build rules engine
- Integrate Claude for AI analysis
- Create validation report UI

### Week 5-6: Guardian Agent (P0)
- Build monitoring loop (every 5 min)
- Implement anomaly detection algorithms
- Create auto-pause logic
- Build alert system (email, SMS, Slack)

### Week 7-8: Setup Agent (P1)
- Build media plan parser (Excel, CSV)
- Implement campaign creation via APIs
- Create campaign configuration UI
- Integration with Validation Agent

### Week 9-10: Analytics Agent (P1)
- Build data aggregation pipeline
- Create unified reporting
- Implement waste detection
- Build dashboard UI

### Week 11-12: Polish & Launch
- End-to-end testing
- Onboarding flow optimization
- Documentation
- Beta launch to first 10 customers

---

## Conclusion

This MVP focuses on the **4 essential agents** that directly solve the validated pain points:

1. **Validation Agent** → Prevents errors before launch (2-4 hours → 5 min)
2. **Guardian Agent** → Prevents catastrophic budget waste (auto-pause)
3. **Setup Agent** → Speeds up campaign creation (90 min → 10 min)
4. **Analytics Agent** → Provides unified reporting (fixes data quality issue)

**MVP Scope:**
- ✅ Google Ads + Meta Ads only
- ✅ 4 core agents (not 9)
- ✅ Web app (no Chrome extension yet)
- ✅ Essential features only

**Phase 2 additions** (Months 7-18):
- Chrome Extension
- Research Agent (RAG-powered recommendations)
- Additional platforms (LinkedIn, TikTok)
- Predictive AI capabilities

This focused approach gets us to market faster, validates product-market fit, and builds the foundation for future expansion.
