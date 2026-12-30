# Test Coverage

A generated React application covers 100% of its statements, branches, functions and lines with the tests that the generators write.`npm run test:ci` fails as soon as one of the four drops below 100%. The thresholds are set in `vite.config.ts`.

The report is written to `reports/coverage`; Sonar reads `reports/coverage/lcov.info`.

## [](#%5Fwhat%5Fis%5Fnot%5Fmeasured)What is not measured

Everything under `src` is measured, except:

| Excluded                     | Reason                                         |
| ---------------------------- | ---------------------------------------------- |
| **\*/**.{test,spec}.{ts,tsx} | Tests are not code under test.                 |
| src/**\*/**.d.ts             | Type declarations have no runtime code.        |
| src/api/generated/\*\*       | Written by openapi-generator (npm run apigen). |

Another exclusion needs a comment in `vite.config.ts` that says why.

## [](#%5Fwhen%5Fyou%5Fchange%5Fgenerated%5Fcode)When you change generated code

The generated tests describe the generated behaviour. When you follow an **ACTION** comment or add your own code, change or add the tests in the same step.

The generator plugin itself follows the same rule: the `coverageThreshold` in `react-generator/jest.config.ts` requires 100%.
