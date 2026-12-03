# Trakteer Ebook Batch Upload

## Prepare the files and links

- Confirm the local PDF or ZIP file exists and record its name and byte size before you open Trakteer.

- Upload the file to Google Drive and set the share to viewer only before you copy the link.

- Copy the Drive viewer link from the file itself and never construct or shorten a Drive link yourself.

- Keep one Drive folder per bundle and put exactly one ZIP in each folder before you create a bundle product.

- Write a manifest with the folder name, ZIP name and byte size so a bundle can be traced to its file.

## Create products in verified batches

- Open Trakteer with the saved session and check the store name before you add a product.

- Add products in small batches and verify each product page after you save it.

- Fill the title, price and description from the catalog you already approved and check the price on the saved page.

- Fill the External Link column with the Drive viewer link for that product and save it.

- Reopen the saved product and check that the External Link points to the right file before you move to the next batch.

- Count the visible products in the store list after each batch and record the new total.

## Handle the PDF upload failure

- Test the direct PDF upload on one product first and read the failure before you retry it.

- Stop the direct PDF route when the upload fails repeatedly and switch that product to the External Link route.

- Do not retry the same failed direct upload many times in one batch because the failure repeats.

- Treat the External Link route as a workaround that worked for this catalog and verify it on the first product before you apply it to a batch.

- Keep the Drive viewer link as the delivery link and tell the user which products use it.

## Verify bundles and report counts

- Open each bundle Drive folder and check that it holds one ZIP with the expected name and byte size before you create the bundle product.

- Create a bundle product only after its folder verifies and use the folder link as its External Link.

- Treat a cover file that the validator rejects as untested and copy it to a new file only after the user agrees to that route.

- Report Published products and On Review products as separate counts and never add them together as live products.

- Report each batch with its product titles and the running store total so a missing product can be traced to its batch.

- Name the products that still need a failed step fixed and keep the batch open until each product verifies.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for storing PDFs and bundle ZIPs and for creating viewer only links.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Trakteer](https://trakteer.id/) for adding products and checking their status. Carry the product title, price and Drive External Link into the browser task and verify the saved page, the External Link and the Published or On Review status there.

## Alternatives for better results

- Test one product end to end before a large batch so a file or link fault is caught before many products are affected.

- Keep a batch checklist with title, price, Drive link and status for each product so a missing product can be found in the same session.
