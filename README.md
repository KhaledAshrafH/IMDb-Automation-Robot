<div align="center">

<img src="assets/IMDb-Automation-Robot-cover-modified.png" alt="IMDb Automation Robot cover" width="100%" />

# IMDb Automation Robot

**Robot Framework + Selenium acceptance tests for IMDb.com: three real user journeys written as Given / When / Then and automated end to end in Chrome.**

<p>
  <img src="https://img.shields.io/badge/Robot_Framework-000000?style=for-the-badge&logo=robotframework&logoColor=white" alt="Robot Framework" />
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/imdb-automation-robot"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/IMDb-Automation-Robot/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

An automated **acceptance-test suite for [IMDb.com](https://www.imdb.com/)**. Three real user journeys are written as **Given / When / Then** scenarios, then automated with **Robot Framework** and **SeleniumLibrary** in a real Chrome browser. Each scenario checks the data on the page, not only that the page loads, and takes a screenshot at every key step.

<table>
  <tr>
    <td align="center"><b>3 / 3</b><br /><sub>scenarios passed</sub></td>
    <td align="center"><b>136</b><br /><sub>checks in one run</sub></td>
    <td align="center"><b>11</b><br /><sub>step screenshots</sub></td>
    <td align="center"><b>1 min 50 s</b><br /><sub>total run time</sub></td>
  </tr>
</table>

<sub>From the recorded run in <a href="log/output.xml"><code>log/output.xml</code></a> (12 May 2023, Robot Framework 6.0.2, Python 3.10, Chrome on Windows). Open <a href="log/report.html"><code>log/report.html</code></a> and <a href="log/log.html"><code>log/log.html</code></a> for the full step-by-step log.</sub>

## 🧪 Scenarios

### 1️⃣ Search for a movie

> **Given** the user is on the IMDb homepage
> **When** they type *"The Shawshank Redemption"* in the search bar and press Search
> **Then** the results page does not say "No results found"
> **And** the first title is exactly *The Shawshank Redemption*
> **And** after expanding the results list, every title contains the search text

### 2️⃣ Open the Top 250 Movies chart

> **Given** the user is on the IMDb homepage
> **When** they open the **Menu** and click **Top 250 Movies**
> **Then** the URL is `https://www.imdb.com/chart/top/?ref_=nv_mv_250`
> **And** the chart shows exactly **250** movies
> **And** the first movie is *The Shawshank Redemption*

### 3️⃣ Advanced search: Action feature films, 2010–2020

> **Given** the user is on the IMDb homepage
> **When** they open **All → Advanced Search → Advanced Title Search**
> **And** tick *Feature Film* and *Action*, and enter release years **2010** to **2020**
> **And** search, then sort the results by **User Rating**
> **Then** every listed title is from 2010–2020 and has *Action* among its genres
> **And** the ratings are in descending order

## 📊 Results

| Scenario | Status | Duration | What was checked in the recorded run |
|---|:-:|:-:|---|
| 1. Search a movie | ✅ PASS | 27.2 s | First result *The Shawshank Redemption*; all **30** listed titles contain the query |
| 2. Top 250 chart | ✅ PASS | 27.9 s | URL matched; **250** rows counted; #1 *The Shawshank Redemption* |
| 3. Advanced search | ✅ PASS | 55.0 s | **50** results on the first page: 50 year checks, 50 genre checks, ratings from **9.6** down to **8.9** in order |

## 📸 Screenshots

Captured by the suite during the recorded run (all 11 are in [`log/Screenshots/`](log/Screenshots)):

<table>
  <tr>
    <td width="50%"><img src="log/Screenshots/12-Show%20Elements%20After%20Click%20Search%20Button_1.jpg" alt="Search results for The Shawshank Redemption" /></td>
    <td width="50%"><img src="log/Screenshots/22-The%20Page%20After%20Click%20TOP%20250%20Movies_1.jpg" alt="Top 250 Movies chart" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Scenario 1: search results</sub></td>
    <td align="center"><sub>Scenario 2: the Top 250 chart</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="log/Screenshots/34-The%20Data%20that%20entered_1.jpg" alt="Advanced Title Search form filled in" /></td>
    <td width="50%"><img src="log/Screenshots/37-The%20Page%20After%20Click%20on%20the%20sorted%20by%20user%20ratings_1.jpg" alt="Action feature films 2010 to 2020 sorted by rating" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Scenario 3: the filled-in search form</sub></td>
    <td align="center"><sub>Scenario 3: results sorted by rating</sub></td>
  </tr>
</table>

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Test framework** | Robot Framework 6.0.2 |
| **Browser automation** | SeleniumLibrary, Google Chrome + ChromeDriver |
| **Robot libraries** | Collections, String, Screenshot (full-screen JPG captures) |
| **Runtime** | Python 3.10 (the recorded run, on Windows) |

## 📁 Project Structure

```text
IMDb-Automation-Robot
├── imdb.robot              # the suite: settings, variables, keywords, 3 test cases
├── log/
│   ├── report.html         # Robot Framework report of the recorded run
│   ├── log.html            # step-by-step log
│   ├── output.xml          # raw results
│   └── Screenshots/        # 11 screenshots taken during the run
└── Names.txt               # team names and IDs
```

## 🚀 Getting Started

**Prerequisites:** Python 3.8+, Google Chrome.

```bash
git clone https://github.com/KhaledAshrafH/IMDb-Automation-Robot.git
cd IMDb-Automation-Robot
pip install robotframework robotframework-seleniumlibrary
robot --outputdir log imdb.robot
```

Selenium 4 downloads a matching ChromeDriver on its own. Without `--outputdir log`, Robot writes the report into the current folder.

The test data is in the `*** Variables ***` section of `imdb.robot`:

| Variable | Default | Used in |
|---|---|---|
| `${imdbUrl}` | `https://www.imdb.com/` | all scenarios |
| `${selectedMovieName}` | `The Shawshank Redemption` | Scenario 1 |
| `${expectedNumOfMovies}` | `250` | Scenario 2 |
| `${minDate}` / `${maxDate}` | `2010` / `2020` | Scenario 3 |

> [!WARNING]
> - The locators are absolute XPaths and class names from **IMDb's pages as of May 2023** (for example `titleColumn` in the Top 250 table and `lister-item-year` in the search results). IMDb changes its markup often, so the suite will fail wherever a page has been redesigned since; update the locators in `imdb.robot` to the current markup. I could not re-run it for this README because the build machine has no access to imdb.com.
> - `Take Screenshot` comes from Robot's `Screenshot` library, which captures the **whole screen**, not just the browser. Run it on a visible desktop; SeleniumLibrary's `Capture Page Screenshot` would capture the page only.
> - About half of the run time (57 s of 1 min 50 s) is fixed `Sleep` calls. `Wait Until Page Contains Element` alone would make the suite faster.
> - Scenario 3 only checks the first page of results (50 titles).

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Samah Moustafa Hussien | [@SamahMoustafa](https://github.com/SamahMoustafa) |

## 🙏 Acknowledgments

Built with the open-source [Robot Framework](https://robotframework.org/) and [SeleniumLibrary](https://github.com/robotframework/SeleniumLibrary).

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
