# State Decision Guide

Ask in order:

1. Can this value be derived?
2. Is it owned by one component/feature?
3. Is it navigation/shareable state that belongs in the URL?
4. Is the source of truth actually the server?
5. Does persistence have a product requirement?
6. Is true cross-cutting client state large/complex enough to justify a library?

Watch for:
- duplicated sources of truth
- stale mirrors of server data
- implicit state transitions
- persistence of sensitive data
- global stores used for convenience rather than need
