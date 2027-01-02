# 10 AI terms, explained in plain words

*Free guide from @usgradsolutions, for the Reel "10 AI terms". Made with AI and checked against the sources at the end on January 2, 2027.*

You've probably seen all ten of these happen. For each one, you get what it means, what really happened, an answer you can practice for an interview, and the mistake people make.

The interview answers are examples. Say them in your own words, and add something you've built or tried.

## 1. Hallucination

**What it means:** The AI says something false as if it were true.

**In the Reel:** A hallucination is when ChatGPT makes up an answer and sounds sure.

**How it works:** A chatbot writes by predicting what is likely to come next. It doesn't check each fact first. When it doesn't know, it may guess, partly because many AI tests reward a lucky guess more than "I don't know".

**In an interview:** "A hallucination is a confident answer that's false. It happens because the model predicts likely text and doesn't check facts by itself. I reduce it by giving the model trusted sources, letting it say 'I don't know', and testing its answers."

**Common mistake:** Trusting an answer because it sounds sure. Check anything that matters.

## 2. Context window

**What it means:** Everything the AI can look at while it writes, including its own answer.

**In the Reel:** A context window is why it forgets what you told it earlier.

**How it works:** Think of a small desk. Your messages, your files and the AI's replies all sit on it. When the desk is full, some apps drop or summarize the oldest part, and others stop. Answers can also get less accurate as the desk fills up.

**In an interview:** "The context window is the model's working memory, and it's measured in tokens. Bigger isn't always better, because accuracy can drop as it fills. So I send only what the task needs, and I summarize long chats."

**Common mistake:** Mixing it up with training. Training is what the AI learned before you met it. The context window is what's in front of it now.

## 3. Tokens

**What it means:** The small pieces of text that an AI reads and writes. A piece can be a word or part of a word.

**In the Reel:** Tokens are why it couldn't count the r's in strawberry.

**How it works:** The AI gets a word as one or more chunks, not as single letters, so counting letters is hard for it. In English, 100 tokens is about 75 words. Every model also has a limit on how many tokens it can handle at once.

**In an interview:** "Tokens are the pieces of text a model reads and writes. Limits and prices are usually counted in tokens, so I measure them and don't guess from the word count. The number also changes with the language."

**Common mistake:** Counting words. One word can be several tokens, and Spanish text, for example, uses more tokens per character than English.

## 4. Embeddings

**What it means:** Lists of numbers that stand for the meaning of a text, so a computer can compare meanings.

**In the Reel:** Embeddings help it find Titanic when you search for "the sinking ship movie".

**How it works:** Texts with similar meanings get numbers that sit close together. So a search for "the sinking ship movie" can find your notes about Titanic, even if they never use those words. In a plain chat with no search, the AI may know Titanic just from its training.

**In an interview:** "An embedding turns text into a list of numbers that captures its meaning. I compare those numbers to find related text, even when the words are different. It's useful for search, recommendations and grouping similar items."

**Common mistake:** Thinking that a close match is a correct one. Related text can still be wrong or out of date.

## 5. RAG (retrieval-augmented generation)

**What it means:** The AI finds the right text first, then uses it to write the answer.

**In the Reel:** RAG makes it read your lease before it answers.

**How it works:** It takes three steps. Find the parts of your documents that fit the question. Add them to the question. Write the answer from them. If a file is short, the app may simply read all of it. RAG helps most when there's too much to read at once.

**In an interview:** "RAG finds relevant text in trusted sources and gives it to the model before it answers. It lets the model use private or recent information without training it again. I test the search and the answer separately, because either one can fail."

**Common mistake:** Saying that RAG ends hallucinations. It reduces them. In a 2024 Stanford study, legal research tools built on RAG still hallucinated on about 1 in 6 questions or more.

## 6. Tool calling

**What it means:** The AI asks another program to do something, like checking the weather. It's also called function calling.

**In the Reel:** Tool calling lets it check the real weather and not guess.

**How it works:** The AI doesn't check the weather itself. It writes a request, like "get the weather in Paris". The software around it runs that request and sends back the result. Then the AI uses the result to answer you.

**In an interview:** "With tool calling, the model picks a tool and fills in the details, but my code runs it. So I can check the request, limit what it touches, and ask a person to approve anything risky."

**Common mistake:** Thinking that the model runs the tool. Your software does, so that's where the safety checks go.

## 7. MCP (Model Context Protocol)

**What it means:** An open standard for connecting AI apps to tools and data.

**In the Reel:** MCP is the one plug for your calendar, email and files.

**How it works:** It's one *kind* of plug, like USB-C. Your calendar, email and files each get their own connection, but they all use the same shape. The program on the other end is called an MCP server. Connect only services you trust, because a connected AI may read your data or act for you.

**In an interview:** "MCP is an open protocol that gives AI apps a standard way to reach tools and data. You build an MCP server once, and apps that support MCP can use it. It standardizes the connection, but you still have to handle permissions and security."

**Common mistake:** Mixing it up with tool calling. Tool calling is the AI asking for a tool. MCP is a standard way to plug tools in.

## 8. Agent

