# Capital Auction Assistant

A private browser-based vehicle research and decision-support tool designed around automotive auction workflows. It brings vehicle information, condition-report observations, and acquisition-cost context together to support manual purchasing decisions.

## Engineering focus

- Browser-side extraction and normalization of vehicle information.
- Condition-report summaries and mileage alerts.
- Purchase-cost context and local research history.
- Defensive handling of changing page structures and duplicate interface elements.
- Manual decision support rather than automated bidding.

## Offline component demonstration

![Condition alert component](screenshots/01-condition-alert.png)

The original local userscript was executed in an isolated DOM test with a synthetic vehicle and condition report. Network requests and browser-extension storage were simulated. The alert and cost panels mounted successfully, with no reported TypeError or ReferenceError during that test.

The image shows only the original generated alert component within a newly constructed synthetic page. It is not an actual auction website screenshot. Internal pricing calculations, strategy and other private UI panels are deliberately omitted.

## Technologies

JavaScript · Browser userscripts · DOM processing · Node.js · jsdom · PostgreSQL-backed research workflows

## Repository scope

Documentation-only portfolio showcase. The complete userscript, proprietary purchasing strategy, fee logic, auction records, credentials and private data are not distributed. No affiliation with the auction operator is implied.
