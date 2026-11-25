<div align="center">

# Nielsen’s Usability Heuristics

### BD Tourist Guide

</div>

We evaluated the BD Tourist Guide interface using Lighthouse and a manual review against Nielsen’s 10 usability heuristics. Lighthouse measured page quality on the public homepage; the checklist assessed visible usability patterns across the supplied screens. The results show a strong performance score and point to specific accessibility, SEO, and error-recovery improvements.

---

## Contents

1. [Evaluation tool and method](#evaluation-tool-and-method)
2. [Lighthouse results](#lighthouse-results)
3. [Findings](#findings)
   - [1. Visibility of system status](#1-visibility-of-system-status) · [2. Match between the system and the real world](#2-match-between-the-system-and-the-real-world) · [3. User control and freedom](#3-user-control-and-freedom) · [4. Consistency and standards](#4-consistency-and-standards) · [5. Error prevention](#5-error-prevention)
   - [6. Recognition rather than recall](#6-recognition-rather-than-recall) · [7. Flexibility and efficiency of use](#7-flexibility-and-efficiency-of-use) · [8. Aesthetic and minimalist design](#8-aesthetic-and-minimalist-design) · [9. Help users recognize, diagnose, and recover from errors](#9-help-users-recognize-diagnose-and-recover-from-errors) · [10. Help and documentation](#10-help-and-documentation)
4. [Conclusion](#conclusion)

---

## Evaluation tool and method

**Automated tool:** Lighthouse CLI 13.6.0, run with headless Google Chrome against the local homepage at `http://127.0.0.1:8000/`. The audit used Lighthouse’s default mobile emulation (412 × 823 viewport with simulated mobile network and CPU throttling) and checked Performance, Accessibility, Best Practices, and SEO. The run was performed on November 23, 2026.

**Manual tool:** a Nielsen 10 Heuristics checklist applied to the supplied Section 7 screenshots, recording an observation and suggested improvement for each heuristic. Lighthouse does not evaluate all 10 heuristics, so the checklist complements the automated audit. The Lighthouse scores below apply to the homepage only; the checklist is screenshot-based and does not verify keyboard access, screen-reader behavior, responsive behavior, or interactions that are not shown.

---

## Lighthouse results

| Category | Score | Category | Score |
|:---|:---:|:---|:---:|
| **Performance** | 99 / 100 | **Accessibility** | 94 / 100 |
| **Best Practices** | 96 / 100 | **SEO** | 91 / 100 |

Lighthouse identified these actionable findings on the homepage:

- **Accessibility:** the Log in and Register navigation links have a 3.61:1 text contrast ratio; Lighthouse expects at least 4.5:1 for this text size.
- **Best Practices:** the browser reported a 404 response for `/favicon.ico`.
- **SEO:** the page is missing a meta description.
- **Performance:** CSS requests block rendering; Lighthouse estimated up to 890 ms of savings. It also flagged about 21 KiB of unused CSS.

> These findings show how Lighthouse can flag measurable page issues and point to the affected elements or resources. The scores are lab results from the local development environment, not real-user field data.

---

## Findings

| # | Heuristic | Rating |
|:---:|:---|:---:|
| 1 | Visibility of system status | ✅ Good |
| 2 | Match between the system and the real world | ✅ Good |
| 3 | User control and freedom | ⚠️ Partial |
| 4 | Consistency and standards | ✅ Good |
| 5 | Error prevention | ⚠️ Partial |
| 6 | Recognition rather than recall | ✅ Good |
| 7 | Flexibility and efficiency of use | ✅ Good |
| 8 | Aesthetic and minimalist design | ✅ Good |
| 9 | Help users recognize, diagnose, and recover from errors | ⚠️ Partial |
| 10 | Help and documentation | ⚠️ Partial |

### 1. Visibility of system status

**Rating:** ✅ Good

**Observation:** The booking confirmation shows a Pending status, request number, trip details, and the 24-hour response deadline. The guide request list also shows pending status and expiry time (Section 7 Figures 7.5 and 7.7).

**Suggested improvement:** Keep status and deadlines prominent. Add a clear status update on the traveler dashboard when the guide accepts, declines, or the request expires.

### 2. Match between the system and the real world

**Rating:** ✅ Good

**Observation:** The screens use familiar terms such as Start date, Group size, Meeting place, and Total price. Prices are shown in BDT, and review scores use stars (Figures 7.4, 7.5, and 7.10).

**Suggested improvement:** Keep labels plain and make date format and currency meaning clear wherever a user enters or compares trip details.

### 3. User control and freedom

**Rating:** ⚠️ Partial

**Observation:** The search results offer Clear filters and the booking form offers a Back to guides link (Figures 7.3 and 7.4). The supplied screenshots do not show a clear way to edit or cancel a request after submission.

**Suggested improvement:** Provide a visible way to return to search before submitting, and let travelers cancel a pending request or correct its details when the booking rules allow.

### 4. Consistency and standards

**Rating:** ✅ Good

**Observation:** The reviewed screens use a consistent green navigation bar, button styling, card layout, and shared labels. Search, dashboard, booking, and guide workspace pages appear to belong to the same interface.

**Suggested improvement:** Continue using the shared styles and keep date, price, and status formats consistent across traveler and guide views.

### 5. Error prevention

**Rating:** ⚠️ Partial

**Observation:** The availability screen explains that ranges can be up to 90 days, and the booking form checks date availability. A booking attempt with unavailable dates displays an error (Figure 7.9 and the previously shared booking error screen).

**Suggested improvement:** Validate start and end dates before submission, explain the 90-day limit beside the fields, and show which requested dates are unavailable so the traveler can adjust them.

### 6. Recognition rather than recall

**Rating:** ✅ Good

**Observation:** The guide search keeps its filters visible, guide cards summarize key profile details, and the booking form shows a price summary. Users do not need to remember these details from another screen (Figures 7.3 and 7.4).

**Suggested improvement:** Preserve entered filters when users return from a guide profile, and show selected dates and guide name again before the final confirmation.

### 7. Flexibility and efficiency of use

**Rating:** ✅ Good

**Observation:** Search supports several filters and a sort option, while guides can add a date range rather than entering each available day separately (Figures 7.3 and 7.9).

**Suggested improvement:** Consider allowing guides to remove or adjust a range in bulk, while protecting dates with pending or confirmed bookings.

### 8. Aesthetic and minimalist design

**Rating:** ✅ Good

**Observation:** The reviewed pages use clear headings, whitespace, and cards to group information. Primary actions such as Search guides, Confirm and send request, and Accept request stand out.

**Suggested improvement:** Keep secondary information visually quieter, and ensure long pages remain easy to scan on smaller screens.

### 9. Help users recognize, diagnose, and recover from errors

**Rating:** ⚠️ Partial

**Observation:** The unavailable-date message says that the guide is not available for every day in the selected range and asks the traveler to choose another range. The safety acknowledgement also has a visible validation message (previously shared booking error screenshot).

**Suggested improvement:** Make the message actionable by identifying unavailable dates and linking or returning the traveler to date selection. Place validation feedback next to the relevant field and preserve other entered details.

### 10. Help and documentation

**Rating:** ⚠️ Partial

**Observation:** The booking screen includes traveler safety guidance with concrete instructions, and the availability screen explains how ranges work and their maximum length (Figures 7.4 and 7.9).

**Suggested improvement:** Add a short help or FAQ link for booking status, response deadlines, and what happens after a guide accepts. Keep guidance close to the action it explains.

---

## Conclusion

The screenshot review indicates that the interface communicates booking status and key trip details well. Prioritize actionable date-availability errors, clear request cancellation or correction paths, and contextual help. Recheck these changes with the live interface and a short task-based review with representative users.
