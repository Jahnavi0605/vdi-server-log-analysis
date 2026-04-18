# vdi-server-log-analysis


**Course:**  Business Data Analytics | **Tool:** R

## Overview
End-to-end analysis of a Virtual Desktop Infrastructure (VDI) server log dataset using R. The goal was to answer key operational questions about system usage patterns — identifying total users, daily averages, peak days, top applications, and the most active off-site users.

## 🎯 Key Findings

| Question | Finding |
|---|---|
| Total unique users | **2,894 users** |
| Average users per day | **123.8 users/day** |
| Peak users in one day | **516 users** |
| #1 App by runtime | **WINWORD — 47.4M seconds** |
| #2 App by runtime | **Firefox — 42.9M seconds** |
| #3 App by runtime | **SAP Logon — 31.5M seconds** |
| Most active off-site user | **userid5179 — 2,575 logins** |

## 📊 Visualisations
- Line chart: Average number of users per day (Jan–Jul 2015)
- Bar chart: Highest number of users per day
- Bar chart: Top 3 applications by total runtime
- Bar chart: Top 3 users by off-site login count

## 🛠️ Tech Stack
- **Language:** R
- **Libraries:** `dplyr`, `ggplot2`, `lubridate`, `tidyr`
- **Data:** Two joined datasets — VDI server logs + app usage stats

## 🔍 Methodology
1. Loaded and joined two CSV datasets
2. Cleaned missing values with `na.omit()`
3. Filtered for CMU machines in 2015 only
4. Formatted date columns and computed derived metrics
5. Visualised results using `ggplot2`

## 💡 What I Learned
Working with real server log data taught me how to join disparate datasets, handle messy date formats, and compute meaningful aggregate statistics at scale. The usage patterns revealed clear seasonal trends and identified power users — insights directly useful for IT capacity planning.

---
*Part of my data analytics portfolio — [view all projects](https://github.com/Jahnavi0605)*
