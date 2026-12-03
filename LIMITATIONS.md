# Limitations and unverified items

1. No BlueMoon exploit component was executed.
2. No malicious webpage, exploit payload, malware, persistence mechanism, credential theft or payload execution was created or tested.
3. No live V8 type confusion or out-of-bounds write was triggered.
4. No V8 sandbox escape was attempted.
5. No Windows ALPC/WNF kernel privilege escalation was attempted.
6. No process injection was attempted.
7. Included process events are synthetic and deliberately simplified. They are not genuine incident telemetry and are not a complete reproduction of Proofpoint's observed event sequence.
8. The local analyser is an educational heuristic. It may miss variants and can produce false positives.
9. The Splunk and Sentinel examples are starting points. Field names and data models vary by environment and require validation before production use.
10. The candidate must run the tests on their own Windows system and preserve the actual output before describing the results as independently reproduced.
11. A detector finding does not prove exploitation, actor attribution or BlueMoon infection.
12. Windows patch status must be checked against the exact product edition and installed cumulative update using Microsoft's current guidance; an OS build number by itself is insufficient.
