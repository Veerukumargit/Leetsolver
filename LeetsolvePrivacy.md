# LeetSolver Privacy Policy

**Last updated: 27 November 2026**

LeetSolver ("the extension") is a Chrome extension that tracks coding contests and helps you revise LeetCode problems. This policy explains what data the extension handles.

## Summary

- LeetSolver does **not** collect, sell, share or transmit your personal data to the developer or to any third party.
- LeetSolver has **no servers**. Everything runs inside your browser.
- There is **no analytics, advertising or tracking** of any kind.

## Data stored on your device

The extension saves the following using Chrome's storage:

| Data | Purpose |
|---|---|
| Settings (notification on/off, reminder minutes, solution-reveal preference, daily revision reminder) | To remember your preferences |
| Selected platform filters | To remember which platforms you want to see |
| Your revision list (problem titles, numbers, difficulty, tags, review dates and ratings) | To schedule spaced-repetition reviews |
| Your LeetCode username (only if you enter it, or if it is detected when you use Import) | To import your recent accepted submissions |
| Cached contest and problem data | To load quickly and work with fewer requests |

If you are signed in to Chrome with sync enabled, Chrome may sync your **settings** across your own devices through your Google account. This is handled by Chrome, not by the extension developer. The revision list and cached data stay on the local device only.

## Network requests

The extension makes requests directly from your browser to:

- **leetcode.com**: to read problem details, the contest list, and your recent accepted submissions. When you use **Import my solved**, the request is sent with your existing LeetCode browser session so the extension can find your username. The extension does not read, store or transmit your password or session cookies.
- **codeforces.com, www.codechef.com, atcoder.jp**: to read public contest lists.

These requests go straight to those websites. They are not routed through any server operated by LeetSolver. Those websites have their own privacy policies.

## Page access

The extension adds a small panel and button on **leetcode.com** pages. It reads only the page address (to detect which problem you are viewing) and text you select, and only to show you solution steps. This information is processed locally and is not stored or sent anywhere.

## Permissions

| Permission | Why it is needed |
|---|---|
| `storage` | Save settings and your revision list |
| `alarms` | Schedule contest reminders and periodic refresh |
| `notifications` | Show contest and revision reminders |
| `contextMenus` | Right-click option on LeetCode to open solution steps |
| Access to leetcode.com, codeforces.com, www.codechef.com, atcoder.jp | Fetch contest and problem data; show the in-page panel on LeetCode |

## Your control

- You can edit or remove any problem in your revision list from the extension.
- You can turn off notifications and reminders in the extension settings.
- Removing the extension deletes all locally stored data. Synced settings can be cleared from your Chrome sync data.

## Children

LeetSolver does not knowingly collect any data from anyone, including children.

## Changes to this policy

If this policy changes, the updated version will be posted here with a new date.

## Contact

Questions about this policy? [Open an issue](../../issues) or email: **vk058685@gmail.com**

---

LeetSolver is an independent project and is not affiliated with LeetCode, Codeforces, CodeChef or AtCoder.
