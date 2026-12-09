# Remove queued Safe proposals

A browser tool for Ethereum Safe owners to inspect their registered proposers and pending proposals and sign a separate deletion request for each proposal. The ENS Foundation Safe is prefilled; another Ethereum Safe can be entered directly. The page does not use address or transaction parameters from the link.

The list includes currently registered delegates and historical proposers found in the pending queue where the connected address is the proposer of record. Queue data is refreshed before signing. Each signature is sent to Safe Queue Service. Deletion is off-chain and requires no gas.

The page stores no keys or signatures. The separate `test/` page targets the original test proposal.