**What it means:** An AI that chooses its own next step and uses tools until the job is done.

**In the Reel:** An agent plans your whole trip while you do something else.

**How it works:** It works in a loop: choose a step, use a tool, look at the result, repeat. It still needs limits. Good agents stop after a set number of steps and check with you before anything serious, like paying.

**In an interview:** "An agent is a model that uses tools in a loop and decides its own next step. I use one when I can't plan the steps in advance. If the steps are fixed, a simple workflow is usually cheaper and easier to predict."

**Common mistake:** Calling every chatbot an agent. If it follows fixed steps, it's a workflow.

## 9. Guardrails

**What it means:** Checks that limit what an AI system accepts, says or does.

**In the Reel:** Guardrails are why it won't give you your ex's password.

**How it works:** There are two layers. First, AI companies teach their models to refuse some requests, like private details about people. Second, developers add checks around the model: on your message, on the answer, and on the tools it uses. (It also doesn't know your ex's password.)

**In an interview:** "Guardrails are checks on the input, the output and the tools. For example, I'd remove private data from an answer and have a person approve a refund. I use several layers, because any single check can miss something."

**Common mistake:** Relying on one line in the prompt, like "never do this". People can trick a model into ignoring it, so put the important limits in code.

## 10. Evals

**What it means:** Tests that measure how well an AI does a job. Short for evaluations.

**In the Reel:** Evals are the exam it had to pass before you ever used it.

**How it works:** Collect real examples, decide what a good answer looks like, then score the AI on them. The scorer can be code, a person or another AI. The exam doesn't end at launch. Good teams test again after every change.

**In an interview:** "An eval is a test you can repeat to measure AI quality. The same question can get different answers, so I collect real cases, define what good means, and score every change. If the score drops, I don't release it."

**Common mistake:** Judging by a few good chats. "It seems to work" isn't a test.

## Test yourself

Answer out loud before you look below.

1. An AI invents a book title and sounds sure. What is that called?
2. Why can a long chat lose your first message?
3. Is one token always one word?
4. You search for "cheap flights" and find "low-cost airfare". What makes that possible?
5. In RAG, what comes first: finding or writing?
6. In tool calling, who runs the tool?
7. Is MCP an AI model?
8. What does an agent do that a fixed workflow doesn't?
9. Name two places to put a guardrail.
10. Why isn't one good answer enough to trust an AI system?

**Answers**

1. A hallucination.
2. The context window is full, so the app may drop or summarize the oldest part.
3. No. A word can be one token or several.
4. Embeddings. The words are different, but the meanings are close.
5. Finding. Then the AI writes from what it found.
6. The software around the model.
7. No. It's a standard for connecting AI apps to tools and data.
8. It chooses its own next step.
9. Any two of these: the input, the output, the tools.
10. The next answer to the same question can be different. You need evals.

## Keep going

Follow **@usgradsolutions** for the series: one Reel for each term.

*The Reel uses ChatGPT as the example because most people know it. The same ideas apply to other AI assistants. We aren't connected with any company named here, and this guide can't promise a job.*

## Sources

Read for this guide on January 2, 2027.

1. **Hallucination:** OpenAI, "Why language models hallucinate": https://openai.com/index/why-language-models-hallucinate/
2. **Context window:** Claude Platform Docs, "Context windows": https://platform.claude.com/docs/en/build-with-claude/context-windows
3. **Tokens:** OpenAI Help Center, "What are tokens and how to count them?": https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them
   TechCrunch, "Why AI can't spell 'strawberry'", August 27, 2024: https://techcrunch.com/2024/08/27/why-ai-cant-spell-strawberry
4. **Embeddings:** OpenAI, "Vector embeddings": https://developers.openai.com/api/docs/guides/embeddings
   OpenAI, "Retrieval": https://developers.openai.com/api/docs/guides/retrieval
5. **RAG:** Lewis et al., "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks", 2020: https://arxiv.org/abs/2005.11401
   Stanford HAI, "AI on Trial: Legal Models Hallucinate in 1 out of 6 (or More) Benchmarking Queries", 2024: https://hai.stanford.edu/news/ai-trial-legal-models-hallucinate-1-out-6-or-more-benchmarking-queries
6. **Tool calling:** OpenAI, "Function calling": https://developers.openai.com/api/docs/guides/function-calling
7. **MCP:** Model Context Protocol, "What is the Model Context Protocol (MCP)?": https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro
8. **Agent:** Anthropic, "Building effective agents": https://www.anthropic.com/engineering/building-effective-agents
   OpenAI, "Introducing ChatGPT agent": https://openai.com/index/introducing-chatgpt-agent/
9. **Guardrails:** OpenAI, "Guardrails and human review": https://developers.openai.com/api/docs/guides/agents/guardrails-approvals
   OpenAI, "Model Spec", October 27, 2025: https://model-spec.openai.com/2025-10-27
   OWASP, "LLM01:2025 Prompt Injection": https://genai.owasp.org/llmrisk/llm01-prompt-injection/
10. **Evals:** OpenAI, "Evaluation best practices": https://developers.openai.com/api/docs/guides/evaluation-best-practices
