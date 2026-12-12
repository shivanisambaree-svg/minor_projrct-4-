#  BingePlay Streaming Analytics — Advanced SQL Minor Project

An end-to-end product and subscription analytics project built for **BingePlay**, a fictional Indian OTT streaming platform. Developed as part of **The Unlox Academy (Data Analytics & Data Science Track — Week 4)**, this project answers 12 real-world business questions ranging from Monthly Recurring Revenue (MRR) reporting and device engagement to gaps-and-islands retention streaks and churn signal detection using MySQL and Python (`SQLAlchemy` + `pandas`).

---

##  Project Overview

BingePlay launched in India on **1 January 2024** with three subscription tiers (**Basic ₹199**, **Premium ₹399**, **Family ₹699**/month), a 100-show catalog spanning 7 Indian and international languages, and 3,000 registered users.

Acting as BingePlay's founding Data Analyst, this repository queries a 5-table relational database to solve 12 business problems across three complexity tiers while handling production data edge cases:

- Nullable foreign keys (`watch_sessions.user_id`)
- Open-ended subscription end dates (`subscriptions.end_date IS NULL`)
- Multi-row user subscription histories (renewals, upgrades, downgrades, churn-and-return)
- Window-function filtering rules (CTE + `LAG()`)

---

## Database Schema (`bingeplay`)

The MySQL database (`bingeplay_setup.sql`) consists of five interconnected tables:

| Table | Row Count | Primary Key | Description & Key Notes |
| :--- | :---: | :--- | :--- |
| **`users`** | 3,000 | `user_id` (`U00001`–`U03000`) | User demographics (`city`, `age_group`), `signup_date` (Jan–Jun 2024), and `referral_source`. |
| **`subscriptions`** | 4,497 | `subscription_id` (`SUB00001`+) | Subscription lifecycle (`plan`, `start_date`, `end_date`, `status`, `monthly_price_inr`). Users can have multiple rows. `end_date IS NULL` indicates an ongoing subscription. |
| **`shows`** | 100 | `show_id` (`S001`–`S100`) | Content catalog (`category`, `language`, `release_year`, `imdb_rating`, `is_original`, `min_plan`). |
| **`watch_sessions`** | 100,351 | `session_id` (`1`–`100351`) | Playback logs (`user_id`, `show_id`, `session_date`, `watch_minutes`, `device_type`, `completed`). **Contains 2 rows where `user_id IS NULL`.** |
| **`ratings`** | 5,000 | `rating_id` (`1`–`5000`) | Explicit user ratings (`stars` 1–5, `rated_date`). |

---

## Business Questions Covered

### Tier 1 — Foundations
1. **Q1 — Active Revenue:** Calculate active subscription count and Monthly Recurring Revenue (MRR) as of `30 June 2024`, accounting for open-ended (`end_date IS NULL`) and future-dated (`end_date > '2024-06-30'`) active plans.
2. **Q2 — Signup Momentum:** Track monthly user acquisition from January to June 2024 and identify the peak signup month.
3. **Q3 — Device Analytics:** Evaluate session volume, total/average watch time, and completion rates across `Mobile`, `TV`, `Laptop`, and `Tablet` (excluding `NULL` user sessions).
4. **Q4 — Rating Distribution:** Break down 1–5 star rating counts and percentages, highlighting overall positive sentiment (4–5 stars).
5. **Q5 — Originals vs. Acquired Content:** Compare catalog size, average IMDb rating, and release year between BingePlay Originals (`is_original = 1`) and acquired titles (`is_original = 0`).

