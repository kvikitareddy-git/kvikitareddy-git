<p align="center">
  <img src="./assets/profile.svg" width="100%" alt="K Vikita Reddy — Software Developer | Applied AI, Data analytics, Full-stack development" />
</p>

<p align="center">
  <a href="#projects">Projects</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/k-vikita-reddy/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://kvikitareddy-git.github.io/AskPDF/"><strong>Try AskPDF ↗</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/kvikitareddy-git?tab=repositories">Repositories</a>
</p>

I’m **K Vikita Reddy**, a software developer who studied Computer Science and IT at **KL University**. I build search tools in Python, analyze data with SQL and create web apps with React and Node.js.

I like giving people a way to check the results. In **AskPDF**, you can open the page behind an answer. In **RideStats**, you can change the hours of a bike support shift and see how many trips it covers.

## Featured project · [AskPDF](https://github.com/kvikitareddy-git/AskPDF)

**How long is the warranty for AX-401?** Try the sample question in the [live demo](https://kvikitareddy-git.github.io/AskPDF/). Click the citation to see **18 months** highlighted on page 1 of *Device Catalog.pdf*. Then try the same question with **MX-999**, a model that isn’t in the catalog.

I tested 50 questions across three sample PDFs. Vector search returned the correct answer and page for **45 of 50**. Adding keyword search, reranking and sentence scoring raised that to **50 of 50**. The trade-off was speed. The 95th percentile response time on my local benchmark rose from 1.8 ms to 119 ms.

[Compare the results](https://github.com/kvikitareddy-git/AskPDF#what-the-benchmark-showed) · [See the search code](https://github.com/kvikitareddy-git/AskPDF/blob/main/rag/search.py) · [Explore the API](https://github.com/kvikitareddy-git/AskPDF#api-examples)

## Projects

| Project | How it works | See the code |
| --- | --- | --- |
| [SentinelGuard](https://github.com/kvikitareddy-git/SentinelGuard) | I built a Python SOC lab that turns **402 simulated security events** into **13 incidents**. Analysts can review evidence, document decisions and escalate cases to L2. | [Detection rules](https://github.com/kvikitareddy-git/SentinelGuard/blob/main/sentinelguard/engine.py) |
| [JDScroll](https://github.com/kvikitareddy-git/JDScroll) | I built a Chrome and Edge extension that expands LinkedIn job descriptions and brings the original lines about experience, work mode and shifts to the top. | [Reader logic](https://github.com/kvikitareddy-git/JDScroll/blob/main/extension/reader.js) |
| [RideStats](https://github.com/kvikitareddy-git/RideStats) | I used 2011 bike rentals to choose shift times and tested them on 2012 data. Moving weekend and holiday shifts to noon would have covered **39,727 more rides** with the same hours. | [SQL analysis](https://github.com/kvikitareddy-git/RideStats/blob/main/sql/analysis.sql) |
| [TicketStats](https://github.com/kvikitareddy-git/TicketStats) | I cleaned **3,625 simulated support tickets**, compared missed deadlines by product and tracked weekly volume with a four-week moving average. | [SQL queries](https://github.com/kvikitareddy-git/TicketStats/blob/main/sql/support_metrics.sql) |
| [JobFit](https://github.com/kvikitareddy-git/JobFit) | The app compares a PDF résumé with a job description. It shows which keywords contributed to the score and lists up to five missing skills to review. | [Scoring logic](https://github.com/kvikitareddy-git/JobFit/blob/main/backend/server.js) |
| [TaskList](https://github.com/kvikitareddy-git/TaskList) | I connected a drag-and-drop React dashboard to an Express API. Each task is stored in MongoDB with the ID of the user who created it. | [Task routes](https://github.com/kvikitareddy-git/TaskList/blob/main/backend/routes/task.js) |

## Open source

- **[AutoXGBoost #634](https://github.com/esploro-group/autoxgb/pull/634) · Merged** — Fixed a report that showed a 0% improvement when a score rose from zero. It now shows the actual change, with tests for both performance and retraining summaries.
- **[Archy #2062](https://github.com/hslee16/Archy/pull/2062) · Merged** — Added command-line checks for empty module names and conflicting options to prevent unintended file changes.

<details>
<summary><strong>Explore my work by topic</strong></summary>

- **AI and search** · [PDF evaluation questions](https://github.com/kvikitareddy-git/AskPDF/blob/main/evaluation/questions.csv) · [Incident classification](https://github.com/kvikitareddy-git/TicketStats/blob/main/supportlab/diagnostics.py)
- **Data analytics** · [Bike demand findings](https://github.com/kvikitareddy-git/RideStats/blob/main/reports/brief.md) · [Support dashboard](https://github.com/kvikitareddy-git/TicketStats/blob/main/reports/analytics/dashboard.png)
- **Full-stack development** · [Résumé interface](https://github.com/kvikitareddy-git/JobFit/blob/main/frontend/my-app/src/App.js) · [Task dashboard](https://github.com/kvikitareddy-git/TaskList/blob/main/my-app/src/pages/Dashboard.js)

</details>
