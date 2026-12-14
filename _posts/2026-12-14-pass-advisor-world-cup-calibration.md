---
layout: article
title: "How well did Pass Advisor read the 2022 World Cup?"
date: 2026-12-14 10:00:00 +0800
tags: Analysis
mode: immersive
header:
  theme: dark
article_header:
  type: overlay
  theme: dark
  background_color: '#142019'
  background_image:
    gradient: 'linear-gradient(135deg, rgba(8, 63, 71, .55), rgba(19, 93, 78, .55))'
    src: /assets/images/covers/cover-ocean.jpg
---

In the World Cup final, Argentina and France completed 648 of the 805 passes I could reconstruct. My model gave those passes an average chance of **66.4%**. The teams completed **80.5%**.

<!--more-->

That gap sent me back to [Pass Advisor](/pass-advisor/). I kept the simulation of players racing to the ball and changed how I translate the result into a completion probability. The new estimate for the final is **82.1%**, an overshoot of 1.6 percentage points.

Across all 16 knockout fixtures, the estimate came within **0.40 percentage points** of the observed rate. One quarter-final missed by nearly five points. The difference between those two numbers is why I wanted to publish every match.

## What changed on the pitch

In the [first version]({% post_url 2026-07-20-pass-advisor-interactive-pass-decision-simulator %}), I multiplied control at the target by lane openness and a penalty for distance. A 20-metre pass started with a ceiling of 46.3% from the distance term alone. Even a completely open return pass to a centre-back had to clear that hurdle.

