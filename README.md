# TikTok Claims Classification Project

**Course 1: Foundations of Data Science** | *Google Advanced Data Analytics Certification*

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

---

## Project Overview
TikTok receives a high volume of user-reported videos and comments containing claims that require review by human moderators. The goal of this project is to build the foundation for a machine learning model that reliably classifies videos as either **claims** (unsourced or unverified information) or **opinions** (personal beliefs or thoughts), helping TikTok reduce its moderation backlog and prioritize queues more efficiently.

This repository contains the **Course 1 end-of-course deliverables**: framing the problem using the **PACE** workflow, inspecting and organizing `tiktok_dataset.csv` in Python, engineering initial engagement-rate features, and delivering a stakeholder-ready executive summary.

> *Note: All team member names, scenarios, and data used in this project are fictitious and created for pedagogical purposes as part of the Google Advanced Data Analytics Certificate.*

---

## Course 1 Learning & Activities Completed
Before executing the TikTok project deliverables, Course 1 covered the core foundations of working on a modern data team:
* **Data Team Roles & Governance:** Applied the **RACI matrix** (Responsible, Accountable, Consulted, Informed) across technical and compliance roles, including Chief Data Officers and data compliance stakeholders.
* **Ethics & Bias Mitigation:** Explored how diverse data teams counter human bias in analytics and AI-driven workflows, and evaluated appropriate use cases for AI.
* **Technical Ecosystem:** Reviewed core database and analytics tooling (SQL Server, Cloud SQL, Excel, Google Cloud, and Python).
* **The PACE Framework:** Practiced structuring end-to-end analytics projects across **Plan, Analyze, Construct, and Execute**, tailoring stakeholder communication for both technical peers and non-technical leadership.
* **Applied Communication & Proposals:** Drafted data project proposals, executive summaries, and stakeholder email updates balancing concise technical rigor with business impact.

---

## Dataset Summary (`tiktok_dataset.csv`)
* **Dimensions:** `19,382` rows and `12` columns *(one row fewer than the 19,383 listed in the data dictionary)*
* **Labeled vs. Missing Data:** `19,084` labeled rows; **`298` rows** contain missing values across 7 columns (`claim_status`, `video_transcription_text`, and all 5 engagement counts)
* **Data Types:**
  * `int64` (3): `#`, `video_id`, `video_duration_sec` (ranges cleanly from 5 to 60 seconds; mean `32.42s`, median `32.0s`)
  * `float64` (5): `video_view_count`, `video_like_count`, `video_share_count`, `video_download_count`, `video_comment_count` *(stored as floats due to `NaN` values)*
  * `str` / `object` (4): `claim_status`, `video_transcription_text`, `verified_status`, `author_ban_status`
* **Identifiers Flagged for Exclusion:** `#` and `video_id` carry no predictive value and will be excluded from modeling.

---

## Key Findings from Initial Inspection

### 1. Balanced Target Variable (`claim_status`)
Among the `19,084` labeled videos, the dataset is nearly evenly split:
| Claim Status | Video Count | Share of Labeled Data |
| :--- | :---: | :---: |
| **Claim** | 9,608 | **50.3%** |
| **Opinion** | 9,476 | **49.7%** |

Because the classes are balanced, severe class imbalance corrections will not be required during initial modeling.

### 2. Massive View Count Gap (~100x)
Overall engagement columns appeared heavily right-skewed (`df.describe()`), with sharp jumps between the 50th and 75th percentiles. Splitting by `claim_status` revealed two clean, distinct populations:
| Claim Status | Mean Views | Median Views |
| :--- | :---: | :---: |
| **Claim** | 501,029.45 | 501,555.0 |
| **Opinion** | 4,956.43 | 4,953.0 |

### 3. Author Ban Status & Claim Volume
Banned and under-review accounts appear disproportionately on claim videos:
| Claim Status | Active | Under Review | Banned |
| :--- | :---: | :---: | :---: |
| **Claim** | 6,566 | 1,603 | **1,439** |
| **Opinion** | 8,817 | 463 | **196** |

Banned authors appear **more than 7x** as often on claim videos than opinion videos, and under-review authors appear **~3.5x** as often. *(Correlation only—does not establish causation.)*

### 4. Normalized Engagement Rates (Feature Engineering)
To compare engagement fairly across videos with wildly different view counts, three new columns were engineered:
* `likes_per_view = video_like_count / video_view_count`
* `comments_per_view = video_comment_count / video_view_count`
* `shares_per_view = video_share_count / video_view_count`

| Claim Status | Author Ban Status | Mean Likes / View | Mean Comments / View | Mean Shares / View |
| :--- | :--- | :---: | :---: | :---: |
| **Claim** | Active | 0.330 | 0.00139 | 0.0655 |
| **Claim** | Banned | 0.345 | 0.00138 | 0.0679 |
| **Claim** | Under Review | 0.328 | 0.00137 | 0.0657 |
| **Opinion** | Active | 0.220 | 0.00052 | 0.0437 |
| **Opinion** | Banned | 0.207 | 0.00043 | 0.0405 |
| **Opinion** | Under Review | 0.226 | 0.00054 | 0.0445 |

**Core Insight:** Engagement level correlates primarily with **`claim_status`**, not just raw author status. Once grouped by claim vs. opinion, engagement rates remain consistent across active, under-review, and banned authors.

---

## Repository Contents
```text
TikTok_project/
├── Activity_Course 2 TikTok project lab.ipynb   # Python data inspection, stats & feature engineering
├── PACE-strategy-document.docx                  # Course 1 PACE framework strategy document
├── TikTok-Claims-Executive-Summary.pptx         # One-page executive summary & 7-slide stakeholder deck
├── tiktok_dataset.csv                           # Pedagogical dataset (19,382 rows, 12 columns)
├── .gitignore                                   # Excludes .ipynb_checkpoints/, __pycache__/, .venv/
└── README.md                                    # Project documentation
