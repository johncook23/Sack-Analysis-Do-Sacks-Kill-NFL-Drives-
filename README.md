# Sack Analysis: Do Sacks Kill NFL Drives?
John Cook

## Overview

This project scrapes play-by-play data for every completed 2026 NFL game
from ESPN (Weeks 1-13, 180 games and 28,235 plays) and uses it to ask
whether sacks kill drives. Comparing identical down-and-distance
situations shows that a sack cuts a drive’s chances of scoring by
roughly 30% compared with an incompletion. The sections below cover the
data collection, the cleaning steps, and nine visualizations.

## STEP 1: Pull from ESPN

``` python
import requests
from bs4 import BeautifulSoup

url = "https://www.espn.com/nfl/playbyplay/_/gameId/401872656"
headers = {
    "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:159.0) Gecko/20100101 Firefox/159.0"
}

resp = requests.get(url, headers=headers)
print(resp.status_code)
print("Borregales kicks 63 yards" in resp.text)

soup = BeautifulSoup(resp.text, "html.parser")
print(len(soup.find_all("section")))
```

## STEP 2: Get the first drive

Each drive on the page is a section holding a drive summary and one card
per play. The first drive is a Seattle punt that ESPN summarizes as 5
plays and 25 yards, while the page lists eight rows once the kickoff, a
penalty, and the punt are included.

``` python
drives = soup.select('section[data-testid="prism-Accordion"]')
print("drives:", len(drives))

first_drive = drives[0]
print(first_drive.select_one("button").get_text(" | ", strip=True))

for card in first_drive.select('section[data-testid="prism-LayoutCard"]'):
    print(card.get_text(" | ", strip=True))
```

## STEP 3: Convert to Dataframe

Every play becomes one row with its game, drive, offense, quarter,
clock, play type, down, distance, yard line, and description. The season
opener produces 149 plays across 19 drives.

``` python
import re
import time
import requests
import pandas as pd
from bs4 import BeautifulSoup

HEADERS = {
    "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:159.0) Gecko/20100101 Firefox/159.0"
}

def scrape_game(game_id):
    url = f"https://www.espn.com/nfl/playbyplay/_/gameId/{game_id}"
    resp = requests.get(url, headers=HEADERS, timeout=30)
    resp.raise_for_status()
    soup = BeautifulSoup(resp.text, "html.parser")

    drives = soup.select('section[data-testid="prism-Accordion"]')
    rows = []

    for i, drive in enumerate(drives, start=1):
        summary = list(drive.select_one("button").stripped_strings)
        drive_result = summary[0]

        img = drive.select_one("picture img")
        m = re.search(r"/scoreboard/(\w+)\.png", img["src"]) if img else None
        offense = m.group(1).upper() if m else None

        drive_plays = drive_yards = drive_time = None
        m = re.search(r"(\d+) plays?, (-?\d+) yards?, (\d+:\d+)", summary[1])
        if m:
            drive_plays, drive_yards, drive_time = int(m.group(1)), int(m.group(2)), m.group(3)

        for card in drive.select('section[data-testid="prism-LayoutCard"]'):
            parts = list(card.stripped_strings)
            if len(parts) < 3 or " - " not in parts[1]:
                continue
            play_type = parts[0]
            clock, quarter = parts[1].split(" - ")
            description = parts[2]

            down = distance = yard_line = None
            if len(parts) > 3:
                m = re.match(r"(\d)\w\w & (\w+) at (.+)", parts[3])
                if m:
                    down, distance, yard_line = m.groups()

            rows.append({
                "game_id": game_id,
                "drive": i,
                "offense": offense,
                "drive_result": drive_result,
                "drive_plays": drive_plays,
                "drive_yards": drive_yards,
                "drive_time": drive_time,
                "quarter": quarter,
                "clock": clock,
                "play_type": play_type,
                "down": down,
                "distance": distance,
                "yard_line": yard_line,
                "description": description,
            })
    if not rows:
        return pd.DataFrame()
    df = pd.DataFrame(rows)
    df.insert(1, "play_num", range(1, len(df) + 1))
    return df

game_df = scrape_game("401872656")
game_df.shape
```

