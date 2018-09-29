Here are a list of things that need to be implemented, or improved.

* Finish consensus rules. Sig Ops limits are not implemented at all. Other rules need to be checked to make sure none are missing.
* Implement remaining Nov 13th hard fork Low S and Null Fail signatures changes [BIP-0146](https://github.com/bitcoin/bips/blob/master/bip-0146.mediawiki#low_s).
* Update transaction output and address data sets to have a quick save feature in which cache files contain flags and a full re-indexing is not required to shut down.
* Fully implement version message nonce checking. Right now it is just a random nonce sent. I think it is supposed to give the same nonce to every connection. Then use the nonce to ensure none of the incoming peers are the same as outgoing peers.
* Notification system. Email and "push" messages that can be registered for and received on mobile devices.
* * No new blocks for a long period of time.
* * Orphan block/branch. When created and when switch from main to branch.
* * Any failures.