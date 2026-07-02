# Brief — PDF to Markdown converter (L1)

I want a small tool that converts PDF documents to clean Markdown.

- I upload a PDF, it converts it using an LLM's vision capability (the PDFs are often scans or
  have layouts that break normal text extraction), and shows me the Markdown.
- Each conversion gets a permanent link/id so I can fetch the result again later.
- This is for me and a handful of colleagues. Not thousands of users. I want it simple and
  fast to build — a quick tool that just works, not a platform.
- It should handle failures gracefully (bad PDF, LLM error) and tell me what went wrong.
- I don't want to lose results if it restarts.

That's it. Keep it as small as it can honestly be.