## STEP 4: Get Game IDs from Week 1

ESPN’s weekly schedule links contain each game’s ID.

``` python
def get_game_ids(week, year=2026, seasontype=2):
    url = f"https://www.espn.com/nfl/schedule/_/week/{week}/year/{year}/seasontype/{seasontype}"
    resp = requests.get(url, headers=HEADERS, timeout=30)
    resp.raise_for_status()
    soup = BeautifulSoup(resp.text, "html.parser")

    ids = []
    for a in soup.select('a[href*="/gameId/"]'):
        m = re.search(r"/gameId/(\d+)", a["href"])
        if m and m.group(1) not in ids:
            ids.append(m.group(1))
    return ids

week1_ids = get_game_ids(1)
print(len(week1_ids))
print(week1_ids)
```

## STEP 5: Pull Every Game

Looping through Weeks 1-13. Games that have not been played yet return
no plays and are skipped.

``` python
all_games = []
failed = []
skipped = []

for week in range(1, 14):
    try:
        ids = get_game_ids(week)
    except Exception as e:
        print(f"Week {week}: could not get game IDs ({e})")
        continue

    print(f"Week {week}: {len(ids)} games")

    for gid in ids:
        try:
            df = scrape_game(gid)
            if df.empty:
                skipped.append(gid)
                continue
            if df["quarter"].iloc[-1] not in ("4th", "OT"):
                print(f"  note: {gid} may be unfinished")
            df.insert(1, "week", week)
            all_games.append(df)
        except Exception as e:
            failed.append((gid, str(e)))
            print(f"  failed: {gid} ({e})")
        time.sleep(1.5)

season_df = pd.concat(all_games, ignore_index=True)

print(season_df.shape)
print("games scraped:", season_df["game_id"].nunique())
print("skipped (not played):", len(skipped))
print("failed:", failed)
```

## STEP 6: Save dataframe

The full season is saved as `nfl_2026_playbyplay.csv`, one row per play,
so the analysis can run without re-scraping ESPN.

``` python
import os
save_path = os.path.expanduser("~/Sack-Analysis-Do-Sacks-Kill-NFL-Drives-/nfl_2026_playbyplay.csv")
season_df.to_csv(save_path, index=False)
print("saved to", save_path)
```

## STEP 7: Filter down the data

In order to do further analysis on play-by-play stats, the data needs to
be cleaned up. This block creates the following variables and leaves
23,151 scrimmage plays (runs, passes, and sacks) for analysis:

- **play_cat:** run, pass (including incompletions and interceptions),
  sack, penalty, punt, kickoff, field goal, two-point, admin, or other.
- **yards_gained:** yards on the play for runs, passes, and sacks only,
  with sacks coming out negative.
- **distance_num:** distance as a number, where “Goal” is converted to
  the yards to the end zone.
- **success:** 1 or 0 using the standard success-rate thresholds
  (gaining 40% of the yards needed on 1st down, 60% on 2nd, and 100% on
  3rd and 4th), and 0 on turnovers.
- **next_down / next_distance:** the situation on the following snap in
  the same drive, which is blank when the drive ended on that play.
- **plays:** just the scrimmage plays (no kickoffs, punts, kicks, or
  no-play penalties), which is what the analysis runs on.

