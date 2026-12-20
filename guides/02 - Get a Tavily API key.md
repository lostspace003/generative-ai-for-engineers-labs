# Guide 02 - Get a Tavily API key

## Purpose

Lab 13 gives an agent a live web search tool. The search runs through Tavily, a search service built for AI applications. You need a Tavily API key only for Lab 13. Every other part of the course runs without it.

## The idea in plain words

A language model only knows what it saw during training. To answer a question about something new, it needs to look things up. Tavily takes a search question, searches the web, and returns clean text that a model can read. The agent in Lab 13 calls Tavily as a **tool**, which means a function the model can ask your code to run.

Tavily counts usage in **API credits**. The Tavily documentation states that the starter plan gives 1,000 API credits every month, with no credit card required. A basic search costs 1 credit and an advanced search costs 2 credits. Lab 13 makes only a handful of searches, so the monthly credits are plenty.

## Steps

1. **Sign up.** Go to app.tavily.com and create an account.
2. **Find your API key.** After sign-in, the Tavily dashboard shows your API key. A Tavily key starts with `tvly-`, for example `tvly-...your-key...`.
3. **Copy the key into your `.env` file.** Open the `.env` file in the GENAI-ENG Labs folder (Guide 05 explains it) and paste the key after `TAVILY_API_KEY=`. Do not add quotes or spaces.
4. **Check that the key is set.** Run the smoke test from Guide 05. It prints whether `TAVILY_API_KEY` is set, without printing the key itself.
5. **Use it in Lab 13.** Open the lab notebook with the course kernel selected. The packages the lab uses are installed from the course requirements file in Guide 04.

## What you should see

- The Tavily dashboard shows one API key and your remaining credits for the month.
- The smoke test prints `TAVILY_API_KEY: set`.
- In Lab 13, a search returns a short list of results, each with a title, a link and some text.

## Common mistakes

- **The key has a space or a quote around it.** Paste only the key itself after the equals sign.
- **The key is in the wrong file.** It belongs in `.env` in the GENAI-ENG Labs folder, not in `.env.example` and not in a notebook.
- **Credits used up.** Each search uses credits. If you run a search inside a loop by mistake, you can use many credits quickly. Check the dashboard if searches start failing.
- **Sharing the key.** Treat it like your OpenAI key. Never put it in a screenshot or a shared file.

---

### Checked against (checked 2026-12-10)

- https://docs.tavily.com/documentation/quickstart - checked 2026-12-10
- https://docs.tavily.com/documentation/api-credits - checked 2026-12-10
- https://app.tavily.com - opens the sign-in page, checked 2026-12-10. The dashboard needs a sign-in, so its exact layout is described in general terms.
