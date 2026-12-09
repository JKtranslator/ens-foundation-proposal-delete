# ENS Foundation proposal deletion

A single-page tool for the proposer of record to delete two specified queued transactions from the ENS Foundation Safe. Each request uses a separate EIP-712 signature and is sent to the Safe Queue Service. No on-chain transaction or gas is required.

Open `index.html` in a browser with an Ethereum wallet, or use the GitHub Pages site. Connect the fixed proposer of record, review the queue status and typed data, then sign each request separately. The addresses and transaction hashes are fixed in the page.

The page reads live queue records and sends signed delete requests to `api.safe.global`. It does not store keys or signatures. If a request fails, refresh its status before trying again.

A separate [test page](test/) targets the test Safe and its fixed queued proposal.