``` python
import numpy as np
import pandas as pd

df = season_df.copy()
pt = df["play_type"].str.lower()
desc = df["description"].str.lower()

# --- numeric columns ---
df["down"] = pd.to_numeric(df["down"], errors="coerce")
df["quarter_num"] = df["quarter"].map({"1st": 1, "2nd": 2, "3rd": 3, "4th": 4, "OT": 5})
df["yardline_num"] = pd.to_numeric(df["yard_line"].str.extract(r"(\d+)$")[0], errors="coerce")

# --- distance ---
is_goal = df["distance"].str.lower().eq("goal")
df["goal_to_go"] = is_goal
df["distance_num"] = pd.to_numeric(df["distance"], errors="coerce")
df.loc[is_goal, "distance_num"] = df.loc[is_goal, "yardline_num"]

# --- play category ---
df["play_cat"] = np.select(
    [
        pt.str.contains("kickoff"),
        desc.str.contains("two-point"),
        pt.str.contains("punt"),
        pt.str.contains(r"field goal|\bfg\b"),
        pt.str.contains("sack"),
        pt.str.contains("penalty"),
        pt.str.contains(r"pass|incompletion|interception"),
        pt.str.contains(r"\brun\b|rush"),
        pt.str.contains(r"timeout|end of|two-minute|two minute"),
    ],
    ["kickoff", "two_point", "punt", "field_goal", "sack", "penalty",
     "pass", "run", "admin"],
    default="other",
)
df["no_play"] = desc.str.contains("no play")
df["scramble"] = desc.str.contains("scramble")
df["turnover"] = desc.str.contains("intercepted") | (pt.str.contains("fumble") & ~pt.str.contains("own"))

# Reclassify fumbled plays
fum = pt.str.contains("fumble recovery|fumble return") & ~desc.str.contains("punts|kicks")
df.loc[fum & desc.str.contains("sacked"), "play_cat"] = "sack"
df.loc[fum & df["play_cat"].eq("other") & desc.str.contains("pass"), "play_cat"] = "pass"
df.loc[fum & df["play_cat"].eq("other"), "play_cat"] = "run"

# --- yards gained ---
from_type = pd.to_numeric(df["play_type"].str.extract(r"^(-?\d+)-yd")[0], errors="coerce")
from_desc = pd.to_numeric(df["description"].str.extract(r"for (-?\d+) yards?")[0], errors="coerce")
df["yards_gained"] = from_type.fillna(from_desc)
df.loc[desc.str.contains("no gain") & df["yards_gained"].isna(), "yards_gained"] = 0
df.loc[pt.eq("incompletion") | pt.str.contains("interception"), "yards_gained"] = 0
df.loc[~df["play_cat"].isin(["run", "pass", "sack"]), "yards_gained"] = np.nan

# --- success: 40% of the yards needed on 1st, 60% on 2nd, 100% on 3rd/4th ---
need = df["down"].map({1: 0.4, 2: 0.6, 3: 1.0, 4: 1.0})
df["success"] = (df["yards_gained"] >= need * df["distance_num"]).astype(float)
df.loc[df[["yards_gained", "distance_num"]].isna().any(axis=1) | need.isna(), "success"] = np.nan
df.loc[df["turnover"] & df["success"].notna(), "success"] = 0

# --- situation on the next snap (within the same drive) ---
sit = df[df["down"].notna()]
grp = sit.groupby(["game_id", "drive"])
df.loc[sit.index, "next_down"] = grp["down"].shift(-1)
df.loc[sit.index, "next_distance"] = grp["distance_num"].shift(-1)

# --- drive outcome ---
df["drive_scored"] = df["drive_result"].str.lower().isin(["touchdown", "field goal"])

# --- offensive plays for the analysis ---
plays = df[
    df["play_cat"].isin(["run", "pass", "sack"])
    & ~df["no_play"]
    & df["down"].notna()
    & df["distance_num"].notna()
].copy()
```

## VIZ 1: How Drives End

About 37.4% of drives end in points, with touchdowns at 24.0% and field
goals at 17.4%, which slightly beats the 37.3% that end in a punt.
Turnovers (12.0%) and turnovers on downs (5.7%) make up most of the
rest. Drives that end at the half or the end of the game are excluded,
leaving 3,684 drives as the baseline for the later comparisons.

