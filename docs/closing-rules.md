# Closing rules

One public rule set. Space does not settle alone.

| # | Name | Rule |
| --- | --- | --- |
| 1 | Chain settles | If the hash is in the UTxO and the script accepts it, funds move. |
| 2 | Pass attests | If the hash is only in the pass registry, custody is proven. Funds do not move until the chain sees the hash. |
| 3 | Chain wins | If the UTxO and the registry disagree, the chain is authoritative. |
| 4 | Incident freezes | A ground quorum freezes the stream. Settlement returns only to the original parties. |

Freeze preserves the agreement under incident or dispute. It does not open a path for a third party.
