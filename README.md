## Hi, I'm Tanmeet

I'm a Computer Science student at the University of Illinois Chicago concentrating in
Software Engineering, graduating in May 2028.

Last year I worked as an NLP Research Intern at UIC on a small research team, building
a pipeline to generate counter-speech responses using large language models. We explored
a series of open-weight models, including some smaller ones (such as GPT-2) that produced a lot of
hallucinations and poor response quality. We tested different generation settings and
prompting techniques like few-shot prompting, evaluated the responses on a series of
metrics, and analyzed the results to find trends in AI-generated language. It was my 
first real taste of applied AI and it got me even more interested in how software can 
be used to tackle real-world problems.

Outside of class I spend most of my time working on projects and learning new
technologies. Lately that has been full-stack web development, and the projects I
enjoy most are the ones built around real data and real problems, since those are the
ones I learn the most from.

## Projects

**[MedProof](https://github.com/TanmeetSaini/MedProof)**

A retrieval-augmented generation (RAG) application that checks drug claims against FDA labels and provides verdicts with verified citations. Uses vector embeddings to retrieve relevant label text, validates generated citations against the original source, and includes hybrid search for exploring drug labels. Evaluated on 150 claims, including real-world claims. Built with FastAPI, PostgreSQL (pgvector), Next.js and TypeScript.

**[TradeWise](https://github.com/TanmeetSaini/TradeWise)** 

A crypto strategy backtester and paper trading application. Strategies are represented
as trees of indicator rules and evaluated over historical price data by a C++
backtesting engine. The application models trading fees and slippage, compares every
strategy against buy-and-hold, and includes paper trading with live market data.

**[Counter-Speech Generation](https://github.com/TanmeetSaini/Counter-Speech-Generation)**  

Research project exploring counter-speech generation with locally hosted language models.
This repo holds my main contribution, the pipeline that compares prompting techniques, 
evaluates outputs using multiple metrics, and fine-tunes models with LoRA to reduce refusals
and improve response quality.
