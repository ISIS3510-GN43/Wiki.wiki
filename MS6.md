# Value Proposition

College students waste a lot of time and mental energy because schedules are scattered and hard to coordinate. They end up juggling screenshots, long chat threads, and constant checks of the university portal just to confirm classroom numbers, figure out when friends are actually free, or coordinate team meetings.

On top of that, many students track grades and weighted percentages manually and have to recalculate them every time they want to know how much they need to pass or achieve a certain grade. This makes it easy to miscalculate and adds stress during the semester. As a result, planning becomes slow, error-prone, and frustrating, even for simple things like meeting for lunch or finding a study spot.

## The App’s Value Proposition

The app centralizes and simplifies students’ academic lives on a single platform, reducing wasted time and the mental load associated with semester organization.

It provides:

- A clear and shareable schedule builder
- Instant comparison of free time with friends to find overlapping availability (with permission-based sharing)
- An academic progress tracking system
- A **"What Do I Need to Pass?"** calculator to reduce manual mistakes

By integrating planning, social coordination, and grade management into an intuitive and private experience, the app helps students make informed decisions, get organized faster, and focus on improving their academic performance.
# UI/UX Design

## Colour Palette and Rationale

### Color System

- **Primary background:** `#FFFFFF` (pure white)
- **Primary text:** `#000000` (black)
- **Secondary text:** dark gray (`#333333–#555555` range)
- **Structure:** neutral grays only (borders, dividers, chips, skeleton loading blocks)
- **Accent color:** blue only (system-style blue similar to `#0078D4`)
<img width="1912" height="429" alt="download" src="https://github.com/user-attachments/assets/ba9e1412-2d8c-4836-9dcb-4a095c530bf3" />


### Rules

- Blue is used only for interactive elements, highlights, active states, and key indicators.
- No gradients.
- No decorative color usage.
- Flat design, minimal shadows (if any), strict grid alignment, 8pt spacing rhythm.

### How This Fits the App

- The UI stays calm and content-first (schedule blocks, friend availability, grades, and study spaces are the focus).
- High contrast by default (black on white + dark gray secondary) for accessibility (WCAG AA minimum).
- We keep **“blue = action”** consistent across the whole app (buttons, links, active tabs, selected states).

### Class Colors (Decision)

- Blue is the only UI accent, but class colors are allowed as user-chosen labels for schedule blocks (not decorative UI color).



## Fonts

### Typography

- **Font family:** System font (SF Pro on iOS / equivalent system sans-serif on Android).
- Strong hierarchy using size and weight, not color.
- Large bold section headers.
- Blue only for links, active tabs, and primary buttons.

<img width="243" height="674" alt="{DCF104E9-C56E-4020-A39F-8DBF3C815AEA}" src="https://github.com/user-attachments/assets/1ade4dcb-684f-4abf-9a17-565dd1ee626b" />


## Icons and Images

### Icons

- Single-style, minimal, consistent.
- No multicolor icons.
- Blue only for active/interactive states (active tab, primary actions).
- Inactive stays black/dark gray.

### Images

- No colorful illustrations.
- Calm, structured, academic productivity aesthetic.

## UI Prototype

### Screens Covered in the Current Prototype 

- **Onboarding:** white background, large black headline, short gray description, primary blue, secondary text button.
- **Schedule:** calendar view with strict alignment, black time labels, class blocks with room/building visible, selected day highlighted in blue, blue FAB for adding classes.
- **Add/Edit class:** full-screen form, black labels, blue toggles/switches, blue primary **“Save”** button, minimal light-gray separators, class color selector.
- **Friends:** flat vertical list, **“Available now”** section, blue indicator for **“free now”**, **“Find common time”** as primary blue button.
- **Grades:** course cards on white, large black percentage, thin blue progress bar, table-style assignment list, target grade section with blue slider/highlights.
- **Study spaces:** list layout, outlined chips (gray border), availability emphasized with blue (no green/red), blue **“Check in”** button, waitlist action.

### States to Include

- Loading skeleton (light gray blocks).
- Empty states with strong black headline + blue CTA.
- Error state with minimal icon + black message + blue retry button.
- Offline banner as a thin blue strip at the top.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e89f1158-f5e6-484a-96fe-1d3f748a9c03" alt="Onboarding screen" width="180" />
  <img src="https://github.com/user-attachments/assets/9d2e6ad7-0481-406a-97da-94fa6eb51ac7" alt="Schedule screen" width="180" />
  <img src="https://github.com/user-attachments/assets/0332050a-8226-49e3-824d-0cd9821c3176" alt="Add/Edit class screen" width="180" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/5258821e-1be7-471f-9104-9cfed0fb661d" alt="Friends screen" width="180" />
  <img src="https://github.com/user-attachments/assets/b38c481f-c5cb-40c4-9c13-1ffcc1752b02" alt="Grades screen" width="180" />
  <img src="https://github.com/user-attachments/assets/6a71658a-f7fa-4b8f-95a3-496b5d1add5a" alt="Study spaces screen" width="180" />
</p>




## Navigational Patterns

### Bottom Navigation (4 Tabs)

- Schedule
- Friends
- Grades
- Study

### Active Tab

- Blue icon + blue label

### Inactive Tabs

- Black or dark gray

### Navigation Logic

- Tabs are task-based (core flows), not “misc”.
- Settings is not a tab. It is accessed from Profile / gear entry point.  
**[FALTA DATO: exact placement of Settings: top-right gear per tab

### Creation Patterns

- Contextual FAB in Schedule for adding a class (fast entry).
- Other tabs keep actions in-line (buttons, headers) to reduce noise.