Here are a list of things that need to be implemented, or improved.

* Finish consensus rules. Sig Ops limits are not implemented at all. Other rules need to be checked to make sure none are missing.
* Implement remaining Nov 13th hard fork Low S and Null Fail signatures changes [BIP-0146](https://github.com/bitcoin/bips/blob/master/bip-0146.mediawiki#low_s).
* Compact blocks.
* Update transaction output and address data sets to have a quick save feature in which cache files contain flags and a full re-indexing is not required to shut down.
* Update transaction outputs and address data sets to be able to save individual subsets without having to lock the whole set. This requires the quick save feature and a "recovery" mode in case there is a crash when only part of the data is saved.
* Add periodic verification of block file check sums.
* Update transaction outputs and address data sets to have multi-threaded save mode. So different "subsets" can be saved in different threads simultaneously.
* Transactions shouldn't verify into the mempool if another transaction already in the mempool spends the same UTXO.
* Fully implement version message nonce checking. Right now it is just a random nonce sent. I think it is supposed to give the same nonce to every connection. Then use the nonce to ensure none of the incoming peers are the same as outgoing peers.
* Figure out how to determine IP address to the world and automatically update it.
* Mempool inventory sending/receiving.
* Add dust check function.
* Transaction output database should immediately mark a "data carrier" (i.e. unspendable, OP_RETURN) as spent immediately upon being confirmed in a block.
* Notification system. Email and "push" messages that can be registered for and received on mobile devices.
* * No new blocks for a long period of time.
* * Orphan block/branch. When created and when switch from main to branch.
* * Any failures.
* Research multi-threaded verification. Decide exactly which threads will be needed to allow incoming transactions and blocks to be verified and added to the mempool and chain in multiple threads. Current rough plan is multiple threads for initial check of existing unspent UTXOs and signature/consensus verification. Then single threaded second check to mark input UTXOs as spent and add to mempool. I saw Andrew Stone from Bitcoin Unlimited talking about this.
* Look into improvements in initial block download. Decide if more than a few thousand headers should be downloaded ahead of block verification. Add "pre-verified" block height and hash below which only headers need to be verified.
* Research possible vulnerabilities. Peers spamming with messages. Improve rating and banning of peers.
* Fix IBD to disable relaying, but re-enable as soon as the node is synced. Then update outgoing peers so they start relaying.
* Research and implement SPV functionality.
* Port SPV functionality into Android NDK.