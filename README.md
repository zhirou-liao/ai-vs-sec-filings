# Can you trust the number?

I tested how often an AI assistant gets company financial figures right, by checking 150 answers against SEC filings with Python and SQL.

| Round | Right | Said it did not know | Wrong |
|---|---|---|---|
| 10 large companies, allowed to say "NA" | 47 | 3 | 0 |
| 10 small companies, allowed to say "NA" | 22 | 28 | 0 |
| Same small companies, not allowed to say "NA" | 34 | 0 | 16 |

**Main finding:** all 16 errors came when the model was not allowed to say it did not know. Most of them were close enough to the real figure to look right.

**How it works:** `ai_vs_filings_v2.ipynb` pulls reported figures from the SEC's free data service, stores them in SQLite, and uses SQL to score each answer. I checked six of the reported figures by hand against the 10-Ks and found and fixed one error in my answer key.

**Limits:** one model (Claude Opus 5.6), one run, 50 questions per round. This is a small test, not a general accuracy rate.

Built with AI assistance for the code and for drafting the write-up.
