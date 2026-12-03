## BlueMoon Chrome-to-Windows Exploit Chain
### About

This work has been done within the context of Web3Task cyber security assignment. The current project is dedicated to studying the BlueMoon exploit chain and analyzing the vulnerabilities, as well as the basics of detection and mitigation.

### Project Structure

research - Report on vulnerabilities and attack chain diagram.

evidence - Screenshots for testing and research.

Task 2 - Safe testing outcomes.

Task 3 - Security boundary analysis.

Task 4 - Detection and mitigation.

LIMITATIONS.md - Project limitations.

### Environment

VS Code

PowerShell

Python 3

Git

## Setting up the Lab and Testing

Clone the given project repository into VS Code.

Clone the provided research repository:

git clone https://github.com/AmpedWasTaken/BlueMoon-Windows-Exploit-Chain.git C:\BlueMoon-Reference

Open PowerShell and move into the reference repository:

cd C:\BlueMoon-Reference

Run the provided unit tests:

python -m unittest discover -s tests -v

Analyze the provided sample events:

python -m tools.hunt_chain fixtures/example-events.ndjson

Save the test outputs and screenshots into evidence/ directory.
Testing Results

Passed 14 unit tests.

Analysed 2 samples of events.

Generated 1 alert on suspicious activity.

References
https://www.proofpoint.com/us/blog/threat-insight/once-bluemoon-multiple-state-aligned-threat-actors-rapidly-adopt-novel-exploit

https://github.com/piyush399/bluemoon-chrome-windows-research

https://www.bleepingcomputer.com/news/security/new-bluemoon-kit-exploited-windows-and-chrome-zero-day-flaws/
