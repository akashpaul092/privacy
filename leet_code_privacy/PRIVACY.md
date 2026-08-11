# Privacy Policy for Code → GitHub Sync

**Last updated:** August 11, 2026

Code → GitHub Sync ("the extension") is a browser extension that copies a user's most recently accepted solution from a supported coding site (LeetCode, GeeksforGeeks, HackerRank, Codeforces, or CodeChef) into a GitHub repository the user chooses. This policy explains exactly what data the extension handles.

## Data the extension stores

The extension stores the following, entered directly by the user in the extension's settings panel, using the browser's local extension storage (`chrome.storage.local`):

- GitHub Personal Access Token
- GitHub repository owner (username or organization)
- GitHub repository name

This data is stored **only on the user's own device**, inside the browser's local storage for the extension. It is never sent to the developer, and never sent to any server other than GitHub's official API (`api.github.com`), which the token authenticates against.

## Data the extension reads and transmits

When the user clicks "Push" on a supported problem page:

1. The extension reads the currently active browser tab's URL (using the `activeTab` permission) to determine which problem, on which supported site, is open. This happens only at the moment the user interacts with the extension and is not logged, stored, or transmitted anywhere.
2. For LeetCode, the extension requests the user's latest accepted submission for that problem from LeetCode's own API (`leetcode.com/graphql`), using the user's existing LeetCode login session in the browser.
3. For GeeksforGeeks, HackerRank, Codeforces, and CodeChef — none of which expose a public API for retrieving submission source — the extension instead reads the code currently shown in that page's on-screen code editor (using the `scripting` permission), at the moment the user clicks "Push." This is the same code the user can already see rendered in their own browser tab; nothing is read from any other tab or page.
4. The extension sends that source code to the GitHub repository the user configured, via GitHub's official API (`api.github.com`), using the user's GitHub token.

No data is sent to the developer of this extension or to any third party other than the supported coding site and GitHub — the services the extension exists to connect, at the user's explicit action.

## Data we do not collect

The extension does not collect or transmit: names, email addresses, physical addresses, health information, financial or payment information, personal communications, location data, browsing/web history, or user activity such as clicks, scrolling, or keystrokes beyond the single "Push" button action described above.

## Data sharing and sale

We do not sell, rent, or share user data with third parties. Data leaves the user's device only to reach LeetCode and GitHub, as directed by the user, in service of the extension's single purpose.

## Data retention and deletion

The GitHub token, owner, and repository name remain in local browser storage until the user clears them via the extension's "Clear" button or uninstalls the extension, either of which permanently deletes them from the device. The extension does not retain any copy of submission code beyond what is pushed to the user's GitHub repository.

## Changes to this policy

If this policy changes, the "Last updated" date above will be revised accordingly.

## Contact

For questions about this policy, contact: akash.paul@ei.study
