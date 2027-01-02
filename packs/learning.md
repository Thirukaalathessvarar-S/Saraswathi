---
name: saraswathi-learning
description: Saraswathi pack for learning screens: lessons, quizzes, exams, assignments, certificates and a course page for someone who has joined. Load it with the core SKILL.md, never alone.
---

# Saraswathi learning pack

These rules add to the core SKILL.md for learning screens. Everything in the core still holds, and the core's clash order still decides when rules clash.

## Focus page

- **R31** The main menu, footer and banners go away; a slim top bar keeps the title, a Back button and progress. The sidebar swaps its menu for the item's outline. The top bar always shows progress. Under 768px the title may stay on one line, cut short with an ellipsis, only when the full title also shows in the page itself (for example as the heading above 'Question 1 of 4'). From 768px up it follows R99 and wraps to two lines before it is cut. A tap that shows the full title may stay, but it never counts as the only way to read it. The clock beside it uses R107's short form, so the title keeps its room.
  Sources: Saraswathi round 7 judges (quiz-run title cut at 768 and 320 with the full title nowhere else on the page); GitHub Primer, Truncation (https://primer.style/accessibility/patterns/truncation): "For multiple truncated strings with unique text, offer a way for users to read the entire string"; R99's sources (W3C 1.4.10 Reflow: "without loss of information or functionality").
- **R32** The outline marks each finished part with a check mark and shows a done count.
- **R34** Each outline group shows done/total and its time (2/5 · 4.4 min); each part shows its own length.
- **R33** There is one clear way to the next part: a Next button or auto-play.

## Quiz

- **R43** The quiz or exam name and the item it belongs to sit at the top.
- **R36** The user's position shows, for example "Question 1 of 5", with a progress bar or numbered steps.
- **R44** One question per screen, with Next to move on.
- **R38** Each answer is a full-width row, clickable anywhere, with one clear Next button below.
- **R45** Answer options carry letters (A, B, C).
- **R46** The chosen answer is clearly highlighted before moving on.
- **R88** Quiz answers save on their own, with a small "saved" note (as R51 does for exams).
  Sources: Canvas forum "quiz progress not saved on resume"; Canvas forum "changes not saved"; Capterra Blackboard p7; W3C "Avoid data loss and timeouts" (https://www.w3.org/WAI/WCAG2/supplemental/patterns/o4p09-data-loss/).
- **R37** A time limit shows as a countdown near the question, in the normal text colour with a clock icon. In the last 5 minutes it turns R93's red, keeping the clock icon and "x min left", and a short notice tells the user once that 5 minutes are left.
  Sources: Saraswathi round 3 audit (R37 and R93 disagreed); Moodle forum, "Could we make the quiz timer better?" (https://moodle.org/mod/forum/discuss.php?d=312165): today the colour changes only "for the final 15 seconds", with a change "With 5 minutes to go" proposed; Canvas idea (https://community.canvaslms.com/t5/Canvas-Ideas/New-Quizzes-Improve-the-warning-when-a-student-is-running-out-of/idi-p/405506): Canvas New Quizzes warns at 60, 5 and 1 minutes left.
- **R39** The result page opens with a summary: correct count, wrong count, total score.
- **R40** Each answer can be reviewed afterwards by the learner, right in green and wrong in red. Only after the last try is used or results are published. Before that, show the score only.
- **R47** Each reviewed question shows the learner the points earned (3/3) beside a Correct or Incorrect tag. Only after the last try is used or results are published. Before that, show the score only.

## Exam

- **R55** In the exam list, each exam shows whether it is open, upcoming or closed, with its open or due date.
- **R56** Each exam shows its size up front: number of questions, and points or pass mark.
- **R57** Only open exams get a Start button; an upcoming one shows when it opens instead.
- **R48** Before starting, the page shows the time limit, attempts allowed, and open and close times.
- **R49** One clear Start button; the timer begins only after the user presses it.
- **R50** During the exam, a side question list or grid lets the user jump to any question and see which are answered. Each question in the grid shows one of three states that never look alike: the current one has a thicker border (not only a fill, see R100), an answered one has a tick, and an unanswered one is empty. The current one keeps its border after it is answered, so it shows both.
  Sources (added sentences): Saraswathi round 5 judges; Moodle docs, Using quiz (https://docs.moodle.org/en/Using_quiz): "Questions on the current page are shown with a thicker border"; D2L Brightspace student quiz guide (https://services.metrostate.edu/TDClient/1839/Portal/KB/ArticleDet?ID=143477): "the dashes in the tile will change to a check mark", "indicating that you have answered the question"; Canvas student guide, New Quizzes (https://community.canvaslms.com/docs/DOC-15032-4212780623): "Answered questions are highlighted in blue text" and "Unanswered questions are indicated by white text".
- **R51** Answers save on their own, with a small "saved" note.
- **R52** Before the final submit, a summary shows each question's status and lets the user go back.
- **R53** The result page lists past attempts with score and time taken.
- **R54** It says how many attempts are left, with a clear Retake button. Retake goes straight to the start confirmation, not back to the item page.

## Assignments

- **R41** Each assignment shows its due date clearly, ideally with time left ("3 days remaining").
- **R89** After a submit, show "Submitted" with the date, time, item and assignment name, plus the file list.
  Sources: Canvas idea "submission confirmation email"; Canvas forum "submission verification"; Capterra Canvas p2.
- **R91** On a graded assignment, the grade and the teacher's feedback sit at the top.
  Sources: Capterra Canvas p1; Capterra Moodle p1 (page's AI summary); Miami Student column; George Mason student LMS survey (336 students).
- **R127** Two deadlines on one item say how they relate. When an item has a due date and a later last date (a late hand-in window or cut-off), both sit together by the due date, and plain words say what each one means: "Due 3 Jan, 9:00 am. Late hand-ins accepted until 5 Jan, 9:00 am", plus what late costs if anything (marked late, a penalty). Never a bare second date under another name. Both dates show above the Hand in button at every width.
  Sources: Saraswathi round 7 judges (both: "Due" and "Last date" with no explanation; at 768 and below "Last date" sits under Hand in); Moodle docs, Adding/editing an assignment (https://docs.moodle.org/405/en/Adding/editing_an_assignment): due date, "Submissions are still allowed after this date but will be marked as late", cut-off date, "After this date, the submit button will be hidden, and students will not be able to submit"; Canvas guide, Due dates and availability dates (https://community.canvaslms.com/docs/DOC-2628): "Student assignments submitted after the due date will be marked as late in the Gradebook", and the Until date is "the date and time when students can no longer submit the assignment."

## Certificates

- **R74** Certificates have their own page or tab inside the user's area.
- **R75** Each certificate has Download and Print.
- **R76** Each certificate has Share (for example add to LinkedIn).

## Course state

- **R108** An item page follows the user's state: before joining, joined, and finished or passed. Once joined, the selling parts (price, "Watch preview", "try before you join") give way to the user's progress and each part's own link, and the main button becomes "Continue" (R103). Once finished or passed, the page opens on the result (for example "Passed, 80%") with one button to see it; "before you start" content and "Open now" no longer show.
  Sources: Saraswathi round 4 audit (C3, E3); Coursera learner guide, University of Toronto (https://onlinelearning.utoronto.ca/wp-content/uploads/2020/05/Coursera-Learner-Guide-2020-SGS.pdf): "After enrolling, the button changes to say 'Go To Course'"; Canvas student guide, quiz results (https://community.instructure.com/en/instructure/kb/articles/661360-unknown): after a submit the quiz page shows "The Attempt History table includes the points and score earned for each attempt", with a "View Results" button.
- **R122** A course the user has joined shows their place in its outline. Each lesson shows done (a tick) or not done (an empty circle). The next lesson is marked "Up next", and the main button names it ("Continue: Cleaning messy data"). Quizzes, assignments and exams sit in the outline in their place, each with its state (open, handed in, passed with score, locked with R104's reason), so the course page is the one place to see everything still to do. Read the student's own lesson list for this, not the public one, which has no progress.
  Sources: Saraswathi round 5 judges; Canvas guide, module requirements, University of Illinois (https://answers.uillinois.edu/153195): completed items show "green check marks", incomplete ones "empty circles", and the requirement area "visually displays progress within the module"; Moodle docs, Using activity completion (https://docs.moodle.org/en/Using_Activity_completion): "The completed activities display as a green circle"; Coursera blog, New progress tracking features (https://blog.coursera.org/new-progress-tracking-features-on-coursera): "We've highlighted the video lecture, reading, or assignment that we recommend you complete next", with a "week-by-week summary of the content and assignments that you need to complete each week".

## When rules clash in this pack

- **R31 focus page hides the menu and footer vs digital-copy C14 (a page never renders or hides Header, Footer or `<main>`):** digital-copy wins on how. Put focus pages under their own route layout in `src/layout/` that places only the slim top bar and the outline sidebar around `<Outlet>`.
- **R40, R47 vs core R156:** no clash. "Only after the last try is used or results are published" limits what the learner sees; the person marking always sees the whole answer (R156).
- **R37 countdown and R40 green and red answers:** the countdown is the normal text colour until its last 5 minutes, then R93's red (R93 wins). Green is the site's own success colour; if it has none, use the closest palette colour and say so in the report.
- **R50 current-question mark vs digital-copy (no `aria-*` or `role`):** digital-copy wins. The current question can't carry `aria-current`; the mark is visual only (border plus tick). Say so in the report.
- **R31 one-line title vs R99 two lines:** no clash. Under 768px the focus top bar is the one place a name may be cut to one line, and only when the full title also shows in the page itself; from 768px up R99 holds.
- **R127 two deadlines vs digital-copy and the palette:** no clash. The dates follow R126 and C27. A late window is a status, so its words carry the meaning; no red unless the item is late (R114).
- **R31 vs digital-copy:** no new clash. The full title in the page body is a normal heading in the focus page's own section.