``` python
import seaborn as sns
import matplotlib.pyplot as plt

def group_result(r):
    r = r.lower()
    if r == "touchdown": return "Touchdown"
    if r == "field goal": return "Field goal"
    if r == "punt": return "Punt"
    if r in ("interception", "fumble"): return "Turnover"
    if r == "downs": return "Turnover on downs"
    if r in ("missed fg", "blocked fg"): return "Missed/blocked FG"
    if r in ("end of half", "end of game"): return "End of half/game"
    return "Other"

drives = df.drop_duplicates(["game_id", "drive"]).copy()
drives["result_group"] = drives["drive_result"].map(group_result)
real = drives[drives["result_group"] != "End of half/game"]

pct = real["result_group"].value_counts(normalize=True).mul(100).round(1)
print(len(real), "drives")
print(pct)

plt.figure(figsize=(8, 4.5))
ax = sns.barplot(x=pct.values, y=pct.index, color="#0C2340")
ax.bar_label(ax.containers[0], fmt="%.1f%%", padding=4)
ax.set_xlabel("Share of drives (%)")
ax.set_ylabel("")
ax.set_title("How 2026 NFL drives end (Through Week 13)")
ax.set_xlim(0, pct.max() + 6)
sns.despine()
plt.tight_layout()
plt.show()
```

    3861 drives
    result_group
    Punt                 37.3
    Touchdown            24.0
    Field goal           17.4
    Turnover             12.0
    Turnover on downs     5.7
    Missed/blocked FG     3.1
    Other                 0.5
    Name: proportion, dtype: float64

![](README_files/figure-commonmark/cell-10-output-2.png)

## VIZ 2: Run % by Down and Distance

Run rate is highest on 2nd & short at 66% and falls steadily as the
distance grows, down to 28% on 2nd & long. The sharpest drop comes on
third down, where teams run about half the time with 1-3 yards to go
(52%) but only 19% of the time once they need four or more. Scrambles
are counted as dropbacks, so the chart compares true runs against
passing plays.

``` python
p = plays.copy()
p["is_run"] = (p["play_cat"] == "run") & ~p["scramble"]

def situation(r):
    d, dist = r["down"], r["distance_num"]
    if d == 1:
        return "1st & 10" if dist == 10 else None
    if d in (2, 3):
        size = "short (1-3)" if dist <= 3 else "medium (4-6)" if dist <= 6 else "long (7+)"
        return f"{int(d)}{'nd' if d == 2 else 'rd'} & {size}"
    return None

p["situation"] = p.apply(situation, axis=1)

order = ["1st & 10",
         "2nd & short (1-3)", "2nd & medium (4-6)", "2nd & long (7+)",
         "3rd & short (1-3)", "3rd & medium (4-6)", "3rd & long (7+)"]

summary = p.groupby("situation").agg(run_pct=("is_run", "mean"),
                                     plays=("is_run", "size")).reindex(order)
summary["run_pct"] *= 100
print(summary.round(1))

plt.figure(figsize=(8, 4.5))
ax = sns.barplot(x=summary["run_pct"].values, y=summary.index, color="#0C2340")
ax.bar_label(ax.containers[0],
             labels=[f"{v:.0f}%  (n={n:,})" for v, n in zip(summary["run_pct"], summary["plays"])],
             padding=4)
ax.axvline(50, color="gray", linestyle="--", linewidth=1)
ax.set_xlabel("Run plays (% of run + dropback plays)")
ax.set_ylabel("")
ax.set_title("Run rate by down and distance, 2026 NFL (Through Week 13)")
ax.set_xlim(0, 100)
sns.despine()
plt.tight_layout()
plt.show()
```

                        run_pct  plays
    situation                         
    1st & 10               50.9   9096
    2nd & short (1-3)      66.4   1204
    2nd & medium (4-6)     50.0   1798
    2nd & long (7+)        28.0   4666
    3rd & short (1-3)      52.0   1347
    3rd & medium (4-6)      9.8   1214
    3rd & long (7+)         9.3   2246

![](README_files/figure-commonmark/cell-11-output-2.png)

## VIZ 3: Avg Yards by Play Type

Completions average 11.2 yards and runs average 4.0, while incompletions
gain nothing. Sacks are the only play type that loses yardage, averaging
-6.5 yards. That puts a sack about 6.5 yards behind an incompletion,
since it costs the offense both a down and field position.

