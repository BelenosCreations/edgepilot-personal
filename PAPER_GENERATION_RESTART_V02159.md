# Generation evidence after writer exit

Twelve offline Linux tests cover terminal receipts and active checkpoints. Each inventory runs in a fresh Python interpreter against fabricated evidence.

| Generation observation | Read-only result |
| --- | --- |
| Missing marker | Ambiguous |
| Malformed marker | Ambiguous |
| Odd marker | Ambiguous |
| Marker replaced with identical bytes after record rechecks | Ambiguous because the file identity changed |
| Writer exits with an odd marker | Ambiguous after restart, with the marker and prior evidence retained |
| An explicit serialized second writer advances the odd marker and completes a new update | The fresh reader reports the authenticated active pin under the new even generation |

The resumed writer uses odd generation 3 while replacing the signed record pair and pin, then publishes even generation 4. It leaves the prior marker, interrupted marker and original evidence available. The new pin references an authentic earlier location record while the exact stage remains in its later holding directory. Independent location review refuses that mismatch.

The tests verify that fresh inventory preserves names, file identities, link counts, modification times and bytes. Writer actions occur explicitly in the synthetic test. The reader performs no mutation.

The generation protocol assumes serialized cooperating writers and unique generations. A marker provides no durable monotonic authority. Marker reuse, coordinated rollback, uncontrolled same-UID changes, cross-resource power loss and changes after the final observation remain unresolved.
