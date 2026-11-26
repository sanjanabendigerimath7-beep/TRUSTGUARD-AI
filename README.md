# TRUSTGUARD AI — Account Screening Prototype

## Features
- **Verify Single Account:** enter one account's profile/activity details and receive fake-account and bot-like screening scores with reasons.
- **Verify Multiple Accounts:** upload `.xlsx`, `.xls`, or `.csv` files, see a preview (up to 10 rows / 12 columns), and screen each row.
- **Possible Doppelganger Matches:** RapidFuzz compares usernames and display names between uploaded rows and lists candidate pairs.
- **Similarity Graph:** NetworkX creates a relationship graph from candidate pairs.
- **Anomaly indicator:** Scikit-learn IsolationForest provides an anomaly score when enough rows are present; this score does not determine the fake/bot classification.

## Spreadsheet columns
Only `username`/`handle` is required. Recommended fields:
`account_id`, `username`, `display_name`, `bio`, `followers`, `following`, `posts_count`, `account_age_days`, `avg_posts_per_day`, `avg_following_increase_per_day`, `repetitive_content`, `has_profile_picture`.

Common alternate column names are normalized. Missing columns are treated as unavailable/zero and can weaken the screening. Results are indicators, not validated real-world probabilities or proof of fraud/automation/impersonation.

## Run on Windows
1. Extract the ZIP.
2. Open the extracted `TRUSTGUARD-AI-upgraded` folder in VS Code.
3. In VS Code: Terminal → New Terminal.
4. Install dependencies: `py -m pip install -r requirements.txt`
5. Start: `py app.py`
6. Open `http://127.0.0.1:5000` in your browser.

The upload accepts files up to 20 MB. This prototype does **not** scrape or fetch live social profiles; only the information you enter or upload is analysed. Doppelganger detection requires multiple accounts and is not performed in Single Account mode.
