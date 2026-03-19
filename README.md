# CS 351 Assignment 1: Interactive Regression App

**Deliberate Practice: Can One Check-in Change a Trajectory?**

An interactive exhibit demonstrating how a single data point can reverse the sign of a regression slope through leverage. Built for CS 351 (Regression) at Minerva University.

## What it does

The app models the regression of Belonging Satisfaction on Belonging Frustration across an athlete's weekly check-ins using the ABC Assessment framework. All data points are draggable. The regression line, slope, and intercept update in real time.

- **Exhibit 1** explains the regression model and variables
- **Exhibit 2** shows two side-by-side scatterplots: four check-ins (negative slope) and five check-ins (slope flipped by a high-leverage outlier)
- **Exhibit 3** compares the regression results and interprets the sign flip

## How to use

Open the app at **[duplex285.github.io/minervacs351](https://duplex285.github.io/minervacs351/)** or download `index.html` and open it in any browser.

Drag any point to see the regression update. Try dragging Check-in 5 to different positions to observe how leverage affects the slope.

## Context

The ABC Assessment is a psychometric instrument that measures athlete motivation through Self-Determination Theory. It scores six subscales (Ambition, Belonging, and Craft, each split into Satisfaction and Frustration) on a 0-10 scale derived from 1-7 Likert items. This app focuses on the Belonging domain.

## Dependencies

None. The app is a single HTML file that loads Chart.js and the chartjs-plugin-dragdata from CDN.
