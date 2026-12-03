# Cedrick Lunven

- Team Lead for the Data API of Astra DB at DataStax, an IBM company
- Co-founder and CTO of [Good Bards](https://goodbards.com), the agentic AI marketing OS
- Creator of [FF4j](https://github.com/ff4j/ff4j), feature flags for Java

## What I work on

### Astra DB Data API (DataStax, an IBM company)

I lead the team behind the Data API, the developer interface of Astra DB:

- Vector search over documents and tables
- Server-side embeddings (vectorize), so applications send text and not vectors
- Reranking and hybrid search
- Client libraries, with a long history on the Java side ([Java client reference](https://docs.datastax.com/en/astra-db-serverless/api-reference/dataapiclient-java.html))

Before that I spent several years in developer relations: workshops, conference talks and sample applications on Apache Cassandra and Astra.

### Good Bards

Good Bards gives marketing teams AI agents that know their brand and remember their business.

<img src="assets/goodbards-big-picture.png" alt="Good Bards loop: collect, analyze, decide, act around your brand. Agents run the loop, you stay in control." width="600" />

The code is closed source. This is what runs behind it:

- **Backend**: Java 25 and Quarkus on Google Cloud Run, PostgreSQL with pgvector, Apache Camel
- **AI**: LangChain4j agents on Gemini (Vertex AI), retrieval over each customer's own content, and an MCP server that connects the platform to other AI tools
- **Frontend**: Next.js 15, React, Tailwind, 13 interface languages
- **Product**: multi-tenant workspaces, campaigns, email, social media, marketing automation, customer data platform, events, chatbot

## Open source

- [FF4j](https://github.com/ff4j/ff4j): creator and maintainer, 1,450+ stars
- [LangChain4j](https://github.com/langchain4j/langchain4j): contributor (Cassandra and Astra DB integrations)
- DataStax: Astra DB Java client, Astra SDK for Java, Astra CLI

## Contact

[LinkedIn](https://www.linkedin.com/in/clunven/) · [goodbards.com](https://goodbards.com) · [ff4j.org](https://ff4j.org)
