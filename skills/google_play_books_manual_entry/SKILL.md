# Google Play Books Manual Batch Entry

## Decide bulk or manual first

- Open the official Google Play Books bulk template and compare your CSV header row byte by byte with it before the first upload.

- Check the first header cell for a stray BOM character and double quote, and fix the file when the header does not match the template exactly.

- Read the error detail file from a rejected bulk upload before you change the data, and treat the header error and the identifier error as separate causes.

- Stop the bulk route when the Pengenal column is empty because the books have no ISBN, and do not invent an ISBN to force the upload through.

- Switch to manual entry in batches of 10 books when the bulk route is closed, and keep the rejected CSV and its error file for the report.

## Enter each book in verified steps

- Fill one book at a time in Partner Center, and press Simpan after each step before you move to the next step.

- Reopen the saved step and check the field you just saved, because a save can fail silently and leave a book incomplete.

- Leave the genre row alone when a genre is already filled, and do not press Tambahkan genre because it adds an empty row and makes the save fail.

- Pick the publication date through the calendar picker, and do not type the date because typed dates are rejected as invalid.

- Wait until the upload indicator disappears before you close the upload dialog, and choose Lanjutkan upload when the Batalkan semua upload prompt appears.

- Refill the contributor Name field and save again when a reload leaves it empty, and verify the price on the Review page because the catalog can show Rp54.390 for a Rp49.000 input price with PPN added.

- Save a second time and recheck the Review page when a price or genre save looks empty, and record the GGKEY for each book that reaches Menunggu peninjauan akun.

## Count progress from visible rows

- Count the visible book rows in the catalog list after each batch, and do not trust the catalog counter because it can stay stale after a reload.

- Reload the catalog and recount the visible rows when the counter and the row list disagree, and report the row count as the batch total.

- Report each batch with its book titles, GGKEYs and status, so a missing book can be traced to the batch that should contain it.

## Report status honestly

- Report books in Menunggu peninjauan akun as not yet for sale, and state that the initial policy review can take up to 30 days.

- Separate books that are saved as drafts from books that are published, and never describe a draft batch as live in the store.

- Name the books that still need a failed step fixed, and keep the batch open until each book verifies on its Review page.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Google Play Books Partner Center](https://play.google.com/books/publish/) for adding books and checking their review status. Carry the book title, GGKEY and batch list into the browser task and verify the saved fields, the Review page and the visible catalog rows there.

## Alternatives for better results

- Test the bulk CSV on one known book first when an ISBN becomes available, so a header or identifier fault is caught before a full batch is rejected.

- Keep a batch checklist with title, GGKEY, date and price for each book, so a silent save failure can be found and fixed in the same session.
