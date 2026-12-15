# Actual SonarQube result — latest scan

Verified December 16, 2026 using local SonarQube Community Build 26.11.0.134175 and SonarScanner for NPM 5.0.2. Project: shine-notes. Both backend/frontend LCOV reports imported. Profiles and gate were not weakened; no additional source exclusions were added.

- Server task 96a167f8-4ded-43d5-8fe5-b60cbc33cb85 processed successfully.
- Quality gate: OK. New-code coverage: 83.3% (threshold 80%). Overall coverage: 83.9%.
- Open findings: 0; new violations: 0. The issue export contains 3 closed historical findings.
- Duplication: 0.0%. Bugs: 0; vulnerabilities: 0; code smells: 0; security hotspots: 0.
- Initial attempt timed out starting the embedded Node bridge. Retried using the installed Node executable; scanner completed, with a non-LTS Node version warning. Use Node 22.12+ or 24 LTS for repeat analysis. The temporary machine-path override was removed after scanning.
- First completed analysis found an implicit profile submit-button type. Added type="submit", reran 25 frontend tests, typecheck/build, then rescanned to this passing result. Backend tests: 27 passed; real MySQL integration passed; dependency audit: zero vulnerabilities.

The scanner recorded local base revision 07b519e77f45932097d4e603ed92052053898a43 while analyzing current working files. That is not the GitHub branch revision. Exact source/test file hashes are provided in source-manifest.json; those files were synchronized to the published review branch. Missing blame warnings reflect the local uncommitted source tree. No portal submission or mentor merge is implied.
