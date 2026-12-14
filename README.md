# Move Together – Inclusive Activity Toolkit

Move Together is a responsive, browser-based toolkit that encourages students in Grades 1–10 to take part in inclusive physical activities. It focuses on participation, teamwork and adapting activities to different needs.

## Activities

| Grade group | Activity | How to play | Adaptations |
|---|---|---|---|
| Grades 1–3 | Balloon Keep-Up | Keep a balloon in the air by gently tapping it. | Use a light balloon and allow seated participation. |
| Grades 4–6 | Target Toss | Toss or roll a soft ball towards a target. | Adjust the distance, use larger targets, and allow rolling or support. |
| Grades 7–10 | Team Challenge | Complete a group movement challenge together. | Adjust movement and speed; give every team member a role. |

## Website features

- Navigation links to Home, Activities, Effort Record and Student Voice.
- Three activity cards with instructions, materials, adaptations and inclusion guidance.
- Effort Record form for grade, participation, personal improvement and teamwork.
- Anonymous Student Voice form for feelings, enjoyment and suggestions.
- Responsive layout for desktop and smaller screens.
- Keyboard focus styles, labelled form fields, and status messages for form submissions.

## Forms and data handling

The forms are functional as a **local browser demo**. Submissions are saved using the browser's localStorage on the current device and browser. Entries can be displayed again when the page is reopened in that same browser.

**Important limitations:**
- Data is not sent to a teacher, school, database or server.
- Data is not automatically shared between devices or browsers.
- Clearing browser site data may remove saved entries.
- The Student Voice form does not ask for a name, but local feedback is still visible to anyone using that browser profile.
- A production deployment that collects student information needs an approved backend, access controls, privacy notice and appropriate school/guardian consent.

## Adaptations and inclusion

The activities provide different ways to participate:
- Balloon Keep-Up: a light balloon and seated participation.
- Target Toss: adjustable distance, larger targets, throwing or rolling, and support.
- Team Challenge: adjustable speed and movement with a meaningful role for each team member.

Teachers should choose adaptations based on the needs and comfort of the students taking part.

## Run locally

1. Download or clone this repository.
2. Open index.html in a modern web browser.
3. Try each activity section and submit test entries in both forms.
4. Refresh the page in the same browser to check that local demo entries remain.

No build tools or package installation are required.

## Testing checklist

- [ ] Open the page on desktop and check all navigation links.
- [ ] Submit a valid Effort Record and verify that it appears below the form.
- [ ] Refresh the page and verify the local record remains.
- [ ] Submit anonymous feedback and verify it appears below the form.
- [ ] Check the page at a narrow mobile viewport; confirm cards stack and forms fit the screen.
- [ ] Test keyboard navigation and visible focus outlines.
- [ ] Test in the browsers/devices used for the final submission and capture genuine screenshots.

Do not mark the checklist complete until each test has actually been performed.

## Technology

- HTML5
- CSS3 (Grid, Flexbox and media queries)
- Vanilla JavaScript
- Browser localStorage

## Contribution and project evidence

The website implementation is maintained in this repository. For an academic submission, attach genuine evidence such as:
- Screenshots of the three activity sections.
- Desktop and mobile screenshots from actual browser testing.
- Screenshots of successful form submissions.
- The GitHub pull request and commit history showing the changes.

Pull request: https://github.com/adityahandi471-hub/aditya-website/pull/3
