# Design rules draft (built with Eswar, one reference image at a time)
Started 2026-12-30 on a voice call. His words are quoted; rules are worded from them.

## Image 1: Student admin panel > Home > edudash-student-dashboard.png
- His words: "I like the fact that so header and main content don't have the same background at all... a header is something that have to be like separate among the main content. It shouldn't be with the main content color. This is one rule that Claude literally broke. So my mentor got disappointed with this same color."
- R1: The header and the main content never share a background colour. The header must stand visibly apart from the page body.

## How we work (his words 07:57 UTC: "this could take a long time. So you memorize every rule. And follow the optimized way to collaborate with me.")
- Per image: I list 3-4 candidate rules; he says keep, drop or change. Only kept ones become rules.
- His words 08:09: "While you are saying the file name, make sure to say it path also." = always give the full Drive path (LMS Assets > folder > subfolder > file).
- Image 1: he said "Keep." (08:00 UTC) to all four, so:
  - R2: The sidebar, header and page body each get their own background.
  - R3: A stat tile shows an icon, a small label and one big number.
  - R4: Statuses (Completed, In progress, etc.) sit in coloured pills, never plain text.
  - R5: All cards share one corner radius and one gap size across the page.

## Image 2: Student admin panel > Home > histudy-student-dashboard.png
- C1 changed by him (08:05 UTC): "student going to upload their one profile pic, so but the high study student dashboard has two pic, one with the avatar pic, and another it is some casual no background pic... the casual no background pic is not possible with the day-to-day production application."
  - R6: A welcome banner may show the student's name, counts and their one uploaded profile photo only; no second cut-out or decorative person photo.
  - R7 (general, from his point): Copy only images the real app can fill with real user data; drop demo-only pictures from a reference.
- Still pending: C2 tall centred stat cards: round icon, big number, small uppercase label; C3 each stat card its own soft tint; C4 side menu inside its own card with thin dividers.

## Scope correction (his words 08:07 UTC)
"A skill file should be general for every dashboard... Any kind of dashboard, take an example, some pharmacy, inventory, store... we are giving a friendly UI. That's our whole. So the every UI Cloud make is kind of like artificial. So it don't attracts people... repulsive energy... negligence energy... sack energy... The goal is it's just not for LMS itself. It's for general dashboard purpose... I think you are catching too much."
- So: rules must apply to any dashboard; goal = friendly, warm, cared-for UI, not artificial. Pick fewer, bigger points per image.
- Reworded so far (general): R1 header never shares main content background. R2 sidebar, header, body each own background. R3 stat tile = icon + small label + one big number. R4 statuses in coloured pills, not plain text. R5 one corner radius and one gap size for all cards. R6 a welcome area uses only the user's own uploaded photo, no second decorative person photo. R7 copy only images the real app can fill with real data.
- HiStudy candidates replaced (pending): C1 personal welcome at top, greeting the user by name with their own photo; C2 each key number in its own soft-tinted card so the page feels lively, not grey and flat. (Old C2-C4 dropped as too detailed.)
- HiStudy: he said "Yeah, keep that." (08:08 UTC):
  - R8: A personal welcome at the top greets the user by name with their own photo.
  - R9: Each key number sits in its own soft-tinted card so the page feels lively, not grey and flat.

## Image 3: Student admin panel > Home > vuexy-academy-dashboard-1.png
- Candidates (pending): C1 welcome speaks like a person with a friendly line about the user's progress, not just a title; C2 each colour means one thing and the same colour is used for its icon, number and chart bar; C3 a small trend badge (e.g. +18.4%) shows if a number goes up or down.
- Vuexy 1: he said "Keep" (08:11 UTC) after confirming all three ("this was nice finding you did that. That was super awesome." recorded):
  - R10: The welcome speaks like a person, with a friendly line about the user's progress, not just a title.
  - R11: Each colour means one thing, used for that item's icon, number and chart bar alike.
  - R12: A small trend badge (e.g. +18.4%) shows whether a key number is going up or down.

