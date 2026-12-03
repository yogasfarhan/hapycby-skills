# Shopee Affiliate UGC Production

## Rank the offers

- Open the Shopee Affiliate offers page in the browser and read price, commission rate and units sold for each candidate from the live page.

- Compute commission per sale for each product by multiplying price by commission rate, then rank by commission per sale weighted by proven units sold.

- Produce a video only for a Tier S product, which means commission of at least Rp15.000 per sale and at least 1RB units sold and a rating of at least 4.6.

- Treat a commission read from the public Shopee route as unconfirmed, and do not present it as certain until Import Link in the app confirms it.

- Prefer a moderate commission on a product with thousands of sales over a high rate on a product with only dozens of sales when the user wants the fastest and largest commission.

- Record the shortlist with price, commission rate, commission per sale and units sold so the ranking can be checked later.

## Check the store and the demand

- Verify the store is active before you take a link or build a video, and check that the buy button is active and stock is available.

- Check that the product page opens and the product can be bought, and look for recent buyer reviews or ongoing sales as proof of real demand.

- Freeze a product when its store is on holiday or Import Link reports a product restriction, and do not build or upload its video until the store reopens.

- Recheck the live offer page before each upload because price, commission rate and stock change with promos.

## Build the video and SEO package

- Build one short vertical video per product from the brief in the UGC studio, with a hook, a shooting script and a caption for each destination.

- Write the Shopee Video description to exactly 150 characters by counting it yourself before you send it, and paste the verified link immediately after it with no added space so the link starts at character 151.

- Add an SEO title, keywords and hashtags for each product, and keep the title and hashtags tied to the product on the live offer page.

- Use only photos the user supplied as internal reference for the shoot, never show model photos in the web page or the studio, and treat any codename as a made up label rather than a real name.

- Keep every model facial identity recognizable from the supplied reference photo, refined to a slim, tapered face shape (never chubby) following Korean/Indonesian beauty standards and suited to the reference ethnicity, and style every model hair as short Korean-style hair regardless of the hair in the reference.

- Give every video a voice over with a short script that is spoken completely to the end without being cut off mid-sentence, and show the voice over text as captions inside the video.

- Dress models in short, non-formal outfits with a fitted (never oversized) cut or a trending crop top for non-fashion products; when promoting a fashion product, the outfit must match the product being promoted.

- Do not publish a video that shows an identifiable person from the reference bank until the user confirms consent for commercial use.

## Get the real affiliate link

- Create each link from the Shopee Affiliate dashboard in the browser, using the exact product from the shortlist.

- Work at a human tempo in the browser, pause a few seconds between actions, scroll gradually, and do not click or navigate in rapid succession.

- Use guided mode when automated clicks are blocked, position the card without clicking and let the user tap it.

- Never invent, guess or shorten a link yourself, and never present a placeholder as a finished link.

- If an automated click is redirected to a traffic verification page or a puzzle appears, stop at once, do not solve the puzzle and do not retry the automated click in a new session.

- Hand the live browser to the user for a manual click on Buat Link, then verify the returned link by opening it and checking it reaches the intended product with the affiliate parameter.

- Verify every link the user sends before you use it, by opening it and checking that its redirect target matches the intended product, shop and item, and report a wrong product link and wait for a correction instead of publishing it.

- Use the Import Link route in the app when a short dashboard link cannot be obtained, because Import Link registers a plain product link as an affiliate product in the app.

- Never use a plain product link in a public caption outside the app, because a plain link there earns no commission.

- If the browser session drops before a link is created, report what was and was not created and ask the user how to proceed instead of restarting the same attempt silently.

## Queue the upload and verify

- Queue only videos whose link is already verified, either as a real short link or as a plain link confirmed through Import Link in the app, and order the queue by expected commission per sale weighted by proven sales.

- Keep a video waiting with its finished description and SEO package when its link is still missing, and say plainly which link is blocking it.

- Do not attempt upload through the Shopee Video website, because it shows no upload form and the dashboard has no upload menu, and hand the finished package to the user for upload in the app instead.

- After each upload, confirm the video is live and the product is attached, and report the live link or the exact step that failed.

## Distribute and verify each post

- Publish Threads posts only through the web browser at threads.com, and never post through the CLI.

- Do not expect a custom cover or thumbnail option in the Threads web composer, and publish with the media the composer accepts.

- Publish Facebook Reels in sessions of at most 4, with about 10 minutes between uploads in a session, and move the remaining Reels to a later session.

- Verify every Facebook Reel in the Content Gallery after upload, and count it as published only when it appears there with the product attached.

- Never treat a Facebook share notification as proof that a Reel went out, and re-upload a Reel that is missing from the Content Gallery in a later session instead of reporting it as published.

- Use only a short s.shopee.co.id link or an id.shp.ee link when you attach a product to a Facebook Reel, because the Facebook editor rejects a direct shopee.co.id product URL.

- Hand a Reel to the user for product linking in the app when the desktop editor has no product link option for that product, and say plainly that the link step is still waiting.

## Available connectors

- [Threads](/opt/hatch/connectors/threads/CONNECTOR.md) for reading Threads, and note that publishing still goes through the web browser only.

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for Page posts and Reels.

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for storing finished video packages and the model reference index.

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Websites

- [Shopee Affiliate](https://affiliate.shopee.co.id/) for offers and link creation. Carry the exact product name from the shortlist into the browser task and verify the created link opens the intended product.

- [Shopee](https://shopee.co.id/) for reading a product page directly when the affiliate dashboard fails or asks for verification. Carry the exact product name and check price, stock, rating and store status on the live page.

- Use browser.browse for the dashboard because no Shopee connector exists, and treat the dashboard as the only source for real links.

## Alternatives for better results

- Test the highest ranked product first and let its result set the order for the rest of the queue.

- Reuse one finished video across destinations with a native edit for each destination rather than rebuilding it.

- Check the store again on the morning the video is due to upload, because a store can go on holiday after the video is built.