``` python
def play_group(r):
    if r["play_cat"] == "sack":
        return "Sack"
    if r["play_cat"] == "run":
        return None if r["scramble"] else "Run"
    if r["play_type"] == "Incompletion":
        return "Incompletion"
    if "interception" in r["play_type"].lower():
        return None
    return "Completion"

p["play_group"] = p.apply(play_group, axis=1)

order = ["Completion", "Run", "Incompletion", "Sack"]
yds = p.groupby("play_group").agg(avg_yards=("yards_gained", "mean"),
                                  plays=("yards_gained", "size")).reindex(order)
print(yds.round(2))

colors = ["#0C2340" if g != "Sack" else "#C8102E" for g in order]
fig, ax = plt.subplots(figsize=(8, 4.5))
bars = ax.bar(order, yds["avg_yards"].values, color=colors)
ax.bar_label(bars, fmt="%.1f", padding=3)
ax.axhline(0, color="black", linewidth=1)
ax.set_ylabel("Average yards gained")
ax.set_title("Average yards by play type, 2026 NFL (Through Week 13)")
sns.despine()
plt.tight_layout()
plt.show()
```

                  avg_yards  plays
    play_group                    
    Completion        11.19   7749
    Run                3.95   9409
    Incompletion       0.00   4143
    Sack              -6.46    903

![](README_files/figure-commonmark/cell-12-output-2.png)

## VIZ 4: Sack Comparison

On 2nd & 7-10, a sack leaves the offense an average of 14.8 yards to go
on 3rd down, compared with 8.9 after an incompletion and 6.9 after a
short run. Drives that start from a sack score 27% of the time, versus
about 43% after an incompletion or a short run. With 157 sacks in this
sample the exact percentages are approximate, but the gap is large
enough to hold up.

``` python
sub = p[(p["down"] == 2) & p["distance_num"].between(7, 10)].copy()

def outcome(r):
    if r["play_group"] == "Sack":
        return "Sack"
    if r["play_group"] == "Incompletion":
        return "Incompletion"
    if r["play_group"] == "Run" and 0 <= r["yards_gained"] <= 3:
        return "Short run (0-3 yds)"
    return None

sub["outcome"] = sub.apply(outcome, axis=1)
sub = sub.dropna(subset=["outcome"])
sub["third_dist"] = sub["next_distance"].where(sub["next_down"] == 3)

order = ["Short run (0-3 yds)", "Incompletion", "Sack"]
res = sub.groupby("outcome").agg(plays=("outcome", "size"),
                                 avg_yards=("yards_gained", "mean"),
                                 avg_3rd_dist=("third_dist", "mean"),
                                 drive_score_pct=("drive_scored", "mean")).reindex(order)
res["drive_score_pct"] *= 100
print(res.round(2))

colors = ["#0C2340", "#0C2340", "#C8102E"]
labels = [f"{o}\n(n={n})" for o, n in zip(order, res["plays"])]
fig, axes = plt.subplots(1, 2, figsize=(11, 4.5))

bars = axes[0].bar(labels, res["avg_3rd_dist"], color=colors)
axes[0].bar_label(bars, fmt="%.1f", padding=3)
axes[0].set_title("Yards to go on 3rd down afterward")
axes[0].set_ylabel("Average yards to go")

bars = axes[1].bar(labels, res["drive_score_pct"], color=colors)
axes[1].bar_label(bars, fmt="%.0f%%", padding=3)
axes[1].set_title("Drives that end in points")
axes[1].set_ylabel("% of drives")

fig.suptitle("After a 2nd & 7-10: short run vs. incompletion vs. sack (2026, through Week 13)")
sns.despine()
plt.tight_layout()
plt.show()
```

                         plays  avg_yards  avg_3rd_dist  drive_score_pct
    outcome                                                             
    Short run (0-3 yds)    442       1.83          6.88            41.86
    Incompletion           686       0.00          8.89            42.57
    Sack                   157      -5.96         14.83            27.39

![](README_files/figure-commonmark/cell-13-output-2.png)

## VIZ 5: Why sacks are so damaging

Third-down conversion falls from 63% with 1-2 yards to go to 8% with 18
or more. The 14.8 yards left after a typical sack lands in the 14-17
yard range, where only 12% of third downs convert, compared with roughly
27-31% at 7-10 yards. A sack therefore cuts the odds of keeping the
drive alive by more than half.