## Image 4: LMS Assets > Student admin panel > Home > vuexy-academy-dashboard-2.png
- Candidates (pending): C1 every list item gets a small icon in its own tinted square, lists never bare text; C2 progress = bar or ring with the number beside it (89% + 89/100); C3 an upcoming event card shows date and duration each with an icon, plus one clear action button.
- Vuexy 2: he said "yeah, keep" (08:13 UTC):
  - R13: Every list item gets a small icon in its own tinted square; lists never read as bare text.
  - R14: Progress shows as a bar or ring with the number beside it (89% + 89/100).
  - R15: An upcoming event card shows date and duration each with an icon, plus one clear action button.
(Home folder done.)

## Image 5: LMS Assets > Student admin panel > Courses > histudy-courses-1.png
- Candidates (pending): C1 page title with a small count badge ("30 Courses") and one friendly line under it; C2 one toolbar row: grid/list view, result count, search, filter; C3 item card = picture, title, small meta with icons (lessons, students).
- C2 changed by him (08:16 UTC): "No need for grid or list." -> R16: One toolbar row holds the result count, search and filter; no grid/list view toggle.
- C1 and C3 still pending.
- C1 and C3 kept: he said "Yeah, do that." (08:17 UTC):
  - R17: A page title carries a small count badge (e.g. "30 Courses") and one friendly line under it.
  - R18: An item card has a picture, a title and small meta with icons (e.g. lessons, students).

## Image 6: LMS Assets > Student admin panel > Courses > histudy-courses-2.png
- Candidates (pending): C1 card footer shows who it belongs to with a small avatar and its category; C2 bottom row: key value left (price/"Free"), one action right; C3 one "Load more" button at the end instead of page numbers; C4 cards in a row share one height so footers line up (this reference breaks it).
- Image 6 all dropped. His words 08:19 UTC: "I think you are overthinking with the card part. That card, footer, everything. So that just depends." -> no rules about card internals (footer, price row, card heights). Note: R18 (card = picture, title, icon meta) may also be too detailed; confirm at review.

## Image 7: LMS Assets > Student admin panel > My courses > educrat-my-courses.png
- Candidates (pending): C1 simple tabs above a list split it by status (All, Finished, Not started); C2 active sidebar item is a solid filled pill.
- Image 6 revisit (his words 08:21 UTC): "not everything had to made a load mode... if we are have to redirecting to other page, then we can possibly use load mode. Otherwise, we can use the pages option."
  - R19: Long lists use page numbers by default; "Load more" only where the user opens an item on another page and comes back (my reading of his words, told to him 08:21).
  - R20: Cards side by side in a row share one height so they line up. He said "Keep." (08:22 UTC).
- Image 7 candidates still pending.
- Image 7: he said "Yes, super." (08:24 UTC):
  - R21: Simple tabs above a list split it by status (e.g. All, Finished, Not started). Use tabs for a few peer views people switch between often; use a filter when options are many or users combine them. Source: Material Design (m1.material.io/components/tabs.html): "Fixed tabs should be used with a limited number of tabs"; "Scrollable tabs should be used when there are many or a variable number of tabs." No exact count given there.
  - R22: The active sidebar item is a solid filled pill so the user always knows where they are.

## Image 8: LMS Assets > Student admin panel > My courses > vuexy-my-courses-1.png
- Candidates (pending): C1 each section header = title + one short summary line ("6 courses in total"); C2 a simple "Hide completed" switch clears finished items; C3 small coloured tags mark an item's type (Web, SEO) for scanning.
- Image 8 result (08:29 UTC): his words "my courses one is not nice at all." All three candidates DROPPED. Vuexy My courses page not a good reference.
## Image 9: My courses > vuexy-my-courses-2.png = bottom of the same Vuexy page; its useful bits (progress bar, page numbers) already in R14/R19. Proposed skipping; awaiting his answer.
- Image 9 result (08:30 UTC): his words "you don't have much thing to inspect" = skipped.
## Image 10: LMS Assets > Student admin panel > Course overview > histudy-course-overview-1.png
- Candidates (pending): C1 detail page opens with soft-tinted hero band (title, short intro, key facts like rating/author); C2 side card stays in view with preview + one main action; C3 breadcrumb above the title.
- 08:31 UTC from vuexy-my-courses-1/2 (his words): "every card should have that review thing with how many people have reviewed it. So it's like a must thing UI from a card." (e-commerce buyer, student, medical user alike)
  - R23: Every item card a user might buy or choose shows its star rating plus the number of reviews (e.g. 4.7 ★ (34)).
