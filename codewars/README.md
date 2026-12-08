# Bug Report: UI Layout Breakdown (Text Overlap) in Rank Breakdown on Narrow Viewports / Split Screen

## Submitter Info

- **Platform:** Codewars
- **Section:** Profile Dashboard / Stats Tab
- **Reporting Status:** Adhering fully to the Codewars Code of Conduct and Reporting Policies.

---

## Bug Description

A visual layout bug occurs within the **Rank Breakdown** section of the user profile statistics. When the browser window is resized to a narrower viewport or placed into a side-by-side **Split Screen** arrangement, the container elements fail to scale or reflow responsively.

As a direct result, the language labels and percentage indicators overlap heavily, making the text completely unreadable.

### Steps to Reproduce

1. Log into a **Codewars** account.
2. Navigate to your main **Profile/Stats** page (`https://www.codewars.com/users/<username>/stats`).
3. Set your browser window to a narrow resolution or activate **Split Screen mode** (e.g., snapping the browser to take up half of the monitor screen alongside another window like Wikipedia).
4. Observe the **Rank Breakdown** circle on the lower-middle portion of the dashboard.

### Expected Behavior

The layout should dynamically adjust using responsive CSS flexbox, grids, or media queries. The text labels for languages (e.g., Python, C) should either stack vertically, scale down gracefully, or wrap properly without bleeding into or overlapping adjacent elements.

### Actual Behavior

The language rank rows collapse directly on top of each other. In a narrow split-view window, the text for **"Python: 7 kyu / 44.6%"** and **"C: 8 kyu / 10.0%"** renders directly in the exact same vertical space, causing a illegible cluster of overlapping characters.

---

## Environment Details

- **Component:** Profile Dashboard -> Stats -> `Rank Breakdown` widget
- **Viewport Layout:** Split-Screen / Multitasking View (approx. 50% width on standard desktop resolution)
- **CSS Properties Implicated:** Absolute positioning rules or fixed row heights causing static text placement during parent element contraction.

---

## Attachments & Evidence

_(Please refer to the screenshots provided during the creation of this ticket showcasing both the isolated widget overlap and the complete split-screen view)._

1. **Isolated Widget:** Shows overlapping rows specifically between the Python and C language stats inside the card container.
<img width="734" height="684" alt="Screenshot 2026-12-04 115355" src="https://github.com/user-attachments/assets/9b74034f-30be-4590-b350-f073e8495c8e" />

2. **Full Workspace View:** Demonstrates the behavior triggered natively by arranging the web browser into a half-screen split layout alongside another window.
<img width="1871" height="1112" alt="Screenshot 2026-12-04 120429" src="https://github.com/user-attachments/assets/9f9d3974-ee3d-4f37-8dab-0c0df1de26c5" />

---

## Policy and Conduct Compliance

- **Code of Conduct:** This bug report is submitted constructively to help improve the platform interface and user experience for the developer community.
- **Vulnerability Check:** This layout breakdown is purely a cosmetic/UI client-side presentation issue and contains **no** private information, security vulnerability, or exploitable security risks.
