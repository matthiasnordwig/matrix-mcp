# Privacy Policy — Matrix MCP

Last updated: 2026-11-21

This policy covers the **Matrix (standalone)** extension and its program `matrix-mcp-stdio`, and the
**Matrix** extension that connects Claude to the Matrix app on the same computer. Developer: Matthias
Nordwig. Contact: the issues of <https://github.com/matthiasnordwig/matrix-mcp/issues>.

## In short

Everything happens on your computer. The developer receives nothing: no documents, no search queries, no
usage data, no crash reports. There is no telemetry and no update check. Your documents leave your
computer only in the ways listed under "Sharing" below, and each of them is something you chose or approved.

## What is collected

Nothing is collected by the developer. The program itself reads only files inside the folders you share
with it: the folder Claude Code was started in, folders from the plugin setting "folders", and folders you
allowed when the program asked. It never deletes or changes your files.

## How the data is used

- The program reads the shared files, splits them into passages and builds a local search index
  (text, vectors, and for PDFs the pictures of graphics pages) so that Claude can search them and
  quote them with the source.
- Claude (or another MCP client) asks the program for passages, documents and tables; the program answers
  from the local index.

## Storage

- The index, the settings, the list of folders you allowed (`allowed_folders.json`) and downloaded models
  are stored only on your computer, in the program's data
  folder: `~/Library/Application Support/Matrix MCP` on macOS, `%APPDATA%\Matrix MCP` on Windows,
  `$XDG_DATA_HOME/matrix-mcp` (else `~/.local/share/matrix-mcp`) on Linux.
  The folder is separate from the Matrix app's library.
- If you configure an embedding endpoint with an API key, the key stays on your computer, encrypted in the
  local database with a key file in the same folder, and is sent only to the endpoint you configured. A key
  entered in the plugin's settings in Claude Code is also kept by Claude Code in the system keychain.
- Diagnostic log lines go to the log of the application that started the program (on your computer). They
  contain tool names, counts and durations; long texts appear only as their length.

## Sharing

1. **Search model download (Hugging Face).** The first time search is needed, the program asks for your
   consent and then downloads the search model (EmbeddingGemma 2, about 1.2 GB; a 0.2 GB text-only variant
   exists) from huggingface.co. The same applies to the optional re-ranking model (bge-reranker-v2-m3, about
   0.6 GB, Apache-2.0; on a Mac or a PC with a graphics card the GGUF file for the graphics unit), which puts the best passages first and is offered once. The download is a plain file download; no document content, account or token
   is sent. Hugging Face sees the request and your IP address and handles it under its own privacy policy.
   The tools that look for other search models (`search_embedding_models` and the model-search tools) also
   contact huggingface.co, with the search words only, and download nothing. A download happens only
   after you agreed.
2. **Text recognition models (Hugging Face).** The first time a scanned page or a picture is read on
   Windows or Linux, the program downloads three text recognition files (PaddleOCR, about 12.6 MB in total,
   license Apache-2.0) from huggingface.co into its data folder, once, without a separate question; scans
   cannot be read without them. A page set in vertical lines (Chinese, Japanese, Korean) also loads the
   recognition files for those scripts the first time (about 17 MB and 14 MB). On macOS the system's own
   text recognition reads; only a page it leaves (almost) empty although it holds text, such as vertical
   Chinese or Japanese, is read by PaddleOCR, with the same downloads. As with the search model, these are
   plain file downloads: no document content, account or token is sent, and Hugging Face sees the request
   and your IP address. In a closed network the files can be copied into the `models/ocr` folder of the data
   folder instead.
3. **Optional embedding endpoint.** If you set the search model to `endpoint:…`, the text of your documents
   (and of your search queries) is sent to that service to compute vectors, and its provider's privacy policy
   applies. Without that setting nothing is sent to any embedding service.
4. **Optional language-model endpoints.** If you register a language-model endpoint with an API key, passages
   are sent to that provider when you use the features that call it. By default no such endpoint is used.
5. **Your AI client and its model.** Whatever Claude (or another client) asks the program for — search
   results, passages, table rows — is returned to that client and is processed by its model,
   under the privacy terms of the client's provider (for Claude: Anthropic's). This includes the
   language-model tasks of the built-in bridge (`llm_tasks` / `llm_answer`): to build tables, the program hands passages of your documents to the client as tasks, and the client's model
   answers them. The program starts no model and no other program itself and sends these passages nowhere else.
6. **Program download (npm).** In Claude Code, the plugin starts the program with `npx`, which fetches the
   npm packages `@matthiasnordwig/matrix-mcp` and the one for your system (for example
   `@matthiasnordwig/matrix-mcp-win32-x64`) from
   registry.npmjs.org once per version and keeps them in npm's cache. No document content is sent; npm sees
   the request and your IP address and handles it under its own privacy policy.
7. **Matrix app extension.** The "Matrix" extension only talks to the Matrix app on `127.0.0.1` (your own
   computer); the app's own policy applies to what the app does.

No other data leaves your computer. There are no third-party analytics, advertising or tracking services.

## Your approval of the download

The consent to the model download is the approval of the tool call `setup_embedding_model` (or, in
clients that offer it, an answer to a question dialog). It only counts if you decide on each call. In Claude
Code, do **not** put `setup_embedding_model` — or all tools of this server — on the always-allowed list and
do not run the server in a mode that approves tool calls automatically: that approves the download in
advance, and the tool can then also fetch a different model from Hugging Face without asking you.

## Retention and deletion

Data stays until you remove it. Uninstalling the extension does not delete the data folder; delete the
folder named above (or only its `models` subfolder, or the index file `matrix.db`) to remove the index and
the downloaded models. Removing a shared folder from the settings stops the program from reading it; it
does not delete what was already indexed. Documents are never uploaded for storage, so there is nothing to
delete at the developer.

## Changes and contact

Changes to this policy are published in this file with a new date. Questions, requests and reports:
<https://github.com/matthiasnordwig/matrix-mcp/issues>. Please do not post confidential documents or
personal data in an issue.