- 08:33 UTC his words: "take that as a single product page and provide those findings once again" (findings like his R23: general buyer-side, good-story ones). Earlier 3 candidates replaced by:
  - C1 rating + review count right under the title; C2 discount = old price struck through beside new; C3 one filled main button + second action outlined; C4 short trust line under buttons (money-back guarantee / last updated).
- 08:34 UTC his words "Yeah, this rule is good." = all four kept (single product/item page):
  - R24: Rating + review count sit right under the title, before the description.
  - R25: A discounted price shows the old price struck through beside the new one.
  - R26: One filled main button (e.g. Add to cart); the second action is a plain outlined button.
  - R27: A short trust line sits under the buttons (money-back guarantee, last updated date).
## Image 11: LMS Assets > Student admin panel > Course overview > histudy-course-overview-2.png (as product page)
- Candidates (pending): C1 key facts beside the buy button as label/value list (level, language, duration); C2 tabs under main media split About / Contents / Reviews; C3 a help option (call/chat) near the buy card.
- 08:37-08:38 UTC (voice assistant, his ask "You go along with the production side"): revised Image 11 candidates told to him: C1 keep key facts beside buy button (Udemy/Amazon); C2 change tabs to stacked sections About/Contents/Reviews, optional sticky jump links (Baymard: tabbed content often missed); C3 help button only for pricey/complex items. Not yet approved.
- 08:38 UTC his words "Provide revised rules right now. I will review it." -> posted grouped list of R1-R27 (renumbered by group in chat, 1-27) for review.
- 08:39 UTC his words "that's a three rule is good. You can keep that." (the three revised Image 11 points):
  - R28: Key facts sit beside the buy/main button as a short label and value list (e.g. level, language, duration).
  - R29: Item details go as stacked sections down one page (About, Contents, Reviews), optional sticky jump links; nothing hidden in tabs.
  - R30: A call or chat help button near the buy card, only for costly or complex items.
## Image 12: LMS Assets > Student admin panel > Lessons > educrat-lesson-page.png (as any focused work page)
- Candidates (pending): C1 focus page = slim top bar with item title + clear Back button instead of full menu; C2 side list of parts in folding groups with search on top; C3 long text shows a few lines + Show more.
- 08:42 UTC his words: "since this is important focused work... follow up the production sites. So yeah, go research on it." Revised Image 12 candidates (pending):
  - C1 hide main menu/footer/banners; slim top bar with title, Back button, progress. Sources: LifterLMS focus mode (lifterlms.com/docs/focus-mode/: "removes many of the standard website elements that can distract learners"; sidebar keeps the syllabus); Baymard enclosed checkout (baymard.com/guidelines/606-enclosed-checkout-design: users distracted by "dominant noncheckout elements such as the main site navigation").
  - C2 side outline of parts with a check mark on each finished part + done count. Source: Udemy course player help (support.udemy.com/hc/en-us/sections/206457187): curriculum sidebar, checkmark beside completed lectures, "Your progress".
  - C3 one clear way to the next part (Next button / autoplay). Source: Udemy autoplay on by default.
  - Dropped: search box, Show more (no production backing found).
- 08:45 UTC his words "Follow that." then "Yeah, keep." (focus page: main sidebar menu items disappear, sidebar shows only the outline):
  - R31: A focused work page hides the main menu, footer and banners; a slim top bar keeps the title, a Back button and progress. The sidebar swaps its menu for the item's outline.
  - R32: The side outline marks each finished part with a check mark and shows a done count.
  - R33: One clear way to the next part (Next button or auto-play of the next one).
## Image 13 (last): LMS Assets > Student admin panel > Lessons > vuexy-course-player.png
- Candidates (pending): C1 each outline group shows done/total and its time (2/5 · 4.4 min), each part its own length; C2 key facts block gives each fact a small icon.
- 09:49 UTC his words "Yeah, that's good." (Image 13 kept):
  - R34: Each group in a side outline shows done/total and its time (2/5 · 4.4 min); each part shows its own length.
  - R35: A key facts block gives each fact a small icon (level, students, language).
