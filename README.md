# Strategic and Competitive Intelligence

A competitive intelligence study of how generative AI is discussed in the coding world, built from Twitter, Reddit, Dev.to and Stack Overflow data. Python notebooks collect and filter the data, and an R Shiny dashboard ("techAnalytics") presents the findings.

## Overview

Project for the Strategic and Competitive Intelligence course of the MSc in Data Science and Business Informatics, University of Pisa.

The analysis is built around six research questions:

1. What organizations are mentioned most often in the generative AI for coding public discourse?
2. What innovative approaches or methodologies are emerging in the field of coding?
3. Which programming languages were used before and after ChatGPT?
4. How are discussions about coding influenced by trends in remote work, digital nomadism and gig economy employment, from the point of view of coding professionals?
5. How do online conversations about competitive intelligence tools and software solutions compare in terms of user satisfaction, functionality and ease of integration?
6. What are the ethical implications of using generative AI-driven competitive intelligence tools to gather and analyze data from competitor websites and social media profiles?

Approach:

- **Twitter:** a ChatGPT tweets dataset of about 3.8 million rows, filtered with pandas and regex against 100+ coding-related keywords. Company names were extracted with NLTK, counted, filtered by frequency thresholds and then reviewed by hand with an interactive script. The full dataset is gitignored and not included in the repo; to rerun the notebooks, place it at `data/ChatGPT_Tweets_Dataset_Full.csv`.
- **Reddit:** posts and top comments collected with PRAW from programming and technology subreddits.
- **Dev.to:** articles collected through the Dev.to API by tag and query, then processed with spaCy.
- **Stack Overflow:** technology figures scraped from the 2022 and 2023 Developer Survey result pages.

The notebooks export cleaned CSV files, which the Shiny dashboard reads from `dashboard/Rstudio shiny/data/`.

Status: completed, not maintained. The dashboard does not start as committed: `app.R` calls `shinyApp(ui = ui, server = server)`, but `ui.R` and `server.R` never assign `ui` or `server`.

## Features

- **techAnalytics dashboard** (`dashboard/Rstudio shiny/`): one sidebar section per research question (Organizations, Innovations, Languages, Future of work, Tools, Ethics), each with an Insights page and, for the first four, a Data page. Charts include word clouds, treemaps, bar and pie charts built with plotly, ggplot2, wordcloud2 and treemap.
- **Stack Overflow scraper** (`stackoverflow-scraper/`): an R tool that builds a Stack Overflow search query (tags, excluded tags, user, minimum score, answers and views, code, closed and duplicate filters), collects question links across result pages, pauses for manual captcha solving, and extracts each question with its answers and comments into R6 objects. `main.r` writes a summary table to `questions.csv` and the full text to `questions.yaml`; question links are saved as JSON.

## Tech Stack

Python (pandas, NLTK, spaCy, PRAW, Requests, Beautiful Soup, Jupyter), R (Shiny, shinydashboard, shinyWidgets, plotly, ggplot2, wordcloud2, treemap, dplyr; rvest and R6 for the scraper).

## Project Structure

The `question N` folders follow the dashboard's internal numbering, which differs from the order of the research questions above.

| Path | Contents |
|---|---|
| `data/` | Every intermediate and output file of the notebooks, in the same `question N/...` folders as `data gathering/`. The notebooks read and write here with relative paths, so run them from their own folder. |
| `data gathering/question 1/` | Organizations: company extraction from tweets (`twitter/`, numbered notebooks 1 to 7), Reddit posts (`reddit/`), and the merge and normalization of both (`merging/`) |
| `data gathering/question 2/` | Future of work: Dev.to and Twitter data on remote work, digital nomadism and the gig economy |
| `data gathering/question 3/` | Innovations: discovery notebooks for Dev.to, Reddit and Twitter |
| `data gathering/question 4/` | Languages: Dev.to and Stack Overflow Developer Survey data for 2022 and 2023 |
| `questions/` | Tweet filtering by coding keywords and team notes |
| `dashboard/Rstudio shiny/` | Shiny app (`app.R`, `ui.R`, `server.R`) and its CSV data |
| `stackoverflow-scraper/` | R Stack Overflow scraper (entry point `main.r`) |

## Results

- About 1.47 million of the 3.8 million tweets were kept as coding-relevant after filtering.
- **Organizations:** the most mentioned organizations are mostly large tech companies, with little difference between Twitter and Reddit. Some less expected names, such as NVIDIA, also appear.
- **Innovations:** Twitter discussions center on AI (ChatGPT) along with web3, IoT, AR and the metaverse; Reddit focuses more on specific companies and on AI and cybersecurity; Dev.to is more developer-centric, with terms such as LLM, JMX and Node.js.
- **Languages:** mentions of programming languages changed little between 2022 and 2023, before and after the release of ChatGPT. The analysis covers only those two years.
- **Future of work:** opinions on remote work in Dev.to articles are mostly positive; on Twitter they are mostly neutral or positive.
- **Tools:** in online reviews, users are most satisfied with Similarweb and Semrush.
- **Ethics:** none of the 22 competitive intelligence tools found used generative AI, so a quantitative answer was not possible. The ethical issues identified are mostly those of web scraping: illegal access and use of data, breach of contract, copyright, trespass to chattels and trade secrets.

## Authors

- Alessandro Carella

## License

[MIT](LICENSE)
