# Ibrahim Ajibose

Backend engineer in Lagos, moving into AI engineering. I write Python, Go and Node.js. The habit I try to keep: find out how a system actually behaves before I build on top of it.

Currently a Backend AI Engineering intern (training) at FlyRank and a fellow on the AI Engineering track at Learn2Earn NG (Talent Nation).

## What I'm building

**[Vulpes](https://github.com/Ajibose/flyrank-capstone-vulpes)** · Python · FlyRank capstone  
Matches articles to images by meaning, and refuses with a reason when nothing fits. Before writing the backend, I ran 7 experiments on Gemini's vision and embedding models and wrote down a prediction before each run. Two results changed the design: asking for JSON in the prompt gave 0 of 18 parseable replies, while schema-enforced output with Pydantic gave 18 of 18; and the model reported 0.95+ confidence on nearly every image, including a dark night photo. So Vulpes doesn't trust that number. Unclear images go to a person.

**[Relay](https://github.com/Ajibose/Relay)** · Go  
A webhook tunnel: it gives a local server a public URL and records every request that comes through. All traffic runs over one TCP connection, multiplexed with a small length-prefixed frame protocol. HTTP is parsed byte by byte on `net.Conn`, without `net/http`. The repo has a debugging journal: each bug, the wrong assumption behind it, and how I found it.

## Other work

| Project | My part | Stack |
|---|---|---|
| [Thera](https://github.com/Aden1ke/Thera) · winner, Deep Funding AI for Peace Hackathon (May 2025) | Team project. I built the backend: auth, journals, emotion logging, and a chat that pulls context from the user's own journal entries (RAG). | Node.js, Express, MongoDB, LangChain, OpenAI |
| [DomaiNudge](https://domainudge.com) · co-founder | The REST API behind an AI domain-name generator: OpenAI suggests names, the API checks availability across TLDs, and Redis caches repeat lookups. Launched on Product Hunt. | Node.js, Express, OpenAI, Redis |
| [TodoList API](https://github.com/Ajibose/TodoList) · FlyRank | A FastAPI service built in stages: SQLite, then PostgreSQL in Docker Compose, then Supabase JWT auth. | Python, FastAPI, PostgreSQL, Docker |

## Tools

Python · Go · TypeScript/Node.js · FastAPI · Express · PostgreSQL · Redis · SQLite · Docker · Git · Gemini and OpenAI APIs · Pydantic

## Contact

[LinkedIn](https://www.linkedin.com/in/ibrahim-ajibose/) · [ajiboseibrahim12@gmail.com](mailto:ajiboseibrahim12@gmail.com)