I replaced that calculation with a ground-pass adaptation of [Spearman et al. (2017)](https://www.researchgate.net/publication/315166647_Physics-Based_Modeling_of_Pass_Probabilities_in_Soccer). Every 0.04 seconds I update the ball's position, estimate how soon each visible player can get there and divide the remaining chance of control between the teams. The passer is excluded. A teammate who collects the ball halfway along the route still counts.

That gives me **p**, the chance that a teammate wins control in the simulation. The event data answers a different question. Did the recorded pass count as complete? I fitted a curve between those two quantities, separately for ground, low and high passes.

## What a 50% estimate means

At a raw estimate of 50%, the fitted completion probabilities range from **49.3% for a high ball to 91.1% for a ground pass**. The slider uses the same six coefficients as the simulator.

{% include pass2022/explorer.html %}

The curves describe the types of passes players actually chose. Switching a particular cross to a ground pass would also change which defenders could intercept it. The slider cannot tell us what would have happened on that alternative route.

I used logistic regression, with the log odds of the raw estimate as the input. For a given height, the intercept *a* sets the level and the slope *b* controls how quickly the estimate moves.

```text
log odds = ln(p / (1 − p))
P = 1 / (1 + exp(−a − b × log odds))
```

| Height | Passes fitted | a | b |
|:---|---:|---:|---:|
| Ground | 30,830 | 2.326182 | 0.573034 |
| Low | 4,080 | 1.037375 | 0.743428 |
| High | 6,889 | −0.026748 | 0.248609 |
{: .p22table}

I estimated these coefficients from the 48 group games by maximum likelihood. Four of the 41,803 usable passes had a raw value of zero, leaving **41,799** for the fit. The simulator preserves exact zeros and ones. The coefficients are my estimates from World Cup data. The paper supplies the control model.

**Try it in the [simulator](/pass-advisor/).** Select a red passer, then switch *Pass height* between *Raw physics* and *Ground*. The white star on the success map stays put because each curve preserves the order of the targets. On the EV map it can move. Reward and risk are unchanged, but the app now weights positive net advantage by the calibrated probability, **EV = P × max(0, ΔV)**.

## From 64 games to 55,644 passes

I matched pass events to StatsBomb 360 snapshots by event ID. All figures below cover both teams in regulation time, including stoppage time. I excluded extra time, shoot-outs, unknown outcomes and events without a usable snapshot showing at least one other teammate and one opponent. In the [final I analysed earlier]({% post_url 2026-06-07-reading-a-world-cup-final-through-passing-data %}), that took me from 1,008 regulation-time passes to 811 with snapshots and finally to 805 usable examples.

Each pass has equal weight in the following tables. **Raw** means the uncalibrated physics model. **Fitted** means the same model with the height adjustment. The early distance formula is excluded from these comparisons.

| Sample | Passes | Raw | Fitted | Actual |
|:---|---:|---:|---:|---:|
| All 64 games | 55,644 | 65.21% | 82.86% | 82.96% |
| Group stage | 41,803 | 64.88% | 82.57% | 82.57% |
| Knockouts | 13,841 | 66.20% | 83.73% | 84.13% |
{: .p22table}

The whole tournament includes the games used for fitting. The fitted and observed group averages agree almost exactly, as expected when fitting a logistic regression with an intercept. The more useful question is how the curves travelled to later rounds.

## What changed after the group stage?

I scored each probability against the outcome, using 1 for a completed pass and 0 for a failure. The **Brier score** averages the squared errors. A 90% estimate costs 0.01 if the pass succeeds and 0.81 if it fails. Lower is better.

| Sample | Brier before | Brier after | AUC before | AUC after |
|:---|---:|---:|---:|---:|
| All games | 0.1563 | 0.0951 | 0.850 | 0.893 |
| Groups | 0.1583 | 0.0970 | 0.847 | 0.892 |
| Knockouts | 0.1504 | 0.0896 | 0.859 | 0.898 |
{: .p22table}

Across the 13,841 knockout passes, the Brier score fell by **40.5%**. It fell in all 16 fixtures. AUC measures how often a randomly chosen completed pass outranks a failed one, counting ties as half. The overall AUC gain comes from changing how passes of different heights rank against one another.

| Round | Passes | Raw | Fitted | Actual |
|:---|---:|---:|---:|---:|
| Round of 16 | 7,257 | 66.06% | 83.50% | 84.19% |
| Quarter-finals | 3,350 | 65.38% | 83.06% | 83.91% |
| Semi-finals | 1,583 | 68.42% | 86.66% | 86.23% |
| Third place | 846 | 66.39% | 84.45% | 84.04% |
| Final | 805 | 66.37% | 82.08% | 80.50% |
{: .p22table}

### All 16 matches

The gap is fitted minus actual in percentage points, calculated before rounding. A negative number means the model underestimated completion.

{% include pass2022/knockouts.html %}

Giving each match equal weight, the **mean absolute gap was 1.33 percentage points**. Fifteen games finished within two points. Underestimates and overestimates cancel in the pooled rate, which explains why the combined knockout gap looks smaller.

The exception was **Croatia against Brazil**. The two sides completed 859 of 989 passes in the sample. My estimate rose from 61.88% to 82.09%, still 4.77 points short of the observed 86.86%. Even here the Brier score roughly halved, from 0.1932 to 0.0971. The next place I would look is the footage of passes the model thought were difficult.

[Download the match results for all 64 games (CSV)](https://raw.githubusercontent.com/LittleCaps/LittleCaps.github.io/master/_data/pass2022.csv)

## Where the average hides errors

Ground passes account for about three quarters of the knockout sample. The model gets their average right within 0.18 points. High balls tell a different story.

| Height | Passes | Raw | Fitted | Actual | AUC |
|:---|---:|---:|---:|---:|---:|
| Ground | 10,510 | 73.33% | 93.19% | 93.36% | 0.885 |
| Low | 1,276 | 50.63% | 67.23% | 67.01% | 0.850 |
| High | 2,055 | 39.44% | 45.62% | 47.59% | 0.608 |
{: .p22table}

In the final alone, both the fitted and observed rates for high balls round to 47.6%. Yet their AUC was just 0.648. A model can match the number of completed crosses and still struggle to identify which ones will find a teammate.

The same issue appears when I group all knockout passes by the probability shown on the screen.

| Fitted range | Passes | Mean estimate | Actual |
|:---|---:|---:|---:|
| Below 20% | 187 | 10.15% | 26.74% |
| 20 to <40% | 621 | 33.60% | 39.29% |
| 40 to <60% | 1,751 | 48.64% | 48.03% |
| 60 to <80% | 888 | 70.80% | 66.78% |
| 80 to 100% | 10,394 | 95.07% | 95.41% |
{: .p22table}

The lowest band contains **50 completions**. Adding up the individual probabilities gives about **19 expected completions**. Those 31 extra successes are a better guide to the next revision than another decimal place on the overall average.

## What the replay knows

The most important limitation is the endpoint. When a defender cuts out a pass, the recorded endpoint can be the defender's feet. By asking the model to score a pass to that location, I have already given it a clue about the outcome. I also know the recorded height. The knockout results influenced my choice to fit separate curves, although only group games supplied the coefficients.

The simulator assumes a 16 m/s starting speed for this comparison, players starting from rest and a ball that stops at the target. All heights use the ground trajectory. The 360 frame can omit defenders, so I disable the simulated offside line in the replay. Recorded offside passes still count as failures. A missing pass outcome counts as completion.

I would next freeze these coefficients, use another competition and mark intended targets from footage stopped at the kick. That would test whether the probability is useful at the moment a player has to choose. The World Cup replay only tells us how well the model describes the passes we saw.

---

<img src="/assets/images/posts/pass-calibration/statsbomb.svg" alt="StatsBomb" width="32" height="32" style="vertical-align:middle;margin:0 6px 0 0;border:0;border-radius:0"> Data from [StatsBomb Open Data](https://github.com/statsbomb/open-data) · [World Cup fixtures](https://github.com/statsbomb/open-data/blob/master/data/matches/43/106.json)

[Simulator source](https://github.com/LittleCaps/pass-advisor/blob/7b7bc1f/index.html) · [Reproduce the fit](https://github.com/LittleCaps/pass-advisor/blob/7b7bc1f/scripts/calibrate.mjs) · [More analysis](/analysis.html)
