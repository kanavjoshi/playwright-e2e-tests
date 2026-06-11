✅ Install Playwright
npm init playwright@latest

For any questions
npx playwright --help

Run the test in headed mode
npx playwright test --headed

to show the report
npx playwright show-report


To run webkit in windows:
add the following under use in playwright config file
ignoreHTTPSErrors: true,


