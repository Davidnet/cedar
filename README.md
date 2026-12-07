# Evidence for the confidential-model badge (hanneshapke/cedar#291)

Captured on 2026-12-07 from a live run: an Intel TDX VM on GCP (dstack 0.6.7) with one H100 in
confidential-computing mode, private-ai-gateway, vLLM serving Qwen3.8-27B, and `pap serve` 0.12.2
plus cedar and cedar-chat (built from `feat/confidential-model-badge`) on a separate host.

**The VM ran a test-only copy of the compose (the negative test).** Its TLS front rewrites chat
answers after private-ai-gateway signs them (whitespace after JSON colons), so pap's
post-delivery audit of each receipt fails. For this test pap was told to accept that compose's
hash, so it verifies the VM itself; pinned to the reviewed compose's hash instead, pap refuses
this VM before anything is sent (`id-4`). Everything here comes from that test setup.

## Screenshots

A receipt failed at pap: the badge is red, Send is held, and Acknowledge is offered.

![The chat's composer with the red badge](chat-red.png)

The same on the Today page:

![The Today page's composer with the red badge](today-red.png)

After Acknowledge, **still on the test setup**: green, because pap verified the VM and the
failed receipts were acknowledged. This shows what Acknowledge does, not a normal green state.
The next answer failed its audit again, and the badge went red again.

![The chat's composer with the green badge after Acknowledge](chat-green.png)

## Data

- [`pap-events.json`](pap-events.json): pap's own output.
  - `pap_verification_event`: pap's `ready` event, its verification of the VM. It shows checks
    `id-1` to `id-6`, the accepted compose hash (the test one), the pinned TLS key and the
    keyset's expiry.
  - `pap_failed_audit`: one answer's `request_complete` event, where
    `receipt-4 FAILED: computed sha256:b6be… receipt records sha256:aa32…, signature ok`.
- [`badge-status-red.json`](badge-status-red.json): cedar-chat's `GET /api/confidential` while
  held.
- [`badge-status-after-acknowledge.json`](badge-status-after-acknowledge.json): the answer to
  `POST /api/confidential/acknowledge`.

Without a confidential VM, `scripts/fake-pap.py` on the branch stands in for pap and switches
between the same states.
