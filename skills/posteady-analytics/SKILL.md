---
name: posteady-analytics
description: >-
  Review social media post performance, follower growth, and optimal posting
  times in Posteady. Use when the user asks for engagement metrics, top posts,
  account growth, or when to post next.
---

## Workflow

1. **Identify scope and accounts**
   - Call `list_accounts` (and `list_account_groups` when filtering by brand/group) to confirm the target accounts and platforms.
   - Clarify or state the date window being analyzed (defaulting to the past 7 or 30 days when unspecified).

2. **Read every post in the window**
   - Call `list_posts` with `since` and `until` fixed to the window. It reads already-synced metrics (views, likes, comments, reposts/shares) and does not trigger platform refreshes.
   - The first page holds only the latest posts. While `hasMore` is true, call `list_posts` again with the next `offset` and the same `since` and `until` until you have every post in the window.
   - Across all workspaces, paging covers only the first 100 posts. If you reach that limit, pass `workspaceId` to read each workspace separately, or state in the report which posts were covered.
   - Call `get_account_analytics` for period follower changes and account-level totals.

3. **Refresh metrics only when needed**
   - If metrics look stale (`metricsRefreshing` is false and recent posts have outdated numbers) and the user asks for fresh live numbers, explain before calling `refresh_post_metrics` (especially if X or personal LinkedIn accounts are included, since refreshing hits external platform APIs).
   - Poll progress with `get_metrics_refresh_status` and then re-read with `list_posts`.

4. **Recommend posting times separately**
   - Call `get_best_posting_times` when recommending future posting slots. It takes no date range: it uses the account's longer posting history and leaves out the newest posts whose metrics are still growing.
   - Present its result as a recommendation from posting history, separate from the summary of the analyzed window.
   - When the user asks which posts to reuse or remake, call `list_repurpose_suggestions`. It returns posts that got at least 3× their typical views, each with the format to remake it in (`carousel` or `reels`). To compare on another measure, pass `metric` (`engagement`, `likes`, `replies`, `reposts`, `quotes`, or `shares`); to read one account, pass `accountId`. Call `update_repurpose_suggestion` only after the user remakes a post or asks to hide a suggestion. If it returns `PLAN_REQUIRED`, skip it.

5. **Present actionable takeaways**
   - Group findings by account/platform with concrete numbers (top performers, engagement trends, follower delta).
   - Pair insights with 2–3 specific next steps (such as topics/formats that outperformed and the recommended posting times).
