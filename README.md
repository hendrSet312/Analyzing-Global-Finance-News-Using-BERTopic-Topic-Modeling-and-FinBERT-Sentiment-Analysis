# Analyzing-Global-Finance-News-Using-BERTopic-Topic-Modeling-and-FinBERT-Sentiment-Analysis

## Introduction 
This research comes from real issues in the business world. It was difficult to manage and explore big data for improving business models and services. Topic modeling and sentiment analysis are approaches that allow the extraction of underlying themes and sentiments from large news data. This study focuses on analyzing global finance and business news from BBC and The New York Times news, published on January 1st, 2023, to September 1st, 2024, using advanced topic modeling, specifically BERTopic model and FinBERT sentiment analysis model.

## Objective 
- To discover topics and sentiments in the Western financial news (BBC & Ny Times) with text mining method including BERTopic and FinBERT
- Obtain insights or patterns from news articles including BBC and The New York Times to enhance decision-making and policies in the global financial state

## Methodology 
### Data Collection 
The dataset consists of 3,581 news data from BBC and New york times with business and finance categories. The columns of datasets are title, description, category, source, publication date, and combined text (title + description).

### Data Preprocessing 
- Data cleaning : Removing null and duplicates data
- Text normalization : Lowercase character and reducing contractions (ex : “don’t” to “do not”)
- Noise removal : Removing number, special character and multiple space
- Remove Stopwords 
- Lemmatisation : convert word to original form (ex : “working” to “work”)

### Exploratory Data Analysis
#### Topic Modelling 

- Umass Score : -0.21
- Coherence value : 0.7

- Topics : 

|     Topic    |     Description                                            |     Key words                                                                            |     News Frequency    |
|--------------|------------------------------------------------------------|------------------------------------------------------------------------------------------|-----------------------|
|     0        |     Financial dynamics                                     |     Bank, rate, price, rise, inflation,   interest, year, cost, high,                    |     1365              |
|     1        |     Business and technology   in China                     |     Company, new, china,   year, tech, make, electric, car, world                        |     1076              |
|     2        |     Social media and   corporate news                      |     News, fox, medium,   company, twitter, executive, musk, network, former              |     554               |
|     3        |     Labor strike and union   movement                      |     Strike, train, union,   rail, driver, worker, action, walkout, member, walk          |     213               |
|     4        |     Airline industry   disturbance                         |     Airline, flight, boeing,   cancel, airport, air, southwest, plane, travel            |     122               |
|     5        |     Post Office Horizon   scandal                          |     Office, post, scandal,   horizon, work, postmaster, victim, bos, sub                 |     136               |

#### Sentiment Analysis
- Sentiments are labelled automatically by FinBERT model and manually verified 
#### Results :
- neutral 
    - Proportion / frequency : 67.10%  (2324 news)
- negative : 28.5%  (988 news) 
    - Proportion / frequency : 28.5%  (988 news)
    - Most frequent words : inflation, strike, face, cut, and job
    - Interpretation : negative news talks about economic problems and labor issues
    
- positive : 4.4% (154 news) 
    - Proportion / frequency :  4.4%  (154 news)
    - Most frequent words : financial growth, deals, investments, and sales
    - Interpretation : positive news  talks about the financial growth, deals, investments, and sales