``` python
t3 = p[p["down"] == 3].copy()
t3["converted"] = t3["yards_gained"] >= t3["distance_num"]

bins = [0, 2, 4, 6, 8, 10, 13, 17, 100]
labels = ["1-2", "3-4", "5-6", "7-8", "9-10", "11-13", "14-17", "18+"]
t3["dist_bin"] = pd.cut(t3["distance_num"], bins=bins, labels=labels)

conv = t3.groupby("dist_bin", observed=True).agg(conv_pct=("converted", "mean"),
                                                 plays=("converted", "size"))
conv["conv_pct"] *= 100
print(conv.round(1))

fig, ax = plt.subplots(figsize=(8, 4.5))
ax.plot(conv.index.astype(str), conv["conv_pct"], marker="o", color="#0C2340", linewidth=2)
for x, y, n in zip(conv.index.astype(str), conv["conv_pct"], conv["plays"]):
    ax.annotate(f"{y:.0f}%\n(n={n:,})", (x, y), textcoords="offset points",
                xytext=(0, 10), ha="center", fontsize=9)
ax.set_ylim(0, conv["conv_pct"].max() + 15)
ax.set_xlabel("Yards to go on 3rd down")
ax.set_ylabel("Conversion rate (%)")
ax.set_title("3rd-down conversion rate by distance, 2026 NFL (Through Week 13)")
sns.despine()
plt.tight_layout()
plt.show()
```

              conv_pct  plays
    dist_bin                 
    1-2           63.2    990
    3-4           49.6    712
    5-6           42.5    859
    7-8           31.3    658
    9-10          26.2    664
    11-13         24.2    430
    14-17         12.4    291
    18+            7.9    203

![](README_files/figure-commonmark/cell-14-output-2.png)

## VIZ 6: Which down is a sack most detrimental

A sack lowers the scoring rate on every down: from 49% to 34% on 1st &
10, from 43% to 27% on 2nd & 7-10, and from 28% to 19% on 3rd & 7-10. In
relative terms, that is a 28-34% drop in a drive’s chances of scoring no
matter when the sack happens. Each down has between 121 and 220 sacks,
so the exact gaps should be read as approximate.

``` python
d = p[((p["down"] == 1) & (p["distance_num"] == 10)) |
      (p["down"].isin([2, 3]) & p["distance_num"].between(7, 10))].copy()
d = d[d["play_group"].isin(["Sack", "Incompletion"])]

tab = (d.groupby(["down", "play_group"])
         .agg(plays=("drive_scored", "size"), score_pct=("drive_scored", "mean"))
         .reset_index())
tab["score_pct"] *= 100
print(tab.round(1))

pv = tab.pivot(index="down", columns="play_group", values="score_pct")
ns = tab.pivot(index="down", columns="play_group", values="plays")

fig, ax = plt.subplots(figsize=(8, 4.5))
x = np.arange(len(pv))
w = 0.38
b1 = ax.bar(x - w/2, pv["Incompletion"], w, color="#0C2340", label="Incompletion")
b2 = ax.bar(x + w/2, pv["Sack"], w, color="#C8102E", label="Sack")
ax.bar_label(b1, labels=[f"{v:.0f}%\n(n={n})" for v, n in zip(pv["Incompletion"], ns["Incompletion"])],
             padding=3, fontsize=9)
ax.bar_label(b2, labels=[f"{v:.0f}%\n(n={n})" for v, n in zip(pv["Sack"], ns["Sack"])],
             padding=3, fontsize=9)
ax.set_xticks(x)
ax.set_xticklabels(["1st & 10", "2nd & 7-10", "3rd & 7-10"])
ax.set_ylim(0, max(pv.max()) + 12)
ax.set_ylabel("Drives that end in points (%)")
ax.set_title("Drive scoring rate after a sack vs. an incompletion, by down")
ax.legend(frameon=False)
sns.despine()
plt.tight_layout()
plt.show()
```

       down    play_group  plays  score_pct
    0   1.0  Incompletion   1293       49.0
    1   1.0          Sack    232       34.5
    2   2.0  Incompletion    686       42.6
    3   2.0          Sack    157       27.4
    4   3.0  Incompletion    431       28.3
    5   3.0          Sack    128       18.8

![](README_files/figure-commonmark/cell-15-output-2.png)

