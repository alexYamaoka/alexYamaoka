<a href="https://alexyamaoka.github.io/about_me/"><img src="assets/banner.jpg" width="100%" alt="Illustration of Alex at a desk with a sheltie, beside a window over rainy Tokyo. Opens the interactive portfolio site."></a>

# Hi, I'm Alex 👋

I'm a Software Engineer II in San Jose, CA. I work on fraud prevention and identity verification, mostly in Java and Spring Boot.

Outside work, I build things to learn how systems behave: how a backup proves it's good, how a pipeline recovers from a crash, and what breaks under load.

**[Visit site](https://alexyamaoka.github.io/about_me/)** · [About me](https://alexyamaoka.github.io/about_me/#about)

## Working on now

**Ledger Load Lab.** I'm building a small credit card service, plus a lab that overloads it and breaks parts of it on purpose. The question I want to answer: *when a system is overloaded or failing, does the money stay correct?*

The design is done and the build is next: FastAPI and Postgres for the service, k6 for the load tests, and Prometheus and Grafana to watch what happens. The code is private for now.

## Projects

### [Alice Calendar](https://github.com/alexYamaoka/photo-backup-sync-catalog)

<a href="https://github.com/alexYamaoka/photo-backup-sync-catalog"><img src="assets/alice-calendar.jpg" width="360" align="right" alt="Month view for August 2026: each day shows a cover photo of Alice and a photo count"></a>

**Photo backup, sync and catalog**

Looks after 4,200+ photos of my dog, Alice. It copies each photo from the camera card to two drives and checks every copy with SHA-256. It only calls a card safe to erase after a full check.

`Python` `FastAPI` `SQLite` `React` `TypeScript` `Swift`

[Read the write-up](https://github.com/alexYamaoka/photo-backup-sync-catalog) · [How I'd scale it to 10 million users](https://github.com/alexYamaoka/photo-backup-sync-catalog/blob/main/docs/scaling.md)

<br clear="both">

### [LogStream Pipeline](https://github.com/alexYamaoka/log_stream_pipeline)

<a href="https://github.com/alexYamaoka/log_stream_pipeline"><img src="assets/logstream.jpg" width="360" align="right" alt="Architecture diagram: Java producer to Apache Kafka to Python consumer to OpenSearch, with a dead-letter queue"></a>

**Kafka log pipeline**

A Java service publishes log events to Kafka, and a Python worker batches them into OpenSearch. If the worker crashes, it picks up from its last commit without losing messages. Bad messages go to a dead-letter queue.

`Java` `Spring Boot` `Kafka` `Python` `OpenSearch` `Docker`

[See the code](https://github.com/alexYamaoka/log_stream_pipeline)

<br clear="both">

### [Japan News Sentiment Pipeline](https://github.com/alexYamaoka/jp-news-user-sentiment-pipeline)

<a href="https://github.com/alexYamaoka/jp-news-user-sentiment-pipeline"><img src="assets/japan-news.jpg" width="360" align="right" alt="Pipeline diagram: Yahoo! Japan News scraper into MongoDB, NLP processing for sentiment, translation, summaries and topics, then a Streamlit dashboard"></a>

**NLP on 300,000+ reader comments**

Scrapes Yahoo! Japan News and finds how readers feel about each topic. A Japanese BERT model scores the comments. Other models translate, summarize and sort 700+ articles. All of them run locally.

`Python` `Hugging Face` `Ollama` `MongoDB` `Streamlit`

[Read the write-up](https://github.com/alexYamaoka/jp-news-user-sentiment-pipeline)

<br clear="both">

## What I work with

- **Languages:** Java, Python, JavaScript, SQL
- **Backend:** Spring Boot, FastAPI
- **Data:** PostgreSQL, Oracle, DB2, MongoDB, SQLite, Kafka, OpenSearch
- **Cloud and operations:** AWS, Kubernetes (EKS), Istio, Docker, Jenkins, Dynatrace, Splunk
