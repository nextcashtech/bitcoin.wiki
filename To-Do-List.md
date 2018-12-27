Here are a list of things that need to be implemented, or improved.

* Finish consensus rules. Sig Ops limits are not implemented at all. Other rules need to be checked to make sure none are missing.
* Fully implement version message nonce checking. Right now it is just a random nonce sent. I think it is supposed to give the same nonce to every connection. Then use the nonce to ensure none of the incoming peers are the same as outgoing peers.
* Notification system. Email and "push" messages that can be registered for and received on mobile devices.
* * No new blocks for a long period of time.
* * Orphan block/branch. When created and when switch from main to branch.
* * Any failures.