## VIZ 7: Where the lost scores go

After a 1st & 10 sack, 18% of drives end in a touchdown, compared with
26% after an incompletion. The lost scoring mostly shows up as punts,
which rise from 26% to 37%, along with a bump in turnovers from 10% to
16%. Turnovers on downs barely change, so sacked offenses are not going
for it more often; their stalled drives end in punts and turnovers
instead.

``` python
s = p[(p["down"] == 1) & (p["distance_num"] == 10)
      & p["play_group"].isin(["Sack", "Incompletion"])].copy()
s["result_group"] = s["drive_result"].map(group_result)
s = s[s["result_group"] != "End of half/game"]

cols = ["Touchdown", "Field goal", "Missed/blocked FG", "Punt",
        "Turnover", "Turnover on downs", "Other"]
mix = (pd.crosstab(s["play_group"], s["result_group"], normalize="index") * 100)
mix = mix.reindex(columns=cols, fill_value=0).loc[["Incompletion", "Sack"]]
ns = s["play_group"].value_counts()
print(mix.round(1))

palette = {"Touchdown": "#0C2340", "Field goal": "#3E6A9E", "Missed/blocked FG": "#A9BCD6",
           "Punt": "#9AA0A6", "Turnover": "#C8102E", "Turnover on downs": "#E8888F",
           "Other": "#DDDDDD"}
dark = {"Touchdown", "Field goal", "Turnover"}

fig, ax = plt.subplots(figsize=(9, 3.8))
left = np.zeros(len(mix))
for c in cols:
    vals = mix[c].values
    ax.barh(range(len(mix)), vals, left=left, color=palette[c], label=c)
    for i, (v, l) in enumerate(zip(vals, left)):
        if v >= 5:
            ax.text(l + v / 2, i, f"{v:.0f}%", ha="center", va="center", fontsize=9,
                    color="white" if c in dark else "black")
    left += vals

ax.set_yticks(range(len(mix)))
ax.set_yticklabels([f"{g} (n={ns[g]:,})" for g in mix.index])
ax.set_xlim(0, 100)
ax.set_xlabel("Share of drives (%)")
ax.set_title("How drives end after a 1st & 10 incompletion vs. sack (2026, through Week 13)")
ax.legend(ncol=4, loc="upper center", bbox_to_anchor=(0.5, -0.25), frameon=False, fontsize=8)
sns.despine()
plt.tight_layout()
plt.show()
```

    result_group  Touchdown  Field goal  Missed/blocked FG  Punt  Turnover  \
    play_group                                                               
    Incompletion       25.7        24.9                4.6  26.2      10.3   
    Sack               17.9        18.8                1.8  37.2      16.1   

    result_group  Turnover on downs  Other  
    play_group                              
    Incompletion                7.9    0.3  
    Sack                        6.4    1.8  

![](README_files/figure-commonmark/cell-16-output-2.png)

## VIZ 8: Team sack rate

Sack rates vary by more than 3x across offenses, from 10.1% of dropbacks
for the Chargers and the Browns down to 3.2% for the Chiefs. The league
average is 6.6%, and 15 teams sit above it. Dropbacks include passes,
sacks, and scrambles.

