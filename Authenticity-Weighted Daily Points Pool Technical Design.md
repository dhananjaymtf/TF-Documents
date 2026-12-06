# Authenticity-Weighted Daily Points Pool: Technical Design

Dec 6, 2026&#32;

## Overview

Each day, Talkfever shares a fixed pool of points among the posts that received the most genuine activity, then splits each post's share between its owner and the people who engaged with it. How much a user's activity counts depends on their **account score**, a number from 0 to 1 that measures how authentic their behaviour has been on average since they created their account.

This replaces fixed points per action. A user earns because their post, comment or engagement mattered on a given day, and because their account has a record of genuine behaviour.

**The design in five rules**

1. **One pool a day.** The Point Value Engine approves a fixed number of points each day. The total paid never exceeds it.
2. **Rank posts by today's genuine activity.** Every post that received activity today is scored, ranked and given a percentile (top 10%, median, and so on).
3. **Percentiles, not raw counts.** Points follow a post's rank, so one viral post cannot take the whole pool. The top post earns about three times the average post, however many views it gets.
4. **Each post's share is split in two.** By default half goes to the post's owner and half to the people who acted on it (likes, comments, shares, reposts, views). The split is adjustable.
5. **Only authentic acts count.** Every act gets an authenticity score. Acts from accounts or behaviour that look fake are removed before anything is ranked or paid.

**The account score**

Every user has an account score. It starts at a neutral 0.5 when the account is created, and moves toward their daily activity quality as they use the platform. It is the running average of all their active days since creation, so one good or bad day cannot change it much, and it only changes on days the user is active. It decides how much weight their acts carry, and whether their acts count at all.

**What this means for each reader**

| Reader | Takeaway |
| --- | --- |
| Users | Genuine posts and genuine engagement earn points. Spam, fake accounts and engagement rings earn nothing |
| Product and operations | The daily budget is fixed and predictable. The split between owners and actors, and the strictness of the ranking, are settings |
| Engineering | Five stages run nightly: ledger, authenticity, account score, post ranking, payout. Each stage writes its own table, so every payment can be traced |

&#91;embedded content: nightly pipeline · 6 stages, 1 feedback\]

Each night the engine reads the platform tables, builds the ledger, scores every act, filters by yesterday's account scores, ranks the posts and splits the pool. Results wait as calculated awards until the 06:00 release. The same day's results update the account scores used tomorrow.

## Key concepts

Eleven terms carry the whole design; each is defined once here and used the same way throughout.

| Term | Symbol | Meaning |
| --- | --- | --- |
| Act |  | One thing a user does: publish a post, like, view, comment, reply, share or repost |
| Daily ledger |  | The list of every act on the scoring day, one line per act, with who did it and to which post |
| Act authenticity | a | A number from 0 to 1 saying how genuine one act looks. 1 is clearly genuine, near 0 is clearly fake |
| Daily activity score | D | A user's average act authenticity for one day, weighted by act type |
| Account score | S | The running average of a user's daily activity scores since account creation. Starts at 0.5. Also called the authenticity score |
| Pool | Pool | The points approved for distribution for the day |
| Post score | E | The weighted total of authentic acts a post received today |
| Percentile | r | A post's rank among today's scored posts, from 0 (lowest) to 100 (highest) |
| Percentile points | P | Points of rank a post earns from its percentile. Higher percentile, more points |
| Owner share | α | The fraction of a post's pool paid to the post's owner. Default 0.5 |
| Actor |  | A user who acted on someone else's post today |

**Why two scores for authenticity.** Act authenticity looks at one action in isolation, such as a burst of 200 likes in two minutes. Account score looks at the whole history. A user with a clean record who has one odd day is not penalised much, and an account with a long record of spam is not rescued by one clean day.

## Step 1: The daily activity ledger

After midnight IST, the system lists every act of the previous day in one table, the daily ledger. Everything later in the process reads from it, so the ledger is the single record of what happened.