### Tier 2 — Joins & Subqueries
6. **Q6 — Binge Day Detection:** Identify Q2 2024 binge days (a single user watching the exact same show 5+ times on a single calendar date) and find the top binge watcher.
7. **Q7 — Q1 Signups Who Never Watched *(The `NULL` Trap)*:** Identify Q1 2024 signups with zero playback activity using `LEFT JOIN ... IS NULL` / `NOT EXISTS` to avoid the `NOT IN` + `NULL` trap.
8. **Q8 — Over-Paying Premium/Family Users:** Detect active Premium/Family subscribers whose entire watch history consists strictly of `Basic`-tier content (`min_plan = 'Basic'`).
9. **Q9 — Upgrade Success Cohort:** Measure conversion volume and average days-to-upgrade for January 2024 signups who started on `Basic`, upgraded to `Premium`/`Family`, and remained active on `30 June 2024`.
10. **Q10 — Cliffhanger Comebacks:** Use a self-join on `watch_sessions` to quantify incomplete sessions (`completed = 0`) followed by a repeat watch of the same show within 1 to 7 days, identifying the top comeback-inducing show.

### Tier 3 — Advanced Product Intelligence
11. **Q11 — Consecutive-Week Engagement *(Gaps & Islands)*:** Compute ISO calendar week streaks using `ROW_NUMBER()` offsets to find users active for 4+ consecutive weeks and determine the longest streak.
12. **Q12 — Churn Signal Detection *(CTE + `LAG()`)*:** Flag users active in May 2024 whose total watch minutes dropped by $\ge 50\%$ in June 2024 for targeted retention outreach.

---

##  Tech Stack & Prerequisites

- **Editor / IDE:** Visual Studio Code (with **Python**, **Jupyter**, and **MySQL** extensions) or Visual Studio
- **Database:** MySQL 8.0+ (MySQL Workbench or MySQL CLI)
- **Python Environment:** Python 3.9+
- **Libraries:** `pandas`, `sqlalchemy`, `pymysql`, `jupyter`, `ipykernel`

Install required Python packages in your terminal:

```bash
pip install pandas sqlalchemy pymysql jupyter ipykernel
```

---

##  Opening & Running in Visual Studio Code / Visual Studio

1. **Open the Project Folder:**
   - Open **VS Code** (or **Visual Studio**) → `File` → `Open Folder...` → select your `BingePlay` project directory.
2. **Preview This README:**
   - Click `README.md` in the Explorer sidebar and press **`Ctrl + Shift + V`** (Windows/Linux) or **`Cmd + Shift + V`** (Mac) to open the rendered Markdown preview.
3. **Initialize the MySQL Database:**
   - Run `bingeplay_setup.sql` using your MySQL extension in VS Code or via the integrated terminal (`Ctrl + `` ` ``):

   ```bash
   mysql -u root -p < bingeplay_setup.sql
   ```

   - Verify table row counts and the `NULL` edge case:

   ```sql
   USE bingeplay;

   SELECT 'users' AS tbl, COUNT(*) AS row_count FROM users
   UNION ALL SELECT 'subscriptions', COUNT(*) FROM subscriptions
   UNION ALL SELECT 'shows', COUNT(*) FROM shows
   UNION ALL SELECT 'watch_sessions', COUNT(*) FROM watch_sessions
   UNION ALL SELECT 'ratings', COUNT(*) FROM ratings;

   -- Verify the 2 NULL user_id rows in watch_sessions
   SELECT COUNT(*) AS null_user_sessions FROM watch_sessions WHERE user_id IS NULL;
   ```

4. **Run the Jupyter Notebook in VS Code:**
   - Open `bingeplay_<yourname>.ipynb` directly inside VS Code.
   - Select your Python kernel in the top-right corner of the notebook editor.
   - Update your database credentials in the connection cell:

   ```python
   from sqlalchemy import create_engine
   import pandas as pd

   engine = create_engine("mysql+pymysql://root:<your_password>@localhost:3306/bingeplay")
   ```

   - Click **Run All** in the top toolbar to execute all queries via `pd.read_sql()` and inspect outputs inline.

---

##  Repository Structure

```text
BingePlay-Analytics/
├── bingeplay_setup.sql          # DDL & seed data script for the 5-table bingeplay schema
├── bingeplay_<yourname>.ipynb   # Jupyter Notebook containing SQL queries, outputs & insights
├── BingePlay_Project_Brief.pdf  # Official project specification, schema notes & rubric
└── README.md                    # Project documentation
```
