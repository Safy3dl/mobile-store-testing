# Mobile Store – Manual Testing Project

Manual test cases and bug reports for **[Mobile Store](https://safy3dl.github.io/Mobile-store/index.html/)**, a multi-page e-commerce website for Apple products ([source code](https://github.com/safy3dl/Mobile-store)).

## Summary

| | |
|---|---|
| Test cases written | 15 |
| Passed | 10 |
| Failed | 5 |
| Bugs reported | 5 (2 Critical, 2 Major, 1 Minor) |

**Modules tested:** Cart, Login, Register, Checkout, Responsive design

**Techniques used:** positive and negative testing, boundary values, input validation, cross-device testing with Chrome DevTools

## Files

- [`Mobile Store test cases 2.xlsx`](Mobile%20Store%20test%20cases%202.xlsx)
  - **Test Cases** sheet: ID, module, steps, expected result, actual result, status and priority
  - **Bug Reports** sheet: steps to reproduce, expected vs actual result, severity, status, related test case and evidence
- [`screenshots/`](screenshots): a screenshot or screen recording for every bug

## Bugs found

| ID | Bug | Severity | Related TC | Evidence |
|---|---|---|---|---|
| BUG-01 | Order can be placed with an empty cart | Critical | TC-13 | [BUG-01.png](screenshots/BUG-01.png) |
| BUG-02 | Sign-in accepts any password | Critical | TC-09 | [BUG-02.mov](screenshots/BUG-02.gif) |
| BUG-03 | No confirmation after signing in | Major | TC-08 | [BUG-03.mov](screenshots/BUG-03.gif) |
| BUG-04 | Registration accepts a one-character password | Major | TC-12 | [BUG-04.png](screenshots/BUG-04.png) |
| BUG-05 | Phone number accepts negative values | Minor | TC-14 | [BUG-05.png](screenshots/BUG-05.png) |

## Author

**Mostafa Mohamed Nour Eldin** – Front-End Developer & Software Tester
[LinkedIn](https://www.linkedin.com/in/mostafa-mohamed-500869367) · [GitHub](https://github.com/safy3dl)