| Act | Weight (w) | Counted when | Source table |
| --- | --- | --- | --- |
| Publish a post | 5 | Post is published and not deleted | `posts` |
| Repost | 4 | A post with `repost_of_id` set | `posts` |
| Comment | 3 | Top-level comment, not deleted | `comments` (`parent_id` empty) |
| Reply to a comment | 2 | Comment with `parent_id` set | `comments` |
| Share | 3 | Share of a post | `post_shares` |
| Like or reaction | 1 | Reaction not removed; `dislike` and `angry` excluded | `post_reactions` |
| Like on a comment | 0.5 | Reaction on a comment | `comment_reactions` (columns not yet checked) |
| View | 0.2 | Post shown to a logged-in user | `post_impressions` |

Weights are starting values. They reflect effort: writing a comment costs more than tapping like, so it counts for more.

**Rules applied while building the ledger**

- **Once per person per post.** A user's likes, shares and views on one post count once each. Comments count up to three per post. Repeating an act adds nothing.
- **Own posts excluded.** Acts by a post's owner on their own post never count as engagement.
- **Guests.** Views by logged-in users count in full. Views by guests (identified only by IP) add to the post's score at 20% of the view weight, but guests earn no points because they have no account.
- **Undone acts.** An act reversed before the daily run (a deleted post, a removed like) is left out.
- **Nested activity.** A comment is also a small piece of content. Likes on a comment and replies to it raise the comment's own weight: comment weight = 3 × (1 + 0.5 × ln(1 + L)), where L is the number of distinct authentic users who liked or replied to it. This is how "likes on a comment" and "comment on a comment" feed back to the comment's author.

**One ledger line**

| Column | Example | Meaning |
| --- | --- | --- |
| `score_date` | 2026-12-05 | Scoring day (IST) |
| `actor_id` | Riya | Who did the act |
| `owner_id` | Aman | Who owns the post |
| `post_id` | post A | Which post |
| `act_type` | `comment` | One of the types above |
| `weight` | 3 | From the table above |
| `act_count` | 1 | After the once-per-post rule |

## Step 2: Scoring the authenticity of each act

Every act in the ledger receives an authenticity score between 0 and 1, built by multiplying a set of penalty factors. An act with no warning signs keeps 1. Each warning sign scales it down, and several signs together push it close to zero.

$$
a = \prod_{k} f_k \qquad 0 \le a \le 1
$$

| Signal | How it is detected | Factor f |
| --- | --- | --- |
| Burst | More than 30 acts (not counting views) in any 10-minute window | 0.3 |
| Repeated content | A post or comment at least 85% similar to the user's own earlier content in the last 30 days; each extra copy halves the score | 0.5 per copy |
| Engagement ring | More than 60% of a user's likes and comments, given and received over 30 days, involve the same 10 accounts or fewer | 0.4 |
| Shared device | The account shares an IP address or device with more than 3 other accounts (from `user_sessions`) | 0.5 |
| Reported content | More than 3 reports against the user's posts in 30 days (from `reported_posts`) | 0.6 |
| Brand-new account bursting | Account under 24 hours old with more than 50 acts | 0.5 |

Thresholds in the table are starting values and live in the settings table.

**What happens to the result**

| Act authenticity | Treatment |
| --- | --- |
| 0.2 or above | Counted. Its weight is multiplied by a, so a doubtful act counts for less |
| Below 0.2 | Dropped: it is not counted toward any post score or payout. It still counts in the user's own daily score, at its low value, so fake behaviour lowers the account score. It is recorded in the ledger with the reason, for review |

**Views and likes** cannot be judged by their content, so their authenticity comes from the user-level signals only (burst, shared device, ring). **Posts, comments and replies** are also checked for repeated content.

**Upgrade path.** The rules are simple on purpose, so anyone can read why an act was discounted. Once reviewers have labelled enough cases, a trained model can replace the multiplication: a = 1 − p, where p is the model's estimated probability that the act is fake. The rest of the design does not change.

## Step 3: The account score

A user's account score is the average of their daily activity scores over all days they were active since creating the account, starting from a neutral 0.5. It rises with genuine activity, falls with fake activity, and never changes on a day the user does nothing.

**Daily activity score (D).** The average authenticity of the user's acts that day, weighted by act type. It uses every act, including the ones dropped for low authenticity.