- Student admin panel folder done (13 images). His question "are we sure making this the last image?" -> offered: ThemeForest LMS references folder (Drive id 1236x6IUONQ0AcXwO0g4th845aiU9ub79, local /mnt/project-files/lms/themeforest-refs/) or new refs for tables/forms/empty states. Awaiting choice.
- 09:49 UTC his words: "get the reference image for quiz exams assignment from Team Forest itself. So then we repeat the same cycle." -> sent round two to collection thread cmsg_01DDxyR6Fo8fGxw5UuuSMufmADfZkcGp4cfMGhFFRa6HCT (task u6dbb6e7f1449761bb1814b81be0d5e5a): Quiz/Exam/Assignments subfolders in Drive Student admin panel. Then same image-by-image cycle.
## Round 2 (09:53 UTC): 6 new refs in Drive Student admin panel > Quiz, Exam, Assignments (no open demo of a student sitting an exam).
## Image 14: LMS Assets > Student admin panel > Quiz > educrat-quiz-1.png (as any step-by-step form/test)
- Candidates (pending): C1 side panel with numbered jump buttons, progress bar, one Finish button; C2 each question shows its status and marks; C3 Flag button to come back to a question.
- 09:53 UTC his words: "you are only taking quizzes from one site. So we can't just trust that educart site... at least two are what we need." -> NEW WORKING RULE: a rule needs backing from at least two sites.
- 09:58 round 3: Quiz now Educrat + Geeks + Eduport; Exam + Geeks timed test; no second Assignments source.
## Image 14 revised (Quiz folder, 3 sites) candidates (pending):
  - C1 show position: "Question 1 of 5" + progress bar or numbered steps (all 3).
  - C2 time limit = red countdown near the question (Geeks, Eduport).
  - C3 each answer = full-width clickable row, one clear Next button below (Geeks, Eduport).
  - Dropped: Flag button, status/marks line (Educrat only).
- 10:03 UTC his words "Yeah... this what apply." = Quiz points kept:
  - R36: Show the user's position, e.g. "Question 1 of 5", with a progress bar or numbered steps. (Educrat, Geeks, Eduport)
  - R37: A time limit shows as a red countdown near the question. (Geeks, Eduport)
  - R38: Each answer is a full-width row clickable anywhere, with one clear Next button below. (Geeks, Eduport)
- Quiz result page: only Geeks has one -> asked collection thread for a second source (and a second Assignments source) before reviewing.
- 10:07 round 4: Dreams LMS added quiz result + answer review and assignment list. Quiz result = Geeks + Dreams; Assignments = Educrat + Dreams.
## Image 15: Quiz result pages (geeks-quiz-result.png + dreamslms-quiz-result.png / dreamslms-answer-review.png)
- Candidates (pending, both sites share): C1 result page opens with summary: correct count, wrong count, total score; C2 each answer reviewable after, right in green, wrong in red.
- Single-site, not proposed: pass/fail badge + pass mark, retry button (Dreams only); filter by result (Geeks only).
- 10:09 UTC his word "Keep" (quiz results, Geeks + Dreams):
  - R39: A result page opens with a summary: correct count, wrong count, total score.
  - R40: Each answer can be reviewed after, right in green, wrong in red.
## Image 16: Assignments (educrat-assignment.png + dreamslms-assignment-list.png)
- Candidates (pending, both share): C1 each assignment shows its due date clearly (Dreams adds time left); C2 summary of counts by status (pending/submitted/graded). Note: Educrat page looks teacher-side.
- 10:34 UTC his words "Yeah, you can keep that." (assignments, Educrat + Dreams):
  - R41: Each assignment shows its due date clearly, ideally with time left ("3 days remaining").
  - R42: A summary shows counts by status (pending, submitted, graded).
