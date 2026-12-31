Not ready to merge yet. The set-up is good: the questions, the settings and the separate environment are as I asked. But no answer is scored yet, and the text in the two indexes has to change first. Please do items 1 to 4 before the scoring.

### Now

1. Put both Confluence pages in completely. Now `prepare_corpus.py` takes only the passages that answer the ten questions, for example the four fraud rows and the one quality rule. I estimate about 6 chunks, so with k 8 the vector search gets the whole text for every question, and we cannot see which search finds the right passage.
   - Make one text file for each page, in the words and the order of the page. Cut out only URLs, code, and names of people and servers. Attribute and column names on the pages can stay.
   - Add no lines of your own, such as "Savings source system", and call the two status tables what the page calls them. My note of 29 December about these tables was only for the scoring. Questions 1 to 4 test if the search finds that link itself.
2. Add the other documents that the main page links to, for example the runbooks, the architecture design, the committee presentation and the review checklist. A search test also needs text without the answers.
   - What I left out on 29 December stays out. If you cannot open a document, go on without it and give the reason in `source-inventory.yaml`, as you did for the data mapping document.
   - Then count the chunks. With fewer than 30, set k to 4 and max_context_tokens to 1400 for both searches.
3. Build the plain vector index without the graph steps. Now both indexes run the full GraphRAG build (35 and 41 chat calls), so we cannot compare the cost. My last comment did not say how to avoid this. Set these two entries in the settings of the basic index only. It then needs no chat calls, apart from the connection tests at the start.
   - `"workflows": ["load_input_documents", "create_base_text_units", "create_final_documents", "generate_text_embeddings"]`
   - `"embed_text": {"embedding_model_id": "trial_embedding", "names": ["text_unit_text"]}`
4. Run prompt-tune, both builds and the ten questions with both searches again. Then score the answers yourself with the table in my comment of 29 December.

### Still open from 29 December

5. Refresh test, in a copy of each index folder: change one sentence on one page and keep the file name. Run `graphrag update` and note if it sees the change. Then run `graphrag index` again in that folder, so with its cache, and record the time and the model calls.
6. The one-page result and decision record 0017: for both searches the scores, the right passages found, build time, model calls and refresh; the number of chunks; each setting that is not the GraphRAG default and why, for example use_lcc false and community level 0; your recommendation and its limits.
7. The banner on your page: nothing in it is approved yet.

### Before the merge

8. Delete `build/test-reports/results.xml`. It is a generated file with a server name in it.
9. Keep the trial code, its tests and the plan on a separate branch, and name that branch in the result. Main needs only your page, the one-page result and record 0017. Please add no more code or tests than these items need.