$$
D_u(t) = \frac{\sum_i w_i \, a_i}{\sum_i w_i}
$$

**Day confidence (c).** A day with one like should not count as much as a day with fifty acts, so each day carries a confidence from 0 to 1 based on how much weight of activity it contains.

$$
W_t = \sum_i w_i, \qquad c_t = \min\!\left(1,\; \frac{W_t}{W_{ref}}\right), \qquad W_{ref} = 10
$$

**Account score (S).** A running average of all past daily scores, weighted by confidence, with a starting value S₀ = 0.5 that counts as m = 7 days of neutral history.

$$
S_u(t) = \frac{m \cdot S_0 + \sum_{k \le t} c_k D_k}{m + \sum_{k \le t} c_k}
$$

The starting value stops a brand-new account from jumping to 1.0 or 0.0 after one day. After about three weeks of regular use, the starting value carries little weight and the score reflects the user's own record.

**Cheap to calculate.** Only two running totals are stored per user: N = Σ c and M = Σ c·D. Each night's update adds one day to each. No history needs to be re-read.

**When the score is used.** The score applied to a day's payout is the score at the end of the previous day. Today's activity updates it afterwards. This avoids circularity: a user cannot raise their own score and use it the same day.

| Account score | Meaning | Effect |
| --- | --- | --- |
| 0.8 to 1.0 | Consistently genuine | Acts carry close to full weight |
| 0.5 to 0.8 | Normal | Acts carry weight in proportion to the score |
| 0.3 to 0.5 | Doubtful | Acts carry reduced weight |
| Below 0.3 | Non-authentic | Acts are removed from every post's score and payout, and the user's own posts earn nothing. Daily scores still update, so a user who starts behaving genuinely climbs back above 0.3 |

**Inactive days.** The score does not change. A user who stops using the platform keeps their score. If you prefer inactivity to slowly pull the score toward 0.5, that is an optional setting (see Settings).

**Example: one user over five days** (full example with posts in the Worked example section)

| Day | Activity weight (W) | Daily score (D) | Confidence (c) | Score used for payout | Account score after the day |
| --- | --- | --- | --- | --- | --- |
| 1 | 10 | 0.90 | 1.00 | 0.500 | 0.550 |
| 2 | 4 | 0.80 | 0.40 | 0.550 | 0.562 |
| 3 | 0 (inactive) | none | none | 0.562 | 0.562 |
| 4 | 15 | 0.30 | 1.00 | 0.562 | 0.534 |
| 5 | 12 | 0.95 | 1.00 | 0.534 | 0.574 |

Day 4 shows the effect of a bad day: a daily score of 0.30 lowers the account score by 0.03, not to 0.30. One bad day does not ruin a record, but repeated bad days steadily pull the score down.

## Step 4: Ranking posts and sharing the pool by percentile

Every day there is a fixed pool of points. This step decides how much of it each post earns, based on how today's activity on that post compares with all other posts, not on raw counts.

**1. Score each post's activity today (A).** Add up the value of every act on the post today from people other than its owner. Each act counts its type weight, its authenticity, and the acting user's account score. Acts that were dropped in Step 2 or Step 3 count zero.

$$
A_p = \sum_{j \ne owner} w_j \cdot a_j \cdot S_j
$$

**2. Rank the posts.** Posts with a score of zero, and posts whose owner's account score is below 0.30, are left out. The rest are sorted from lowest to highest A. Posts with equal scores share the average of their ranks.

**3. Turn rank into a percentile (r).** With N posts in the ranking, the post in position i (counting from 0 at the bottom) gets:

$$
r_i = 100 \cdot \frac{i + 0.5}{N}
$$

**4. Turn the percentile into a share (P).** A squared curve rewards the top posts more, without letting any one post take everything. The exponent γ = 2 is a setting.

$$
P_i = \left(\frac{r_i}{100}\right)^{\gamma}
$$

**5. Adjust for the owner's account score.** A trusted owner keeps the full share; a doubtful one gets less.

$$
P'_i = P_i \cdot S_{owner}
$$