- His words: "we need more points for more rules for quizzes too. So go ahead with another quiz image." All quiz images used. Proposed from review pages (Geeks + Dreams): C1 each reviewed question shows points earned (3/3) beside a Correct/Incorrect tag. Dreams-only (not proposed): Your answer/Correct answer labels, explanation per question. Asked collection thread for round 5 quiz screens (start page, question types, submit confirm, review with explanation from a 2nd site).
- 10:35 UTC his words "Stop the browser." -> round 5 search stopped, browser closed; it had only begun searching (nothing new saved). Resume only on his word.
- 10:35 UTC his words: "do the findings in existing quiz among the Google Drive." Candidates from existing 7 quiz images (pending, each 2+ sites):
  - C1 quiz name + course at top (Educrat, Geeks, Eduport)
  - C2 one question per screen with Next (Geeks, Eduport)
  - C3 answer options lettered A, B, C (Educrat, Dreams)
  - C4 chosen answer clearly highlighted (Educrat, Dreams)
  - C5 each reviewed question shows points earned (3/3) beside Correct/Incorrect tag (Geeks, Dreams)
- 10:36 UTC his word "keep" (all five):
  - R43: The quiz name and its course sit at the top. (Educrat, Geeks, Eduport)
  - R44: One question per screen, with Next to move on. (Geeks, Eduport)
  - R45: Answer options carry letters (A, B, C). (Educrat, Dreams)
  - R46: The chosen answer is clearly highlighted before moving on. (Educrat, Dreams)
  - R47: Each reviewed question shows points earned (3/3) beside a Correct/Incorrect tag. (Geeks, Dreams)
- Total kept: 47. Exam folder has no new student screens (Edudash admin views; Geeks timed test = quiz). Asked: draft skill now or search exam screens first.
- 10:37 UTC his words "real student exams clean first" = search real student exam screens before drafting. Collection thread resumed with exam focus (list, start page, taking, submit, result; 2+ sites each).
- 10:44 round 5: Canvas (Instructure student guide) + Moodle (Univ. of Kent exam guide) exam screens in Exam folder: start page, taking, submit, result; exam list Canvas only.
## Image 17: Exam start pages (canvas-exam-start-instructions.png + moodle-kent-exam-start.png; taking: canvas-exam-taking-timer.png + moodle-kent-exam-question-navigation.png)
- Candidates (pending, both share): C1 start page shows time limit, attempts allowed, open/close times; C2 one clear Start button, timer begins only after press; C3 during exam, a side question list/grid to jump and see answered ones.
- 10:45 UTC his words "Yeah, that's it." (exam start/taking, Canvas + Moodle):
  - R48: Before starting, show time limit, attempts allowed, and open/close times.
  - R49: One clear Start button; the timer begins only after the user presses it.
  - R50: During the exam, a side question list/grid lets the user jump to any question and see which are answered.
- His words (10:45, saved): "we need to focus on this exam page more too... find some findings on some production approach."
## Image 18: Exam submit + result (moodle-kent-exam-submit-confirmation.png, canvas-exam-submit-button.png, canvas-exam-result.png, dreamslms-quiz-result.png)
- Candidates (pending): C1 answers auto-save with a small "saved" note (Canvas, Moodle); C2 before final submit, summary of each question's status + go back (Moodle full, Canvas list beside Submit); C3 result lists past attempts with score and time (Canvas, Dreams); C4 attempts left shown with a clear Retake button (Canvas, Dreams).
- 10:46 UTC his word "Keep" (exam submit + result):
  - R51: Answers save on their own, with a small "saved" note. (Canvas, Moodle)
  - R52: Before the final submit, a summary shows each question's status and lets the user go back. (Moodle, Canvas)
  - R53: The result page lists past attempts with score and time taken. (Canvas, Dreams)
  - R54: It says how many attempts are left, with a clear Retake button. (Canvas, Dreams)
- Total 54. Exam list only Canvas (not proposed). Asked: draft the skill now?
- 10:53 UTC his words "Okay. Exam list it is." -> asked collection thread for a 2nd student exam list (only Canvas so far).
- 10:54 round 6: Dreams LMS exam list (cards + summary) added; exam list = Canvas + Dreams.
## Image 19: Exam list (canvas-exam-list.png + dreamslms-exam-list-cards.png)
- Candidates (pending, both share): C1 each exam shows open/upcoming/closed with its open or due date; C2 each exam shows its size up front (questions, points or pass mark); C3 only open exams get Start; upcoming ones show when they open instead.
- 10:55 UTC his word "Keep." (exam list, Canvas + Dreams):
  - R55: Each exam shows whether it's open, upcoming or closed, with its open or due date.
  - R56: Each exam shows its size up front: number of questions and points or pass mark.
  - R57: Only open exams get a Start button; an upcoming one shows when it opens instead.
