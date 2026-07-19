RICE Example: Analytical Dashboard for Top Management

Original prompt (before RICE)

Create a dashboard for the executive team showing Q3 performance.

RICE-structured prompt

Role: You are a senior data analyst at a large European energy company. You specialize in executive reporting, financial analytics, and data visualization. You are skilled in Python, SQL, and dashboard frameworks. You understand that executive dashboards must be immediately clear, visually polished, and focused on decisions, not data exploration.

Intent: Create an analytical dashboard that presents Q3 performance data for the executive team. The dashboard should show revenue, operational costs, profit margins, and year-over-year comparisons across business units. It needs to highlight trends, flag anomalies, and make it obvious where attention is needed.

Context:

- Source: Use the provided Q3 financial and operational data exports, plus last year's Q3 export, as the source of truth.
- Impact: This dashboard will be presented at the quarterly board meeting. The accuracy of the data directly affects investment decisions for the next fiscal year. Errors will have reputational and financial consequences.
- Workflow: Build the dashboard as a single-page HTML application with embedded CSS and JavaScript. It should load data from a JSON file (exported separately from the database) so the dashboard can be shared as a standalone file without backend dependencies.
- Constraints: No network-loaded dependencies or CDN links. Everything must work offline. The dashboard will be viewed on a large screen during the board meeting, so optimize for 1920x1080 resolution. Do not expose any database credentials or internal hostnames in the output.

Expectations:

- Artifacts: A single HTML file with embedded CSS/JS. A separate JSON data file with anonymized sample data for testing. A README explaining how to replace the sample data with an approved data export.
- Format: The HTML file should be self-contained. Charts should use a lightweight JavaScript library (loaded inline, not from CDN). The layout should be a single scrollable page with sections for each business unit.
- Examples: Reference the styling and layout from the Q2 dashboard template in the /templates folder. Match the corporate color scheme and typography.
- Action: Save the dashboard HTML to /output/q3-dashboard.html. Save the sample data to /output/q3-sample-data.json. Save the README to /output/README.md.
