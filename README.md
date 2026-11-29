# VTNN Thành Nhân — sales tools

Static Vietnamese sales and revenue-reporting pages. Serve this directory over HTTP after building the stylesheet.

```sh
npm install
npm run build
npm test
```

On Windows PowerShell with script execution disabled, use `npm.cmd` instead of `npm`.
`npm run dev:css` watches stylesheet changes. The sales page bundles SheetJS 0.20.1 for offline Excel exports. The reporting page loads SheetJS and Chart.js from CDNs. Desktop packaging must copy `sheetjs.xlsx.min.js` and `sheetjs.LICENSE.txt` into the frontend distribution alongside `index.html`.

## Preserved spreadsheet contracts

- CSDL: first worksheet, data from Excel row **4**; name **E**, ID **F**, stock **AF**, unit **AH**, price **AI**. The filename still starts with `CSDL`, and the picker accepts `.xlsm`.
- Products aggregate by ID, with name as fallback. Batch order, first available batch pricing, stock parsing, and confirmed overselling remain in place.
- Invoice/sales export: the same **14 columns**, including product name **I**, unit **J**, quantity **K**, price **L**, amount **M**, and ID **N**. Existing rounding and customer fields on the first item row are preserved.
- Revenue aggregation still reads **I/J/K/M/N**, skips the header row, and retains the existing positive-amount revenue rule.
- Inventory export retains its seven columns and worksheet names remain unchanged.

## Reliability and verification

Invoice saves now store inventory, transactions, and invoice history in one `inventoryState` write. Old sessions with a separate `exportedInvoicesLog` key still load; backup/restore retains the existing external JSON format. A failed storage write leaves the cart intact. A failed download can be retried from invoice history without recording the sale again.

Tests execute the app functions with DOM, storage, file-reader, and SheetJS adapters. They cover spreadsheet positions and output rows, FIFO updates, matching by ID, oversell confirmation, cancelled imports, storage/download failure, reload recovery, report read errors, and cache isolation. They do not replace testing actual customer workbooks or visual browser checks.

Both pages now register the service worker via `pwa.js` on HTTPS (or localhost). It checks for updates at launch, when the page becomes visible, when connectivity returns, and hourly while visible. Checks are coalesced and failures do not interrupt work. No update forces a reload or activates over an open session.

`npm run build` compiles the stylesheet and generates a content-derived service worker revision from the app assets. Commit the resulting `src/output.css` and `service-worker.js` with source changes. The compiled CSS remains tracked for hosts that serve the repository directly. A push reaches installed apps **only after the host successfully deploys it**; this repository does not include a deployment workflow or identify the live hosting configuration.

The worker revalidates static assets against the network and falls back to cached copies on failure. A new worker waits until all existing app windows/tabs close; reopening then loads the new release. Ordinary refresh also requests current assets, but can leave a replacement worker waiting while other tabs remain open. This follows the [service worker lifecycle](https://web.dev/articles/service-worker-lifecycle). Background update checks do not replace JavaScript already running in an open page. Save the current invoice and export any in-memory report work before manually refreshing.

The host must serve the built files over HTTPS, serve `service-worker.js` with a JavaScript content type, and revalidate HTML, the worker, and unversioned JS/CSS (for example, `Cache-Control: no-cache`). Avoid immutable/long-lived CDN caching for these URLs; purge stale CDN responses when deploying. Publish a complete release together. The manifest's launch URL, scope, and icons resolve relative to the app directory, including subdirectory hosting.

The service worker caches the sales page's bundled Excel library for offline invoice exports after the updated app assets have been installed. The reporting page's CDN libraries require network access on a cold load. Cache cleanup is scoped to the app directory so a second installation on the same origin is not cleared. Older, unscoped `invoice-app-v*` caches are left intact because their owning directory cannot be established safely.

See [the refinement review](REVIEW.md) for findings and verification limits.

## Internet time and invoice dates

New invoices (including “save only”) attempt a fresh HTTPS time check before recording the sale. The default invoice date and time use `Asia/Ho_Chi_Minh` (GMT+7). Users can select a different invoice date.

`vietnam-time.js` queries TimeAPI.io first and uses [World Time API by Time.Now](https://time.now) as a fallback. Each request has a five-second timeout, response validation, and cache bypassing. If verification fails or the browser is offline, the app labels the device clock as the time source and automatically fills the invoice date in Vietnam time. Saving or exporting shows the proposed date and time for confirmation. The Excel invoice date matches the form, and the full timestamp is stored in invoice history. Canceling keeps the cart intact.

Both headers show Vietnam time, the current time source, and a retry button. The optional local clock shows the same instant in the device's timezone. Verified time advances using a monotonic elapsed-time timer between checks. Samples expire after two minutes and are invalidated on background or offline transitions. Successful synchronization restores internet time and updates the automatic invoice date. Dates entered by the user are preserved.

Historical reports and session backups remain downloadable without time verification. In that case their filenames use `ChuaXacMinhNgay` (date unverified), and backup timestamp metadata is `null`, rather than using the device date. Recorded invoice dates inside reports are preserved.
