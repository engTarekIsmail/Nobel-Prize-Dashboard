# 📋 Data Dictionary — Nobel Prize Dataset

## Overview

This document describes all fields used in the Nobel Prize dashboard analysis.

**Dataset:** Nobel Prize Winners (1901–2023)  
**Source:** Nobel Prize Official API / Kaggle  
**Total Records:** ~1,000 rows  

---

## Field Descriptions

| Field Name | Data Type | Description | Example |
|------------|-----------|-------------|---------|
| `year` | Integer | Year the Nobel Prize was awarded | `1969` |
| `category` | String | Nobel Prize category | `Physics` |
| `prize` | String | Full prize name | `The Nobel Prize in Physics` |
| `motivation` | String | Official citation/reason for the award | `"for contributions to..."` |
| `prize_share` | String | Fraction of prize received | `1/2`, `1/4`, `1/1` |
| `laureate_id` | Integer | Unique identifier for the laureate | `1`, `45`, `200` |
| `laureate_type` | String | Type of recipient | `Individual`, `Organization` |
| `full_name` | String | Full name of laureate or organization | `Albert Einstein` |
| `birth_date` | Date | Date of birth | `1879-03-14` |
| `birth_city` | String | City of birth | `Ulm` |
| `birth_country` | String | Country of birth | `Germany` |
| `sex` | String | Gender of laureate | `Male`, `Female` |
| `organization_name` | String | Affiliated organization at time of award | `University of California` |
| `organization_city` | String | City of affiliated organization | `Berkeley` |
| `organization_country` | String | Country of affiliated organization | `United States of America` |
| `death_date` | Date | Date of death (if applicable) | `1955-04-18` |
| `death_city` | String | City of death (if applicable) | `Princeton` |
| `death_country` | String | Country of death (if applicable) | `United States of America` |
| `age_at_award` | Integer | Calculated age when prize was awarded | `59` |

---

## Category Definitions

| Category | Description | Awards Count |
|----------|-------------|-------------|
| Chemistry | Advances in chemical science | 194 |
| Economics | Economic sciences (added 1969) | 93 |
| Literature | Outstanding literary work | 120 |
| Medicine | Physiology or Medicine discoveries | 227 |
| Peace | Peace promotion and diplomacy | 141 |
| Physics | Fundamental physics discoveries | 225 |

---

## Gender Distribution

| Gender | Count | Percentage |
|--------|-------|------------|
| Male | ~910 | 91% |
| Female | ~60 | 6% |
| Organization | ~30 | 3% |

---

## Top Countries (Birth Country)

| Country | Count |
|---------|-------|
| United States of America | 291 |
| United Kingdom | 91 |
| Germany | 67 |
| France | 58 |
| Sweden | 30 |
| (blank/unknown) | 30 |
| Japan | 28 |
| Canada | 21 |
| Switzerland | 19 |
| Netherlands | 19 |

---

## Notes & Caveats

1. **Country field** reflects birth country at time of birth, not nationality at time of award
2. **Blank birth country** entries exist for some early laureates with incomplete records
3. **Organizations** (e.g., Red Cross, UN) are counted as single laureates
4. **Shared prizes** — some years a prize is split between 2 or 3 recipients
5. **Age at award** is calculated as `year - birth_year`; some records may be approximate

---

*Last updated: 2024*
