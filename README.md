# Ad Spend Early Warning

Monitor campaign spend, missing CRM leads and delayed sales follow-up. This n8n workflow sends alerts to an agency webhook and records outcomes in an n8n Data Table. It never pauses campaigns, changes budgets or contacts leads.

![Ad Spend Early Warning Workflow](1.png)

> The screenshot shows the original Arabic workflow. The downloadable version uses English node names, instructions and alert messages.

## What triggers an alert?

| Signal | Trigger |
| --- | --- |
| Spend without leads | Spend reaches the configured minimum and the ad platform reports zero leads |
| Lead count gap | Spend meets the minimum and the percentage of platform leads missing from the CRM count reaches the threshold |
| Late response | First human contact occurred after the response deadline |
| Overdue lead | The deadline passed without a recorded first contact |

A count gap is a reason to investigate. It cannot identify which individual leads are missing.

## Configure a sandbox

The schedule is inactive on import. **Manual runs can send webhook alerts.** The zero thresholds in the template must be replaced before running.

1. Import workflow.json and open **Client and Alert Settings**. Set clientKey, adMetricsUrl, crmLeadsUrl and alertWebhookUrl. Configure credentials on the three HTTP nodes.
2. Choose thresholds for your account. For a test, set minSpendWithoutLead to 100, minSpendForLeadGap to 50, maxLeadLossRatePercent to 20 and responseSlaMinutes to 60. Use consistent spend units and currency across campaigns.
3. The default 24-hour window ends 60 minutes before execution to allow for reporting delays. Map start_at and end_at for ads and created_after and created_before for CRM leads. Return all pages as one data array per source.
4. Use one spend row per platform and campaign, unique CRM lead IDs and timestamps with explicit time zones. Map first_contact_at to human outreach.
5. Run **Run Check Now** with test endpoints. Inspect the webhook and agency_ad_spend_early_warnings table before enabling the 30-minute schedule.

## Example lead gap

Advertising API response

~~~json
{"data":[{"platform":"meta","campaign_id":"cmp-1","currency":"USD","spend":120,"platform_leads":2}]}
~~~

CRM response for a simulated run at 12:00 UTC on January 10, 2025. Replace the timestamps with recent values inside your test window.

~~~json
{"data":[{"id":"L1","platform":"meta","campaign_id":"cmp-1","created_at":"2025-01-10T09:00:00Z","first_contact_at":"2025-01-10T09:30:00Z"}]}
~~~

One of two reported leads appears in the CRM count. The 50% gap exceeds the example 20% threshold and USD 120 exceeds the USD 50 spend minimum. Expect platform_to_crm_lead_gap. The recorded response took 30 minutes, so it triggers no timing alert.

## Delivery and limits

The daily key combines client, platform, campaign, alert type and UTC date. Several leads with the same issue can produce one campaign alert. Check CRM records for the full list.

The webhook must return HTTP 2xx with accepted set to true, status set to accepted or a nonempty alert_id. Adapt this check to your provider. Inspect notification_uncertain_review entries before retrying.
