Here are a list of things that need to be implemented, or improved.

1. Finish consensus rules. Sig Ops limits are not implemented at all. Other rules need to be checked to make sure none are missing.
2. Transacations shouldn't verify into the mempool if another transaction already in the mempool spends the same UTXO.
3. Remote procedure calls. A system that can be called from another process to request information about the chain. Initially this would be used by a web site to display information. Then possibly as a service to securely verify transactions for client software. Probably implemented as a listener on another port with a special implementation specific command protocol.
4. Compact blocks.
5. Fully implement version message nonce checking. Right now it is just a random nonce sent. I think it is supposed to give the same nonce to every connection. Then use the nonce to ensure none of the incoming peers are the same as outgoing peers.
6. Figure out how to determine IP address to the world and automatically update it.
7. Mempool inventory sending/receiving.
8. Add dust check function.
9. Transaction output database should immediately mark a "data carrier" (i.e. unspendable, OP_RETURN) as spent immediately upon being confirmed in a block.
10. Notification system. Email and "push" messages that can be registered for and received on mobile devices.
* No new blocks for a long period of time.
* Orphan block/branch. When created and when switch from main to branch.
* Any failures.
11. Research multi-threaded verification. Decide exactly which threads will be needed to allow incoming transactions and blocks to be verified and added to the mempool and chain in multiple threads. Current rough plan is multiple threads for initial check of existing unspent UTXOs and signature/consensus verification. Then single threaded second check to mark input UTXOs as spent and add to mempool. I saw Andrew Stone from Bitcoin Unlimited talking about this.
12. Look into improvements in initial block download. Decide if more than a few thousand headers should be downloaded ahead of block verification. Add "pre-verified" block height and hash below which only headers need to be verified.
13. Research possible vulnerabilities. Peers spamming with messages. Improve rating and banning of peers.
14. Fix IBD to disable relaying, but re-enable as soon as the node is synced. Then update outgoing peers so they start relaying.
15. Research and implement SPV functionality.
16. Port SPV functionality into Android NDK.