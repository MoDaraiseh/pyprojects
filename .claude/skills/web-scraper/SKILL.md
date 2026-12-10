---
name: web-scraper
description: Change web_scraper/scrape_books.py (parsing, fields, pagination, retries, output) and its offline tests, keeping it polite to books.toscrape.com. Use when the scraper breaks, the site's markup changes, or a new field or option is needed.
---

# Change the scraper

The scraper walks the books.toscrape.com catalogue and visits each product page. Tests never hit
the network: `tests/test_scrape_books.py` uses `FakeSession` / `FakeResponse` with small HTML
snippets (`LIST_PAGE`, `DETAIL_PAGE`) and patches out `time.sleep`.

1. If the site's markup changed, fetch one listing page and one product page by hand, only if the
   user agrees to a live request:
   `uv run python web_scraper/scrape_books.py --max-pages 1`. Copy the smallest piece of HTML that
   shows the change into the test snippets. Don't save whole pages in the repo.
2. Change the parsing (`scrape`, `scrape_detail`, `parse_price`, `parse_stock`) or the `Book`
   dataclass. A new field also needs `save()` (CSV header and JSON) and `summarise()` checked,
   plus the project README's field list.
3. Keep the politeness and failure rules:
   - The `make_session()` User-Agent and the `--delay` default.
   - `_is_retryable`: retry connection errors, 5xx and 429; never retry other 4xx.
   - Partial results are saved when a network error stops the run.
   - `--max-pages` must be positive and `--delay` non-negative (argparse validators).
4. Add or update a test with a fake page for every behaviour you change. Parse from bytes
   (`FakeResponse.content`) so encoding bugs show up, as the UTF-8 pound-sign test does.
5. Run the `verify` skill.

Only scrape books.toscrape.com with this code; it exists to be scraped for practice. Another site
needs its own terms and robots.txt checked first, and is a different project.
