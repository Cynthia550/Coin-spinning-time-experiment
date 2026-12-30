# Coin-spinning-time-experiment

This project investigates how **coin type**, **surface material**, and **spinning direction** affect average coin spinning duration, while using blocking to control differences between two operators.

## Objectives
* Evaluate the main effects of coin type, surface material, and spinning direction on mean spinning time.
* Examine two- and three-factor interactions to identify the best-performing tested combination.
* Test whether clockwise (CW) and counterclockwise (CCW) spins show systematic differences due to manual starting technique.

## Experimental Design
* **Design:** Full $2^3$ factorial experiment with **2 operator blocks** (O1, O2) and **3 rounds** nested within each operator.
* **Total Trials:** $2 \times 8 \times 3 = 48$ valid trials.
* **Factors & Levels:**
  * **Coin Type:** Quarter (25¢) vs. Loonie ($1)
  * **Surface Material:** Laminate table vs. Concrete floor
  * **Spinning Direction:** Clockwise (CW) vs. Counterclockwise (CCW)
  * **Blocking Factor:** Two operators (O1, O2)
* **Response Variable:** Elapsed spinning time (seconds), recorded from release until the coin stops completely and lies flat.
* **Randomization:** Run order of the 8 treatment combinations within each round was randomized using R (`set.seed(404)`).

## Statistical Model & Key Findings
We started with a factorial linear model accounting for operators and nested rounds:
```r
duration ~ operator + operator:round + coin_type * surface * direction
