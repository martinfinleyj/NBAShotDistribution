# NBA Shot Distribution Optimization (2024–25)

## Project Overview

How many more points could NBA players expect to score by changing where they shoot, not how well they shoot?

This project introduces GODSPEED (Gain from Optimized Distribution of Shots, Player Expected-points Efficiency Delta), which uses linear programming to estimate each player's potential gain in expected points per 100 shots.

Current vs. optimized expected points for ranked players

## Key Findings

Key findings
- +5.58 expected points per 100 shots: average modeled gain across 417 players (median +4.76)
- Centers have the largest average gain (+8.14), while guards have the smallest (+4.78)
- Victor Wembanyama has the highest GODSPEED among ranked players (+18.35)
- Shot volume had little linear relationship with GODSPEED (r = -0.05, p = 0.34)

| Ranked player | GODSPEED / 100 | Attempts |
| :--- | :--- | :--- |
| Victor Wembanyama | 18.35 | 857 |
| Joel Embiid | 14.09 | 315 |
| Jayson Tatum | 12.20 | 1,640 |
| Kyrie Irving | 11.23 | 945 |
| Kawhi Leonard | 10.42 | 746 | 

These are model estimates under the assumptions below, not predictions of real scoring.

## Research Questions

| # | Question | Status |
| :--- | :--- | :--- |
| 1 | Which positions leave the most expected points on the table? | Answered: Centers (+8.14), then center-forwards (+7.84); guards with the least (+4.78)|
| 2 | Could NBA players convert more shots without sacrificing scoring efficiency? | Partly Answered: Under constant shooting percentages, the model finds a gain for most players, although real shooting percentages are not constants |
| 3 | Does the shot-tracking data have arena specific location bias? | Future work |
| 4 | How identifiable is a player from their shot map alone? | Future work |

## Data

- 2024-24 play-by-play: 1,230 regular-season, 6 play-in and 84 playoff games
- Player positions from a player index file
- A player ranking file, used to pick players shown in the ranked chart
- 234,973 field-goal attempts from 566 players; 229,015 attempts from 417 players remain after requiring at least 100 attempts

Sources: [add link]

## Process

### 1. Clean and merge
- Join play-by-play events to the player index on player ID to attach names and positions
- Keep only made and missed shots, and flag each as made (1) or missed (0)
- Flag three-pointers and assisted shots by parsing the player description text
- Strip position suffixes from the ranking file's player names so they can be matched

### 2. Build court coordinates
- Convert raw tracking coordinates to feet on a half-court: court_x = x/10 + 25, court_y = y/10 + 5.25
- Draw the court (lines, paint, arc, hoop) with Matplotlib and plot each player's shots on it
- Show makes as a density heat map with made shots in green and misses marked with red Xs

<img width="486" height="473" alt="Steph Curry Shot Distribution" src="https://github.com/user-attachments/assets/01c19641-c230-434e-b2d5-ab240244d1c8" />

### 3. Assign each shot to a zone.
Every shot lands in exactly one zone, which I confirmed by checking zone counts sum to the total

| Zone | Definition | Attempts |
| :--- | :--- | :--- |
| Paint | Inside a 16 ft x 19 ft lane | 112,761 |
| Midrange | Any other two-pointer | 23,431 |
| Corner three | Three-pointer less than 14 ft up the court from the baseline | 25,250 |
| Above-the-break three | All other three-pointers | 73,531 |

### 4. Measure each player's current profile

- Filter to players with at least 100 attempts
- Calculate shot share (distribution) and shooting percentage for every player and zone
- Fill in zero-attempt zones so every player has all four zones, using the position's average percentage
- Calculate expected points E(p) = shooting % × point value, and each zone's contribution cE(p) = E(p) × shot share

### 5. Set realistic limits
For each position and zone, the 10th and 90th percentile of shot share become the lower and upper bounds, so the model can't recommend something no one at that position does.

### 6. Optimize
For each player, solve a linear program with SciPy's HiGHS solver. With shot share x, shooting percentage p and point value v.

### 7. Score
GODSPEED = 100 × (optimized expected points per shot − current). A negative score means the player's real shot mix falls outside the limits and does better than any allowed mix (29 players).

### 8. Compare players and test patterns
- Chart each ranked player's current and optimized points per 100 shots
- Plot shot count against GODSPEED on a log axis and compute Pearson correlation

<img width="615" height="547" alt="Shot Count vs. GODSPEED" src="https://github.com/user-attachments/assets/8e331f76-050c-4e2a-8f29-2555a1adfac3" />

- There is no real correlation between Shot Count and GODSPEED once only selecting players with at least 100 attempts

The vertical axis starts at zero, so players with negative scores are not shown

## Limiations

- Shooting percentage is assumed to stay the same as shot mix changes
- Zone percentages based on few attempts can be noisy
- Free throws, defense, shot clock and teammates are not modeled
- Positional limits may not reflect an individual player's skills
- Positions come from the index file, so the data has seven labels (such as C-F and G-F) rather than five
- Known issue: accented names do not match the ranking file, so Dončić, Jokić and Vučević are missing from the ranked chart

## Future work

- Let shooting percentage fall as volume rises
- Shrink small-sample percentages towards position averages
- Test for arena-specific bias in shot locations
- Test whether players can be identified from their shot maps

### Author
Finn Martin, Data Science student, University of Wisconsin-Madison