``` python
# dropbacks = passes + sacks + scrambles
db = p[p["play_cat"].isin(["pass", "sack"]) | p["scramble"]]
team = db.groupby("offense").agg(dropbacks=("play_cat", "size"),
                                 sacks=("play_cat", lambda s: (s == "sack").sum()))
team["sack_rate"] = team["sacks"] / team["dropbacks"] * 100

# scoring-drive % per offense (excluding end of half/game), saved for chart 3
team["scoring_drive_pct"] = real.groupby("offense")["drive_scored"].mean() * 100

team = team.sort_values("sack_rate", ascending=False)
league_avg = team["sacks"].sum() / team["dropbacks"].sum() * 100
print(team.round(1))
print(f"League average: {league_avg:.1f}%")

fig, ax = plt.subplots(figsize=(8, 9))
colors = ["#C8102E" if v > league_avg else "#0C2340" for v in team["sack_rate"]]
bars = ax.barh(team.index[::-1], team["sack_rate"][::-1], color=colors[::-1])
ax.bar_label(bars, fmt="%.1f%%", padding=3, fontsize=8)
ax.axvline(league_avg, color="gray", linestyle="--", linewidth=1)
ax.text(league_avg, -1.4, f"League avg {league_avg:.1f}%", ha="center", fontsize=8, color="gray")
ax.set_xlabel("Sacks taken per dropback (%)")
ax.set_title("Sack rate by offense, 2026 NFL (through Week 13)")
ax.set_xlim(0, team["sack_rate"].max() + 1.5)
sns.despine()
plt.tight_layout()
plt.show()
```

             dropbacks  sacks  sack_rate  scoring_drive_pct
    offense                                                
    LAC            427     43       10.1               32.5
    CLE            467     47       10.1               35.9
    PHI            426     39        9.2               32.8
    MIA            379     34        9.0               32.4
    TB             419     37        8.8               39.2
    NYJ            403     34        8.4               44.8
    SEA            376     31        8.2               37.6
    PIT            415     32        7.7               40.2
    NYG            447     34        7.6               40.9
    MIN            388     29        7.5               39.5
    CAR            444     33        7.4               44.4
    NE             396     29        7.3               37.4
    ARI            489     34        7.0               34.6
    NO             504     34        6.7               35.2
    BAL            404     27        6.7               38.0
    IND            423     27        6.4               38.3
    LV             443     28        6.3               44.1
    BUF            369     23        6.2               56.2
    GB             456     28        6.1               39.5
    WSH            465     28        6.0               40.8
    HOU            434     26        6.0               47.0
    ATL            398     23        5.8               31.2
    CHI            462     26        5.6               44.2
    DET            432     24        5.6               50.4
    TEN            424     23        5.4               39.0
    CIN            485     26        5.4               50.0
    JAX            410     20        4.9               50.4
    SF             393     18        4.6               51.8
    LAR            445     19        4.3               43.1
    DEN            397     15        3.8               38.5
    DAL            481     18        3.7               54.2
    KC             441     14        3.2               44.2
    League average: 6.6%

![](README_files/figure-commonmark/cell-17-output-2.png)

## VIZ 9: Sack Rate vs. Scoring Drives

Teams that take sacks more often score on fewer drives, with a
correlation of -0.56 between sack rate and scoring-drive percentage.
LAC, PHI, and MIA take many sacks and score on the fewest drives, while
DAL, JAX, and CIN take few and score the most. The relationship is
moderate, not tight: NYJ and CAR score often despite high sack rates,
and DEN scores rarely despite few sacks, so sacks are one piece of what
drives scoring at the team level.

``` python
avg_score = real["drive_scored"].mean() * 100
r = team["sack_rate"].corr(team["scoring_drive_pct"])
print(f"Correlation between sack rate and scoring-drive %: {r:.2f}")

fig, ax = plt.subplots(figsize=(9, 6.5))
ax.scatter(team["sack_rate"], team["scoring_drive_pct"], color="#0C2340", s=45, zorder=3)
for t, row in team.iterrows():
    ax.annotate(t, (row["sack_rate"], row["scoring_drive_pct"]),
                textcoords="offset points", xytext=(4, 4), fontsize=8)

ax.axvline(league_avg, color="gray", linestyle="--", linewidth=1)
ax.axhline(avg_score, color="gray", linestyle="--", linewidth=1)
ax.text(0.02, 0.97, "Few sacks, score a lot", transform=ax.transAxes, va="top", fontsize=9, color="gray")
ax.text(0.98, 0.03, "Many sacks, score less", transform=ax.transAxes, ha="right", fontsize=9, color="gray")

ax.set_xlabel("Sacks taken per dropback (%)")
ax.set_ylabel("Drives that end in points (%)")
ax.set_title(f"Sack rate vs. scoring drives by offense, 2026 NFL (through Week 13)\nr = {r:.2f}")
sns.despine()
plt.tight_layout()
plt.show()
```

    Correlation between sack rate and scoring-drive %: -0.56

![](README_files/figure-commonmark/cell-18-output-2.png)
