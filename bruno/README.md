# Bug-report-bruno
[JIRA](https://usebruno.atlassian.net/browse/BRU-3767)

### I have checked the following:

- [x] I have searched existing issues and found nothing related to my issue.

### This bug is:

- [x] making Bruno unusable for me
- [x] slowing me down but I'm able to continue working
- [ ] annoying
- [ ] this feature was working in a previous version but is broken in the current release.

### Bruno version

3.5.0

### Operating System

Windows 11 Pro  26200.8737

### Describe the bug

When using Bruno, pressing Ctrl + F inside the editor causes the application to crash immediately with a stack trace.

The error shown is:

**TypeError: Cannot read properties of null (reading 'focus')**

The issue appears to come from the internal find/search (Ctrl+F) functionality trying to focus an input element that is not available (null). Instead of gracefully handling the missing element, the application crashes and shows the “Oops! Something went wrong” screen. which is only happening in .js file and not for .bru files

This makes the editor unusable whenever search is triggered and find feature is relevant while working with big file.

### Steps to reproduce

1. Open/running Bruno (Version 3.5.0)
1. Open file in any folder
1. Press Ctrl + F
1. Click inside the file editor to focus and make sure you searching in that specific file and to be specific it is only happening for .js file not .bru files
1. App crashes immediately with error screen

### Collection to reproduce

_No response_

### Screenshots/Live demo link

<img width="1852" height="1086" alt="Image" src="https://github.com/user-attachments/assets/c7421a5b-d00f-4e9c-8c78-2dae1d4a15f3" />