**6. Find the conversion factor (x) and each post's pool.** This is the sketch's equation x·P₁ + x·P₂ + … + x·Pₖ = Pool. One number x is chosen so that the shares add up to exactly the day's pool.

$$
x = \frac{Pool}{\sum_{i} P'_i}, \qquad PostPool_i = x \cdot P'_i
$$

**Why percentiles.** Raw counts can be gamed and swing wildly: one viral post would swallow the pool, and a quiet day would pay the same few posts huge amounts. A percentile only asks "where does this post sit among today's posts?", so a post with 10,000 likes does not earn 10,000 times more than one with 1. With γ = 2, on a large day the top post earns about three times the average post.

**Why the pool is always fully used.** Because x is recalculated every day from that day's posts, the total paid never exceeds the pool and never leaves it unused. Rounding to whole points uses the largest-remainder method, so the totals still match exactly.

**Example with four posts** (pool 1,000 points, all owners at account score 1.0 to keep it simple)

| Post | Activity today (A) | Rank (i) | Percentile (r) | Share (P) | Post pool |
| --- | --- | --- | --- | --- | --- |
| W | 1.2 | 0 | 12.5 | 0.0156 | 12 |
| X | 3.0 | 1 | 37.5 | 0.1406 | 107 |
| Y | 6.5 | 2 | 62.5 | 0.3906 | 298 |
| Z | 40.0 | 3 | 87.5 | 0.7656 | 583 |

The shares add to 1.3125, so x = 1,000 ÷ 1.3125 ≈ 762. Post Z has about 6 times the activity of post Y but earns only about 2 times as much (583 against 298). The payout follows the rank, not the size of the gap, so one outlier cannot take the pool.

## Step 5: Splitting each post's pool between the owner and the people who engaged

Each post's pool (from Step 4) is divided into two parts. One part goes to the person who made the post. The other is shared among the people who liked, commented on, shared or viewed it. The split is variable: the setting α is the owner's share and starts at 50%.

$$
OwnerPoints = \alpha \cdot PostPool, \qquad ActorPool = (1 - \alpha) \cdot PostPool
$$

**Sharing the actors' half.** Each acting user receives a share in proportion to the value of what they did: the type weight, the authenticity of the act and their own account score.

$$
ActorPoints_j = ActorPool \cdot \frac{w_j \, a_j \, S_j}{\sum_{k} w_k \, a_k \, S_k}
$$

The bottom line of this fraction is the same total used for the post's activity score A in Step 4, so both steps use one calculation.

**Rules**

- A user is paid once per post per act type per day (comments up to three), so repeated taps do not add up (see Step 1).
- The owner never earns from their own acts on their own post.
- Acts removed in Step 2 or Step 3 get no share, and their weight is left out of the bottom line, so the other actors share the full half.
- Likes on comments and replies to comments follow the same rule. The comment's author takes the owner's role. Each comment's weight is raised by the nested-activity boost from Step 1, which uses a logarithm so that long threads cannot dominate.
- If a post has no valid actors, the actors' half is not wasted: it goes back to the owner.
- Shares and views follow the same split. Views by guests count toward the post's score at 20% of the view weight, but guests have no account, so they earn no points.

**Why 50/50 to start.** Creators need a reason to post, and the audience needs a reason to engage honestly and early. Making α a setting lets the team move it, for example to 60/40 if creators feel under-paid, without changing any code.

**Example.** Post Z from Step 4 has a pool of 583 points and α = 0.5.

| Who | Act | Weight × authenticity × account score | Share of their half | Points |
| --- | --- | --- | --- | --- |
| Owner of Z | Post | not applicable | 50% of the post pool | 292 |
| Asha | Comment | 3 × 0.95 × 0.80 = 2.28 | 50% | 144 |
| Ben | Like | 1 × 0.90 × 0.60 = 0.54 | 12% | 34 |
| Chen | Share | 3 × 0.85 × 0.70 = 1.79 | 39% | 113 |

The three actors' values add to 4.61, so the actors' half (291.5 points) is shared 50%, 12% and 39%. Points are rounded to whole numbers so that the four payouts add to exactly 583.

## Worked example: one day from start to finish

This follows the numbers used in Steps 4 and 5. The pool for the day is 1,000 points. Four posts (W, X, Y, Z) received activity from other users.

| Stage | What happens | Result |
| --- | --- | --- |
| 1. Ledger | All of the day's posts, likes, comments, shares and views are listed, one line per act | Four posts with activity; Asha, Ben, Chen and Dev appear as actors |
| 2. Authenticity | Each act gets a score from 0 to 1. Dev liked 40 posts in a few minutes from one device, so each of his acts scores very low and is dropped | Asha 0.95, Ben 0.90, Chen 0.85; Dev's acts dropped |
| 3. Account scores | Yesterday's scores are used: Asha 0.80, Ben 0.60, Chen 0.70 | Dev's acts are removed from every post; all other acts continue |
| 4. Ranking | Posts are ranked by activity score A, then given percentiles and shares | Z earns 583, Y 298, X 107, W 12 (Step 4) |
| 5. Split | Each post pool is split 50/50 between owner and actors | On Z: owner 292, Asha 144, Ben 34, Chen 113 (Step 5) |
| 6. Release | The day's totals per user are saved and paid into the Growth Pass at 06:00 IST | Everyone's points appear next morning |
| 7. Account score update | Today's daily scores are added to each user's running average | See the table below |

**How the account score update works** (shown as if these four were brand-new accounts on their first scored day, so their history is only the neutral starting value of 0.5, worth 7 days)

| User | Daily score (D) | Confidence (c) | Account score after the day | Points earned today (on post Z) |
| --- | --- | --- | --- | --- |
| Asha | 0.90 | 1.00 | 0.550 | 144 |
| Ben | 0.85 | 1.00 | 0.544 | 34 |
| Chen | 0.80 | 1.00 | 0.538 | 113 |
| Dev | 0.15 | 1.00 | 0.456 | 0 |

Asha, Ben and Chen move up slightly because their day was genuine. Dev moves down slightly: one bad day does not condemn him, but if the pattern continues his score keeps falling until it passes below 0.30 and his acts are removed everywhere.

In real use, Asha, Ben and Chen would already have a longer record, as the payout shares above assume (0.80, 0.60 and 0.70), so a single day would move their scores by less than shown here.

## Data model: what is stored

The engine only reads the existing platform tables (posts, comments, post\_reactions, post\_shares, post\_impressions, user\_follows and so on). It writes to six new tables, all prefixed `cie_`, and to the existing `points_ledger` at release time.

| Table | One row per | Purpose |
| --- | --- | --- |
| `cie_runs` | Scoring day | Records each nightly run: the day, the pool size, status and timings. Makes the job safe to repeat |
| `cie_act_ledger` | Act | The daily ledger: who did what, to which post, its weight, its authenticity and whether it was kept or dropped |
| `cie_user_daily` | User per active day | The daily activity score (D), the activity weight (W) and the confidence (c) |
| `cie_account_scores` | User | The current account score (S) with the two running totals that make updating it cheap |
| `cie_post_daily` | Post per day | Activity score, rank, percentile, share, post pool and the owner and actor halves |
| `cie_awards` | Payout line | Every points payout, by user, post and role (owner or actor), with its status |

**Columns**

| Table | Column | Meaning |
| --- | --- | --- |
| `cie_runs` | `run_id`, `score_date` | Identifier and the day scored (IST) |
|  | `pool_points` | The day's pool, taken from settings |
|  | `status` | started, calculated, released or failed |
|  | `started_at`, `finished_at` | Timings, for monitoring |
| `cie_act_ledger` | `act_id`, `run_id`, `score_date` | Identifier, run and day |
|  | `actor_user_id` | The user who did the act |
|  | `act_type` | post, comment, like, share, view, repost, comment\_like, comment\_reply |
|  | `post_id`, `comment_id`, `owner_user_id` | What the act was on and who owns it. The owner is the post author or, for comment acts, the comment author |
|  | `source_table`, `source_id` | The original row, so any line can be traced back |
|  | `weight` | The act type weight (w) |
|  | `authenticity` | The act score (a), 0 to 1 |
|  | `status` | kept or dropped |
|  | `drop_reason` | Why it was dropped, for review |
| `cie_user_daily` | `user_id`, `score_date` | Key |
|  | `total_weight` | W, the day's activity weight |
|  | `daily_score` | D |
|  | `confidence` | c |
| `cie_account_scores` | `user_id` | Key |
|  | `score` | S, the current account score |
|  | `conf_sum`, `weighted_sum` | N = Σc and M = Σc·D, the running totals |
|  | `active_days` | Number of days with activity |
|  | `updated_on` | Last day included |
| `cie_post_daily` | `post_id`, `score_date` | Key |
|  | `owner_user_id`, `owner_score` | Owner and the account score used |
|  | `activity_score`, `rank_pos`, `percentile`, `share` | A, i, r and P' |
|  | `post_pool`, `owner_points`, `actor_pool` | Results of Steps 4 and 5 |
| `cie_awards` | `award_id`, `run_id`, `score_date` | Identifier, run and day |
|  | `user_id`, `post_id`, `role`, `act_type` | Who was paid, for what, and as owner or actor |
|  | `points` | Whole points |
|  | `status` | calculated, released or cancelled |

The unique key on `cie_act_ledger` stops the same source row being counted twice, and the unique date on `cie_runs` stops a day being scored twice. These two constraints are what make re-running a failed night safe.

Column types for ids (uuid here) must match the live tables; this will be confirmed against the database before the tables are created.

## The daily run: when and how it works

The engine scores one full day at a time. The scoring day is the calendar day in India time (IST, Asia/Kolkata), midnight to midnight.

| Time (IST) | Job | What it does |
| --- | --- | --- |
| 01:00 | Nightly scoring | Scores the previous day and writes results as calculated, not yet paid |
| 01:00 to about 02:00 | Checks | Totals are compared with the pool, and unusual results are flagged for review |
| 06:00 | Release | Copies each user's day total into `points_ledger`, so points appear in the Growth Pass |

The three-hour gap between scoring and release gives the team a window to look at flagged results and cancel a day before anyone is paid.

**Steps of the nightly job.** Each step reads the output of the one before it.

1. **Open the run.** Insert a row in `cie_runs` for the day. If one already exists and is finished, stop.
2. **Build the ledger.** Read the day's posts, comments, reactions, shares, reposts and views from the platform tables and write one line per act to `cie_act_ledger`, with its type weight.
3. **Score authenticity.** Give each act its score a using the rules in Step 2. Mark acts below the drop threshold as dropped, with a reason.
4. **Apply account scores.** Read yesterday's scores from `cie_account_scores`. Drop acts by users below 0.30 and weight the rest by the actor's score.
5. **Score and rank posts.** Calculate A for each post, rank them, and compute percentiles and shares.
6. **Fill the pool.** Calculate x and each post's pool, then split it between the owner and the actors.
7. **Write awards.** Write one line per payout to `cie_awards` as calculated, after rounding to whole points.
8. **Update account scores.** Calculate each active user's daily score D and confidence c, then update their running totals and score.
9. **Close the run.** Mark the run calculated and run the checks.

At 06:00 the release job copies totals to `points_ledger` with the action type `cie.daily_contribution` and the day as the reference. The existing unique rule on that table rejects a second copy, so running the release twice does not pay anyone twice.


**If something fails.**

- Scoring fails part-way: the whole night is one database transaction, so nothing is half-written. Fix the cause and run it again.
- Scoring does not finish before 06:00: the release does not run for that day. The day is paid when scoring completes, and the next day is not blocked.
- A day looks wrong: set its awards to cancelled before 06:00. Nothing is paid.
- A mistake is found after release: points are not taken back automatically. A correcting entry is made in `points_ledger` by the team.

Each act belongs to the day shown by its own timestamp in IST, so an act made at 23:59 is scored with that day, even if it was saved a moment later.

## Settings the team can change

Every number in the model is a setting, stored in the existing `points_settings` table. Changing one needs no code change and applies from the next nightly run.

| Setting | Starting value | What it controls |
| --- | --- | --- |
| Daily pool | To be decided by the team | Total points shared each day |
| Act weights (w) | Post 5, repost 4, comment 3, share 3, reply 2, like 1, comment like 0.5, view 0.2 | How much each type of act counts |
| Guest view factor | 0.20 | Share of the view weight given to guest views |
| Nested-activity boost | 0.5 | How much likes and replies raise a comment's weight |
| Owner share (α) | 0.50 | The owner's part of each post pool |
| Percentile curve (γ) | 2 | Higher values reward top posts more; 1 makes the split proportional to rank |
| Starting score (S₀) | 0.50 | The score every new account begins with |
| Prior length (m) | 7 | How many days of neutral history a new account starts with. Higher values make scores move more slowly |
| Reference weight (W\_ref) | 10 | The activity weight at which a day counts fully |
| Removal threshold | 0.30 | Account score below which acts are removed |
| Act drop threshold | To be set with Step 2 | Authenticity below which a single act is dropped |
| Inactive-day drift | Off | Optional: pulls the score towards 0.50 on days with no activity |

The act weights and starting values above are proposals to be tuned. They should be reviewed after the first two to four weeks of real data.

## Safeguards, limits and trade-offs

**Safeguards built into the design**

| Risk | Safeguard |
| --- | --- |
| Fake accounts liking and commenting to farm points | Act authenticity (Step 2) and the account score (Step 3) remove their acts from every payout |
| Mutual like rings | Repeated activity between the same small group lowers authenticity for those acts |
| One viral post taking the whole pool | Percentile ranking limits the gap between posts (Step 4) |
| A user raising their own score and using it the same day | Payouts use the previous day's account score |
| A new account jumping to a very high or very low score | The starting value of 0.5 worth 7 days of history, plus day confidence |
| Paying the same day twice | Unique day in `cie_runs`, unique source rows in the ledger, and the unique rule on `points_ledger` |
| Paying more than the pool | x is calculated so the shares add up to exactly the pool |
| A bad run reaching users | Three-hour review window between scoring (01:00) and release (06:00) |

**Trade-offs we accepted**

- **Rank over size.** Percentiles are fair and hard to game, but a post that is far better than the rest earns only modestly more. Lower γ to 1.5 or raise it to 3 to change this.
- **A fixed daily pool.** Total spend is predictable, but on a quiet day each post earns more, and on a busy day less. Payouts depend on what everyone else did that day.
- **Slow-moving scores.** The all-time average protects users from one bad day but also means a long-standing bad score takes weeks to repair, and a long-standing good score can hide a recent change in behaviour.
- **Rules first, learning later.** The authenticity rules are simple and explainable, but they will miss clever abuse and may wrongly mark some honest users. Step 2 describes the machine learning upgrade.
- **Next-day payout.** Users see points the morning after, not immediately.
- **Views are cheap.** Views carry little weight because they are easy to fake, so an audience that only reads earns very little.

**Known limits**

- Dropped acts and low scores can be wrong. Users who are affected need a way to ask for a review.
- Views depend on how `post_impressions` is recorded (when the post is shown or when it is opened). This has not been confirmed yet.
- Comment reactions are included at a low weight, but the exact columns of `comment_reactions` have not been checked.
- Some pages and group activity may behave differently from personal posts and should be reviewed after launch.
- Weights, thresholds and the pool are starting values and need tuning on real data.

## Open questions and next steps

**Questions to confirm before building**

1. How large should the daily pool be, and should it be fixed or tied to a budget?
2. What does `status = 'pending'` mean in `points_ledger`, and does the Growth Pass count pending points?
3. Which `action_type` values already exist in `points_ledger`, so the new `cie.daily_contribution` does not clash?
4. Is `post_impressions` written when a post is shown in the feed, or when it is opened?
5. What are the exact columns of `comment_reactions`, and how are pages, groups and calls recorded?
6. Should the 50/50 owner split be the same for pages and groups as for personal posts?
7. Do users see their account score, or is it kept internal?
8. What is the review process for users who say they were wrongly penalised?

**Next steps**

| Step | What | Output |
| --- | --- | --- |
| 1 | Confirm the open questions above | Final settings |
| 2 | Create the six `cie_` tables | Empty tables in staging |
| 3 | Build the nightly job and the release job | Jobs that run at 01:00 and 06:00 IST |
| 4 | Run on past data without paying anyone (a dry run) | Scores and distributions to check |
| 5 | Tune weights, γ and thresholds from the dry run | Agreed settings |
| 6 | Go live with a small pool, then raise it | Daily points in the Growth Pass |
| 7 | Review after 2 to 4 weeks, and consider the machine learning upgrade | Updated model |

## SQL

### Table definitions

```sql
CREATE TABLE cie_runs (
  run_id      bigserial PRIMARY KEY,
  score_date  date NOT NULL UNIQUE,
  pool_points integer NOT NULL,
  status      text NOT NULL DEFAULT 'started',
  started_at  timestamptz NOT NULL DEFAULT now(),
  finished_at timestamptz
);

CREATE TABLE cie_act_ledger (
  act_id        bigserial PRIMARY KEY,
  run_id        bigint NOT NULL REFERENCES cie_runs,
  score_date    date NOT NULL,
  actor_user_id uuid NOT NULL,
  act_type      text NOT NULL,
  post_id       uuid,
  comment_id    uuid,
  owner_user_id uuid,
  source_table  text NOT NULL,
  source_id     text NOT NULL,
  weight        numeric(6,2) NOT NULL,
  authenticity  numeric(4,3) NOT NULL,
  status        text NOT NULL DEFAULT 'kept',
  drop_reason   text,
  UNIQUE (source_table, source_id, act_type)
);

CREATE TABLE cie_user_daily (
  user_id      uuid NOT NULL,
  score_date   date NOT NULL,
  total_weight numeric(8,2) NOT NULL,
  daily_score  numeric(4,3) NOT NULL,
  confidence   numeric(4,3) NOT NULL,
  PRIMARY KEY (user_id, score_date)
);

CREATE TABLE cie_account_scores (
  user_id      uuid PRIMARY KEY,
  score        numeric(4,3) NOT NULL DEFAULT 0.500,
  conf_sum     numeric(10,3) NOT NULL DEFAULT 0,
  weighted_sum numeric(10,3) NOT NULL DEFAULT 0,
  active_days  integer NOT NULL DEFAULT 0,
  updated_on   date
);

CREATE TABLE cie_post_daily (
  post_id        uuid NOT NULL,
  score_date     date NOT NULL,
  owner_user_id  uuid NOT NULL,
  owner_score    numeric(4,3) NOT NULL,
  activity_score numeric(10,3) NOT NULL,
  rank_pos       integer NOT NULL,
  percentile     numeric(5,2) NOT NULL,
  share          numeric(8,6) NOT NULL,
  post_pool      integer NOT NULL,
  owner_points   integer NOT NULL,
  actor_pool     integer NOT NULL,
  PRIMARY KEY (post_id, score_date)
);

CREATE TABLE cie_awards (
  award_id   bigserial PRIMARY KEY,
  run_id     bigint NOT NULL REFERENCES cie_runs,
  score_date date NOT NULL,
  user_id    uuid NOT NULL,
  post_id    uuid,
  role       text NOT NULL,
  act_type   text,
  points     integer NOT NULL,
  status     text NOT NULL DEFAULT 'calculated'
);
```

### Release query

```sql
INSERT INTO points_ledger (user_id, action_type, points, ref_id, meta, status)
SELECT user_id, 'cie.daily_contribution', SUM(points), :score_date::text,
       jsonb_build_object('source', 'cie', 'run_id', MAX(run_id)), 'pending'
FROM cie_awards
WHERE score_date = :score_date::date AND status = 'calculated'
GROUP BY user_id
HAVING SUM(points) > 0
ON CONFLICT ON CONSTRAINT unique_points_event DO NOTHING;

UPDATE cie_awards SET status = 'released'
WHERE score_date = :score_date::date AND status = 'calculated';
```