- Total 57; every student screen in Drive covered. Asked: draft the skill now?
- 10:56 UTC his words "now we cover for notification" (he skipped it Dec 29; now wants it) -> round 7 collection: bell dropdown, notifications page, settings; 2+ sites each.
- 11:01 round 7: Notifications folder (8): bell dropdown Vuexy/Geeks/Moodle; settings Vuexy/Geeks/Moodle; full page Dreams LMS + GitHub piece. No full page with tabs/filters.
## Image 20: Notifications bell dropdowns (vuexy-, geeks-, moodle-bell-dropdown.png)
- Candidates (pending): C1 bell shows unread count (badge or "8 New") (Vuexy, Moodle); C2 each item = photo/icon + one line + time ago (all 3); C3 unread items carry a small dot (Vuexy, Geeks); C4 dropdown ends with "See all" link, small gear opens settings (all 3 see-all; gear Geeks, Moodle).
- 11:03 UTC his words "Okay, fine." (taken as keep, told him so) bell dropdown:
  - R58: The bell shows how many are unread (number badge or "new" count). (Vuexy, Moodle)
  - R59: Each notification has a photo or icon, one line of what happened, and time ago. (Vuexy, Geeks, Moodle)
  - R60: Unread items carry a small dot. (Vuexy, Geeks)
  - R61: The dropdown ends with "See all notifications"; a small gear opens settings. (all 3; gear Geeks, Moodle)
