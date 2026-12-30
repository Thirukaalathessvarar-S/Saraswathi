---
name: saraswathi
description: Design rules for any dashboard or admin panel (store, pharmacy, inventory, LMS and the like) so the UI feels friendly, warm and cared for, not artificial. Load it whenever you build, change or review a dashboard screen, and always when the user gives a design reference (a screenshot, an image, a ThemeForest or live page, an artifact) to follow. It makes you copy the reference instead of inventing your own design.
argument-hint: "the screen to build, plus the reference image or URL if there is one"
---

# Saraswathi

Two jobs: follow the reference the user gives you, and keep every dashboard friendly with the rules below.
Your own taste is never an input. Each rule here was picked by the developer and is backed by at least two sources: production sites, published design guidelines or real user complaints.

## Follow the reference

1. **Study it first, no code.** Open the reference at its own width (1440 for a page; an image's pixel width is the viewport). Write down that width.
2. **List what it shows.** Top to bottom, every section and every element in order: text, buttons, icons, images, badges, inputs. Note counts (nav links, cards, columns, stars), spacing, sizes, font weight, radius and colours. Measure them: read computed styles on a live page, crop and zoom an image. Mark a guess with `~`.
3. **Build to the list, one section at a time.** Add nothing it doesn't show, remove nothing it shows, keep the order. No "improvements" to layout, spacing or sizes. Copy only images the real app can fill with real data (R7).
4. **Compare side by side before calling it done.** Take a Playwright screenshot at the same width, put it next to the reference, and write each difference as one line: section, element, reference, current. Fix, shoot again. At least 2 rounds; after 5, report what is still different.
5. **Report.** Give the side-by-side image and a short list of every place you did not match the reference, with the rule that made you (for example `R1` or `digital-copy: no h-[...]`).

Where the reference shows nothing for a part of the screen, use the rules below.

## Rules for every screen

- **R4** Statuses (Completed, In progress, Pending) sit in coloured pills, never plain text.
- **R5** All cards share one corner radius and one gap size across the page. Every card, panel and list row uses the same radius, kept in one index.css variable.
- **R7** Copy only images the real app can fill with real user data; drop demo-only pictures.
- **R11** Each colour means one thing, and that colour is used for the item's icon, number and chart bar alike. This holds across every page: one meaning, one colour (for example done, passed and correct share one colour everywhere).
- **R13** Every list item gets a small icon in its own tinted square; a list never reads as bare text. This includes short lists inside cards, such as "Includes".
- **R79** Each fact appears once per screen (for example the tries count, or "answers are saved").
  Sources: Saraswathi round 1 audit (exam #8); NN/g heuristic 8 (https://www.nngroup.com/articles/ten-usability-heuristics/): "Every extra unit of information in an interface competes with the relevant units of information".
- **R81** A progress bar's fill and track stand out from what is around them (3:1), and the bar keeps an outline so it still shows in high-contrast mode.
  Sources: Saraswathi round 1 audit (exam #9); WCAG 1.4.11 (https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html): "Parts of graphics required to understand the content" need "at least 3:1".
- **R93** Errors and wrong answers use one error red. It is a status colour, kept apart from the brand palette, and it is used only for errors, wrong answers and a timer's last minutes, never for decoration. It always comes with an icon and a text label, so colour is never the only signal: a ✕ icon and the message ("Incorrect", the field's error) for errors and wrong answers; the clock icon and "x min left" for a timer.
  Sources: Material Design error colour role (https://m3.material.io/styles/color/roles); Shopify Polaris critical colour tokens; Atlassian Design System danger colour tokens; WCAG 1.4.1 Use of Color (https://www.w3.org/WAI/WCAG22/Understanding/use-of-color).

## Phones

- **R78** Every button, link and question number on a phone is at least 44px tall and wide.
  Sources: Saraswathi round 1 audit (exam #7, 36px); WCAG 2.5.5 (https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced): "at least 44 by 44 CSS pixels"; Google Android accessibility help (https://support.google.com/accessibility/android/answer/7101858): "at least 48dp".
- **R82** On a phone, keep every part and the same reading order as the computer: the main column first, then the side column. A side grid or list (for example an exam's question grid) becomes a strip above the main content, not a block below it.
  Sources: Saraswathi round 1 audit (course #5, exam #7); Capterra Canvas p1; Capterra Moodle p1 and p2; Capterra Blackboard p1; George Mason student LMS survey (293 students picked "better mobile access").

## Shell (header and sidebar)

- **R1** The header and the main content never share a background colour; the header stands visibly apart. This includes the slim top bar on focus pages.
- **R2** The sidebar, the header and the page body each get their own background.
- **R22** The active sidebar item is a solid filled pill, so the user always knows where they are.
- **R84** The places users come back to most sit in the sidebar, one click from anywhere (for example assignments, exams and grades in an LMS; orders and stock in a store).
  Sources: Capterra Canvas p1; Capterra Moodle p1 and p2; Capterra Blackboard p1 (complaints: too many clicks and tabs to reach simple things).

## Dashboard home

- **R8** A personal welcome at the top greets the user by name with their own photo.
- **R10** The welcome speaks like a person, with a friendly line about the user's progress, not just a title.
- **R6** The welcome area shows only the user's one uploaded photo; no second cut-out or decorative person photo.
- **R3** A stat tile shows an icon, a small label and one big number.
- **R9** Each key number sits in its own soft-tinted card, so the page feels lively, not grey and flat.
- **R12** A small trend badge (for example +18.4%) shows whether a key number is going up or down. Only where there is an earlier period to compare with; otherwise leave it out and say so in the report.
- **R14** Progress shows as a bar or ring with the number beside it (89% and 89/100).
- **R15** An upcoming event card shows its date and duration, each with an icon, plus one clear action button.
- **R85** The home's upcoming list shows every item with a due date, graded or not. A date never lives only in an announcement or a file.
  Sources: Capterra Canvas p1 and p2; Catlin Speak student column; Canvas idea "everything with a deadline in To-Do"; Oregon State Ecampus student survey; Miami Student column.
- **R86** The home shows only what the user acts on or checks; no extra blocks.
  Sources: Santa Ana / Santiago Canyon student survey; Capterra Canvas p2; Capterra Google Classroom; NN/g Dashboards (https://www.nngroup.com/articles/dashboards-preattentive/).

## Lists and cards

- **R17** A page title has its count in a small pill beside it (for example "30 items") and one friendly line under it.
- **R16** One toolbar row holds the result count, search and filter; no grid/list view toggle. On every list page. A short list on the home (5 items or fewer) may skip the toolbar and tabs.
- **R21** A few simple tabs above a list split it by status (All, Finished, Not started). Use a filter instead when the options are many or are combined. On every list page. A short list on the home (5 items or fewer) may skip the toolbar and tabs.
- **R87** A list opens sorted by nearest due date or newest first, and the toolbar says which.
  Sources: Capterra Docebo (two reviewers); Capterra Google Classroom; Capterra Blackboard p1.
- **R18** An item card has a picture, a title and small meta with icons (for example parts, users).
- **R23** Every card for something a user might buy or choose shows its star rating and review count, for example 4.7 ★ (34).
- **R20** Cards side by side in a row share one height, so they line up.
- **R19** Long lists use page numbers. Use "Load more" only where the user opens an item on another page and comes back.

## Item page (product, course, any single item)

- **R83** Every item page uses the same sections in the same order, so users learn it once.
  Sources: Capterra Canvas p2; Capterra Moodle p2; G2 Moodle; Oregon State Ecampus student survey; Miami Student column.
- **R24** The rating and review count sit right under the title, before the description.
- **R25** A discounted price shows the old price struck through beside the new one.
- **R80** A price always says what it covers and when it is paid. A price never sits beside "no payment needed" without a date.
  Sources: Saraswathi round 1 audit (course #2); Baymard checkout abandonment (https://baymard.com/blog/cart-abandonment-rate): "Extra costs too high" 40%, "couldn't see / calculate total order cost up-front" 12%.
- **R26** One filled main button (for example Add to cart); the second action is a plain outlined button. A sticky phone bar is the same button, not a second one (R77).
- **R77** A sticky action bar on phones appears only after the page's own main button has scrolled out of view. It is the same action, not a second filled button, and it never covers the content or a focused link.
  Sources: Saraswathi round 1 audit (course #1); The Good, "Sticky add to cart" (https://thegood.com/insights/sticky-add-to-cart/): "show it after they've already scrolled past ... the buy box area", with examples from Gymshark, Skims and Ruggable.
- **R27** A short trust line sits under the buttons (money-back guarantee, last updated date).
- **R28** Key facts sit beside the main button as a short label and value list (for example level, language, duration).
- **R35** Each key fact has a small icon.
- **R29** The item's details are stacked sections down one page (About, Contents, Reviews), with optional sticky jump links; nothing hidden in tabs.
- **R30** A call or chat help button sits near the buy card, only for costly or complex items. Only where the site has a help or chat channel.

## Focus page (a lesson, a task, any page for one piece of work)

- **R31** The main menu, footer and banners go away; a slim top bar keeps the title, a Back button and progress. The sidebar swaps its menu for the item's outline. The top bar always shows progress. On phones the title stays, cut short with an ellipsis.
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
- **R37** A time limit shows as a red countdown near the question.
- **R39** The result page opens with a summary: correct count, wrong count, total score.
- **R40** Each answer can be reviewed afterwards, right in green and wrong in red. Only after the last try is used or results are published. Before that, show the score only.
- **R47** Each reviewed question shows the points earned (3/3) beside a Correct or Incorrect tag. Only after the last try is used or results are published. Before that, show the score only.

## Exam

- **R55** In the exam list, each exam shows whether it is open, upcoming or closed, with its open or due date.
- **R56** Each exam shows its size up front: number of questions, and points or pass mark.
- **R57** Only open exams get a Start button; an upcoming one shows when it opens instead.
- **R48** Before starting, the page shows the time limit, attempts allowed, and open and close times.
- **R49** One clear Start button; the timer begins only after the user presses it.
- **R50** During the exam, a side question list or grid lets the user jump to any question and see which are answered.
- **R51** Answers save on their own, with a small "saved" note.
- **R52** Before the final submit, a summary shows each question's status and lets the user go back.
- **R53** The result page lists past attempts with score and time taken.
- **R54** It says how many attempts are left, with a clear Retake button. Retake goes straight to the start confirmation, not back to the item page.

## Assignments

- **R41** Each assignment shows its due date clearly, ideally with time left ("3 days remaining").
- **R42** A summary shows counts by status (pending, submitted, graded).
- **R89** After a submit, show "Submitted" with the date, time, item and assignment name, plus the file list.
  Sources: Canvas idea "submission confirmation email"; Canvas forum "submission verification"; Capterra Canvas p2.
- **R90** Upload straight from the device, with visible progress and a retry that keeps the file.
  Sources: Capterra Google Classroom; Capterra Moodle p1 and p2.
- **R91** On a graded assignment, the grade and the teacher's feedback sit at the top.
  Sources: Capterra Canvas p1; Capterra Moodle p1 (page's AI summary); Miami Student column; George Mason student LMS survey (336 students).

## Notifications and their settings

- **R58** The bell shows how many are unread (a number badge or a "new" count).
- **R59** Each notification has a photo or icon, one line of what happened, and time ago.
- **R60** Unread items carry a small dot.
- **R61** The dropdown ends with "See all notifications"; a small gear opens the settings.
- **R62** The full notifications page uses the same item as the dropdown, with the person's name in bold.
- **R92** Several updates from one item in a short time arrive as one notification.
  Sources: Capterra Canvas p2 (two reviewers); Capterra Google Classroom; Univ. of Edinburgh learning design blog; NN/g Push notifications (https://www.nngroup.com/articles/push-notification/).
- **R67** Notification settings are grouped by type.
- **R68** Each type has its own on/off per channel (in-app and email).
- **R69** One main switch at the top turns all notifications off.

## Profile

- **R63** The top block has the photo, name and role, with a cover banner behind it.
- **R64** Details sit in titled groups as label and value pairs.
- **R65** A small edit pencil or "Edit profile" link sits beside the details.
- **R66** The join date is shown.
- **R70** The edit page has tabs at the top: Edit profile, Security, Notifications.
- **R71** The photo comes first, with an Upload button and a line giving the allowed file types and size.
- **R72** Fields sit in two columns.
- **R73** One filled Save button ends the form.

## Certificates

- **R74** Certificates have their own page or tab inside the user's area.
- **R75** Each certificate has Download and Print.
- **R76** Each certificate has Share (for example add to LinkedIn).

## When rules clash

Order, highest first: the user's words in the request > `digital-copy` (all code rules) > `aos-copy` (the `data-aos` attributes) > the site's colour rules (for the LMS, `lms-color-palette`) > these rules > the reference > your own taste.
These rules beat the reference: when a reference breaks one (for example the header shares the body's colour), follow the rule and list it in the report.

- **R93 status red vs the site's colour rules:** R93 is the one exception to a site's "no extra colours" rule. The error red is a status colour, not a brand colour, so add it even where the palette has no red, and use it only as R93 says.
- **R20 equal card heights vs digital-copy "no `h-[...]`":** digital-copy wins. Get equal heights from the flex row stretching its children, never from a fixed height.
- **R78 44px tap size vs digital-copy "no `h-[...]`":** digital-copy wins on how. Reach 44px with padding, never with a fixed height.
- **R31 focus page hides the menu and footer vs digital-copy C14 (a page never renders or hides Header, Footer or `<main>`):** digital-copy wins on how. Put focus pages under their own route layout in `src/layout/` that places only the slim top bar and the outline sidebar around `<Outlet>`.
- **R72 two-column fields vs digital-copy W19 (a short field's width follows its value):** digital-copy wins on widths. Two columns are `w-[48%]` flex children; short fields (pin, phone, date) stay narrow inside them.
- **R73 and R26 main buttons vs digital-copy dead space (no button stretched to fill a row):** digital-copy wins. The button keeps its content width.
- **R19 page numbers:** use digital-copy's own `Pagination` component and `usePagination` hook; don't build a new pager.
- **R9 tints, R1 and R2 backgrounds vs the site's colour rules:** the site's colours win. Use the site's own tint colours; if it has none, use the closest palette colour and say so in the report.
- **R37 red countdown and R40 green and red answers:** red is R93's status red. Green is the site's own success colour; if it has none, use the closest palette colour and say so in the report.
- **R29 (no tabs on an item page) vs R21 and R70 (tabs):** no clash. R29 is about an item's details only; R21 and R70 keep their tabs.
- **aos-copy:** no clash. aos-copy decides how blocks arrive on scroll; these rules decide what is on the screen.