- His question "what are all the document taught you?" answered with 7 sources (Material, Baymard summary only, LifterLMS, Udemy help, Canvas guide, Moodle Kent guide, GitHub help).
## Image 21: Notifications full page (dreamslms-notifications-page.png, github-notifications-page-bulk-actions.png)
- 11:04 his words "Go ahead." Candidates (pending): C1 "Mark all as read" at top (Dreams button, Moodle dropdown check); C2 page item matches dropdown item, person's name bold in the sentence (Dreams, Vuexy, Geeks).
- Single-site only (not proposed as rules): Today/Yesterday grouping (Dreams); multi-select bulk actions (GitHub).
- 11:05 his words: "Mark all as read is automatic logic, so we don't need a separate button for that." C1 DROPPED. Rule note: notifications are marked read automatically when opened; no Mark all as read button. C2 still pending.
- 11:06 his words "Keep" -> R62: The full notifications page uses the same item as the dropdown (photo/icon, sentence with person's name in bold, time ago). (Dreams, Vuexy, Geeks)
## Image 22: Notification settings (vuexy-notification-settings.png, geeks-notification-settings.png, moodle-student-notification-preferences.png)
- Candidates (pending): C1 settings grouped by type (all 3); C2 per-type on/off column per channel, e.g. in-app + email (Vuexy, Moodle); C3 one main switch at top turns all off (Geeks, Moodle).
- 11:06:52 his words "No need." (said over the settings points) -> notification settings candidates DROPPED; no settings rules.
- 11:06:35 his words: "go with the profile... document or... real examples too." Round 8 profile collection started.
- 11:10 round 8: Profile folder (6): view Dreams/Vuexy/Moodle; edit Dreams (2) + Vuexy (templates only; no real-LMS edit screen found).
## Image 23: View profile (dreamslms-, vuexy-, moodle-view-profile.png)
- Candidates (pending): C1 top block photo+name+role, cover banner behind (banner Dreams, Vuexy); C2 details in titled groups as label/value (all 3); C3 edit pencil / "Edit profile" link beside details (Dreams, Moodle); C4 join date shown (Dreams registration date, Vuexy joined, Moodle first access).
- 11:11 his words "Keep" -> view profile kept:
  - R63: Top block with photo, name and role, cover banner behind it. (Dreams, Vuexy; Moodle photo+name)
  - R64: Details in titled groups as label/value pairs. (Dreams, Vuexy, Moodle)
  - R65: Small edit pencil / "Edit profile" link beside the details. (Dreams, Moodle)
  - R66: Join date shown. (Dreams, Vuexy, Moodle)
## Image 24: Edit profile (dreamslms-edit-profile-photo-tabs/-form, vuexy-edit-profile-account.png) - templates only
- Candidates (pending): C1 tabs Edit profile/Security/Notifications; C2 photo first with Upload + allowed types/size line; C3 fields in two columns; C4 one filled Save button at the end. (Dreams, Vuexy)
- 11:13 his words: "Actually, I don't need the notification setting." -> C1 changed: tabs Edit profile + Security only, no Notifications tab. C2-C4 pending.
- 11:13:36 his words: "I mean, I do need a notification setting." -> C1 back to tabs Edit profile + Security + Notifications. Asked whether to restore the 3 settings points (Image 22). Edit C2-C4 still pending.
- 11:14 his typed "Yes" to restoring settings points -> kept:
  - R67: Notification settings grouped by type (assignments, feedback, courses). (Vuexy, Geeks, Moodle)
  - R68: Each type has its own on/off per channel, in-app and email. (Vuexy, Moodle)
  - R69: One main switch at the top turns all notifications off. (Geeks, Moodle)
- Edit profile tab rule (C1) is pending with C2-C4: tabs Edit profile, Security, Notifications.
- 11:16 his words "Yeah." (to "Keep those?" on edit points) -> edit profile kept (Dreams, Vuexy; templates):
  - R70: Tabs at top: Edit profile, Security, Notifications.
  - R71: Photo first, with Upload button and allowed file types/size line.
  - R72: Fields in two columns.
  - R73: One filled Save button ends the form.
- 73 rules total (R1-R73). Next: asked whether to start certificates.
- 11:20 round 9: Certificates folder (4): Dreams LMS list/cards/details pictures; Coursera help text only (no picture). Udemy help needs sign-in, LinkedIn Learning blocked, Moodle help teacher-only.
## Image 25: Certificates (dreamslms-certificates-*, coursera-help-download-share-certificate.png)
- Candidates (pending): C1 own page/tab inside learning area (Dreams, Coursera My Learning > Certificates); C2 Download + Print per certificate (Dreams, Coursera); C3 Share e.g. LinkedIn (Dreams Share, Coursera Add to LinkedIn).
- Single-site only: preview image + issue date + certificate number + Verify (Dreams).
- 11:48 his words "Key." (heard as keep) -> certificates kept:
  - R74: Certificates have their own page/tab inside the learning area. (Dreams, Coursera)
  - R75: Each certificate has Download and Print. (Dreams, Coursera)
  - R76: Each certificate has Share, e.g. add to LinkedIn. (Dreams, Coursera)
- 76 rules total. Asked: draft the full skill now?
- 11:49 his typed pick "Tables, forms first". 11:53 round 10: Tables-forms-empty folder (5): Atlassian table, Shopify index table+empty state, Atlassian form, GOV.UK form, Atlassian empty state.
## Image 26: Tables (atlassian-table-sort-row-actions-pagination, shopify-index-table-and-empty-state bottom)
- Candidate (pending): C1 first column = small picture + name as link (Atlassian, Shopify).
- Single-site: row "More" action menu, sortable headers, page numbers (Atlassian); status badges (Shopify; already R3). No search visible on either. Asked: keep C1 or find a second table site.
## Image 27-28: Forms (atlassian-form-required-inline-errors, govuk-form-error-summary-inline-error) + Empty (shopify top, atlassian-empty-state-with-action)
- 11:55 his question "what are the findings". Candidates (pending): table C1 (above); F1 wrong field = red outline + red message under it (Atlassian, GOV.UK); F2 one filled main button ends form (Atlassian Create, GOV.UK Continue); E1 empty screen = friendly picture + short title + one help line + one main button (Shopify, Atlassian).
- Single-site: required * marks (Atlassian), error summary box at top (GOV.UK).
- 11:56 his words: "Honestly, it's not much finding. So those finding are actually already agent do itself." -> table/form/empty candidates DROPPED. Final count 76 rules (R1-R76). 12:16 asked: draft the skill now?
- 13:41 UTC his words: "Yes, add red color. And then push it to the Saraswati." -> add one error red as a status colour (not brand), always paired with a ✕ icon and a label (Material error role, Polaris critical, Atlassian danger, WCAG 1.4.1). Asked whether round 1 proposals (16 new, 13 rewordings) also go in. Push must be done by him from PC (repo not in my session).
