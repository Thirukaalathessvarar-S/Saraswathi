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
- **R11** Each colour means one thing, and that colour is used for the item's icon and chart bar alike. A number takes that colour only when it passes contrast on its background (4.5:1, or 3:1 for large text); otherwise the number stays the text colour and the icon carries the colour. This holds across every page: one meaning, one colour (for example done, passed and correct share one colour everywhere). Plain icons that only label a fact (date, time, count, length) all share one icon colour on every page; only status icons take a status colour.
  Sources: Saraswathi round 2 audit (teak and slate icons on one page; green number on sage 2.47:1); WCAG 1.4.3 (https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum): text needs "at least 4.5:1", large-scale text "at least 3:1".
- **R13** Every list item gets a small icon in its own tinted square; a list never reads as bare text. This includes short lists inside cards, such as "Includes".
- **R79** Each fact appears once per screen (for example the tries count, or "answers are saved"). The same goes for actions: one button per action per screen (R96).
  Sources: Saraswathi round 1 audit (exam #8); NN/g heuristic 8 (https://www.nngroup.com/articles/ten-usability-heuristics/): "Every extra unit of information in an interface competes with the relevant units of information".
- **R81** A progress bar's or ring's fill and track stand out from what is around them (3:1), and the bar keeps an outline so it still shows in high-contrast mode. The track keeps its full height at every value. At 0% no fill shows at all (no sliver), and the bar never changes height as it fills.
  Sources: Saraswathi round 1 audit (exam #9); WCAG 1.4.11 (https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html): "Parts of graphics required to understand the content" need "at least 3:1".
- **R93** Errors and wrong answers use one error red. It is a status colour, kept apart from the brand palette, and it is used only for errors, wrong answers and a timer's last minutes, never for decoration. It always comes with an icon and a text label, so colour is never the only signal: a ✕ icon and the message ("Incorrect", the field's error) for errors and wrong answers; the clock icon and "x min left" for a timer. The icon sits right beside the red text, or on the label directly above it (for example a ✕ Incorrect tag above a red wrong answer).
  Sources: Material Design error colour role (https://m3.material.io/styles/color/roles); Shopify Polaris critical colour tokens; Atlassian Design System danger colour tokens; WCAG 1.4.1 Use of Color (https://www.w3.org/WAI/WCAG22/Understanding/use-of-color).
- **R94** A friendly line (R10), a trend note and every number on one screen count the same items over the same period, and the period shows beside the number ("this week"). When the numbers are zero or going down, the line says so kindly ("A fresh start this week: pick up where you left off") and never praises. The friendly line talks about the same period as the numbers beside it: if the numbers are "so far", the line is about "so far" too; if the line is about "this week", the numbers beside it are this week's. Before calling the page done, write down which items the friendly line, each number and the list count; they must be the same items. If the list leaves some out (for example finished ones), the line and the numbers count only the listed items, or say what they cover ("3 finished, 2 to start"). Never praise progress above a list where every item is at 0%.
  Sources: Saraswathi round 2 audit (dashboard #1); Apple HIG Charting data (https://developer.apple.com/design/human-interface-guidelines/charting-data): "use one chart type and consistent colors, annotations, layouts, and descriptive text to signal that the dataset remains the same"; Stanford Web Credibility guideline 10 (https://credibility.stanford.edu/guidelines): "Avoid errors of all types, no matter how small they seem."
- **R95** On one screen, one word names one thing. When two labels would share a word, give each its own word (for example "Watched" for time spent and "Length" for how long the course is, never "Time" for both). One state also keeps one name everywhere on the site (for example "Handed in" in the heading and in the list, never "Submitted" in one place).
  Sources: Saraswathi round 2 audit (dashboard #3); NN/g heuristic 4 (https://www.nngroup.com/articles/ten-usability-heuristics/): "Users should not have to wonder whether different words, situations, or actions mean the same thing"; PatternFly content design (https://www.patternfly.org/content-design/best-practices); Siemens iX UI terminology (https://ix.siemens.io/docs/guidelines/language/menu-functions-and-ui-labels/ui-terminology).
- **R96** An action keeps one name across the site, and a screen has one button for it. If two buttons do the same thing, keep the one in the place users look first. The only allowed copy is R77's sticky bar, and it uses the same name.
  Sources: Saraswathi round 2 audit (course #4); NN/g UI copy (https://www.nngroup.com/articles/ui-copy/): "use the same label text in each instance and place it in a similar position"; Queensland Government CUE checkpoint 9 (https://www.forgov.qld.gov.au/communication-and-publishing/website-standards-guidelines-and-templates/consistent-user-experience-standard/module-4-online-forms/module-4-checkpoint-9-terminology): "Standardise terminology across action buttons and links within an application"; Siemens iX: "Do maintain the same terms for the same actions across all screens."
- **R100** Every button, input, pop-up, dialog, menu and floating panel has a border, transparent in the normal look, so its edge still shows in Windows high-contrast (forced colours) mode. Nothing's shape comes from a background or shadow alone. The current or selected item (active menu item, current question, chosen answer) shows by more than its fill, because forced colours replace backgrounds: give it a thicker border, or the system colours `SelectedItem` and `SelectedItemText` under `@media (forced-colors: active)`. Check each page once with forced colours on.
  Sources: Saraswathi round 2 audit (exam #6); MDN forced-colors (https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/%40media/forced-colors): "`box-shadow` is forced to 'none'", use a border instead; Smashing Magazine, Guide to Windows High Contrast Mode (https://smashingmagazine.com/2022/06/guide-windows-high-contrast-mode/): a button with no border "can be easily mistaken for a normal text!"; GOV.UK Frontend button (`components/button/_mixin.scss`): `border: ... solid transparent`. Selected items: Saraswathi round 4 audit (D8, E6); MDN system colours (https://developer.mozilla.org/en-US/docs/Web/CSS/system-color): `SelectedItem` is the "Background of selected items".
- **R101** An item with no picture shows a placeholder the same size and shape as a real picture: a soft tint from the site's colours with the item's category icon (or its initials), so cards and headers line up. Never an empty box, a broken image or a collapsed gap. The report lists which items have no picture.
  Sources: Saraswathi round 2 audit (course #2); Shopify Polaris Thumbnail (https://shopify.dev/docs/api/app-home/web-components/media-and-visuals/thumbnail): "When the image is loading or no `src` is provided, a placeholder is rendered"; Wikimedia Codex Thumbnail (https://doc.wikimedia.org/codex/v1.18.0/components/demos/thumbnail.html): "the placeholder icon helps maintain a consistent layout for all items"; Penn Libraries design system, Fallback image (https://designsystem.library.upenn.edu/patterns/fallback-image/).
- **R103** The main button is named for the item's state. An item nobody has begun says "Start"; one under way says "Continue"; a finished one says "Review" (or the site's own word for it). The label changes with the state, and one label never covers two states. If the page also has a "Reviews" section, a finished item's button says "Watch again" (or the site's own word), never "Review", so the two never share a word (R95).
  Sources: Saraswathi round 3 audit (dashboard #3); Zoho Learn learner help (https://help.zoho.com/portal/en/kb/zoho-learn/learning/learners/articles/getting-started-with-a-course): "Start course" before, "Continue Course" in progress; Treehouse community (https://ads.teamtreehouse.com/community/why-is-the-button-is-start-course-instead-of-resume-course-after-ive-started-it-web-typography): a learner stuck with "Start course" after starting; NN/g UI copy (https://www.nngroup.com/articles/ui-copy/). "Review" vs "Reviews": Saraswathi round 4 audit (C6); NN/g heuristic 4 (https://www.nngroup.com/articles/ten-usability-heuristics/): "Users should not have to wonder whether different words, situations, or actions mean the same thing".
- **R104** Anything shown as locked or unavailable carries a short line in words that says why and what opens it (for example "Join to open all lessons", "Opens on 5 Jan"). A lock icon alone is never enough. When many items are locked for the same reason, one line above the list is enough.
  Sources: Saraswathi round 3 audit (course #5); Smashing Magazine, Hidden vs. disabled in UX (https://smashingmagazine.com/2024/05/hidden-vs-disabled-ux/): "Be sure to explain why a feature is disabled and also how to re-enable it"; NN/g, Why disabled buttons hurt UX (https://www.nngroup.com/videos/why-disabled-buttons-hurt-ux-and-how-to-fix-them/): "clearly explain why the button is disabled".
- **R106** A success page or result (passed, submitted, paid, saved) ends with one clear button to what users most likely need next (for example "Back to the course" or "Get your certificate"), and says what happens next if anything is still to come. The line and the button fit the user's real state: when nothing is left to do, they point to what comes after (for example "Get your certificate"), never to work that is already done.
  Sources: Saraswathi round 3 audit (exam #2); GOV.UK Design System, Confirmation pages (https://design-system.service.gov.uk/patterns/confirmation-pages): "details of what happens next and when" and "links to information or services that users are likely to need next"; NHS digital service manual, Confirmation page (https://service-manual.nhs.uk/design-system/patterns/confirmation-page): "what will happen next and when".
- **R107** A time or duration of an hour or more reads as hours and minutes ("1 h 29 min left"), never as a clock string with a unit ("1:29:55 min"). Under an hour it reads in minutes ("29 min left"); seconds show only in the last minute. The short form keeps the clock narrow on phones.
  Sources: Saraswathi round 3 audit (exam #3); Homebase design system, Date, time, duration (https://designbase.joinhomebase.com/latest/content/date-time-duration/guidelines-zCgUfpg5): "putting hours first and minutes after it, leaving a space in between", for example "1 hr 30 mins"; New Relic UI writing style guide (https://docs.newrelic.com/docs/style-guide/ui-writing/numbers-dates-and-times): spell out time units, or abbreviate as "7 h" and "6 min".
- **R109** An error sits right next to the thing that failed (the button, the field, the list), in R93's red with a ✕. In plain words it names what failed, never just "Something went wrong", and gives the next step, usually a "Try again" button beside it. What the user typed or picked stays in place.
  Sources: Saraswathi round 4 audit (D10, C4); NN/g error-message guidelines (https://www.nngroup.com/articles/error-message-guidelines/): "Display the error message close to the error's source", "Provide descriptions of the exact problems", "offer some potential remedies", "Let users correct errors by editing their original action instead of starting over"; VA.gov design system, Help users recover from errors (https://design.va.gov/patterns/help-users-to/recover-from-errors): "After you explain the error, tell the person how to fix it", starting with "Try again" when it may clear on its own.
- **R110** A pop-up notice or toast never covers what it is about or what the user needs at that moment: the clock it warns about, the main button, or a field being filled in. On phones it sits under the top bar or above the bottom edge, wherever it covers nothing essential.
  Sources: Saraswathi round 4 audit (E4: "3 min left" covered the clock); SSW rules, Toast notifications (https://www.ssw.com.au/rules/toast-notifications): "Do not cover primary CTAs or form fields"; Dynatrace design system, Toast (https://developer.dynatrace.com/design/components/notifications/Toast/usage/): "unless it would cover essential content in your app".
- **R111** The keyboard focus ring keeps 3:1 against what is around it on every background, including dark bars and selected items. Where one colour can't, use a two-colour ring (a light ring with a dark edge), or switch the ring to a light colour on dark backgrounds.
  Sources: Saraswathi round 4 audit (E5: 1.95:1 on the chosen answer); WCAG 2.4.13 Focus Appearance (https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance.html): "a contrast ratio of at least 3:1 between the same pixels in the focused and unfocused states"; GOV.UK Design System, Focus states (https://design-system.service.gov.uk/get-started/focus-states): yellow and black together, because "The yellow has a high contrast with dark backgrounds" and "the thick black border has a high contrast against light backgrounds".
- **R112** When the user's device asks for less motion (`prefers-reduced-motion: reduce`), scroll animations are off: blocks show in place at once, with no fade or slide. With AOS this is `AOS.init({ disable: window.matchMedia('(prefers-reduced-motion: reduce)').matches })` (see "When rules clash"). Check each page once with reduced motion on.
  Sources: Saraswathi round 4 audit (cards still slide for about 1.3 s because AOS overrules the CSS); web.dev, prefers-reduced-motion (https://web.dev/articles/prefers-reduced-motion): with `reduce`, "interfaces should minimize movement or animation, preferably to the point where all non-essential movement is removed"; W3C technique SCR40 (https://www.w3.org/WAI/WCAG22/Techniques/client-side-script/SCR40): scroll-triggered motion "can trigger vestibular disorders"; AOS README (https://github.com/michalsnik/aos): the `disable` option.

## Phones

- **R78** Every tap target on a phone is at least 44px tall and wide, reached with padding: buttons, links, breadcrumb links, back arrows, icon buttons, small row links such as "Open" or "View", and question numbers. Measure them at 360px and list any under 44px in the report.
  Sources: Saraswathi round 1 audit (exam #7, 36px); WCAG 2.5.5 (https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced): "at least 44 by 44 CSS pixels"; Google Android accessibility help (https://support.google.com/accessibility/android/answer/7101858): "at least 48dp".
- **R82** On a phone, keep every part of the computer page, in this order: the title block; then the main button with the price and key facts (R28); then the main column; then the rest of the side column. A side grid or list (for example an exam's question grid) becomes a one-row strip above the main content (R98), not a block below it.
  Sources: Saraswathi round 1 audit (course #5, exam #7) and round 2 audit (course #3); Capterra Canvas p1; Capterra Moodle p1 and p2; Capterra Blackboard p1; George Mason student LMS survey (293 students picked "better mobile access"); Coursera course page at phone width (https://www.coursera.org/learn/python/): Enroll, modules, rating, level and schedule under the title; Udemy course page at phone width (https://www.udemy.com/course/100-days-of-code/): price and buttons under the title, then the side card's "This course includes" list.
- **R97** At 360px wide, the first thing the user came for and its button (the first list row and its Start or Continue button on a home, the price and main button on an item page, the first answer on a quiz) sit within the top 640px of the page, header included. On phones, a row's button comes right after its title, not at the bottom of a stacked row. Number cards above it share one row on phones (scrolling sideways if they don't fit), never three full-width cards stacked.
  Sources: Saraswathi round 2 audit (dashboard #4, course #3, exam #2); NN/g Scrolling and attention (https://www.nngroup.com/articles/scrolling-and-attention/): about 57% of viewing time above the fold, 74% in the first two screenfuls; Coursera and Udemy course pages at phone width (see R82).
- **R98** On a phone, a question list, tab row or filter row takes one row: extra items scroll sideways, or the full grid opens from a button that shows the count (for example "Questions 3/12"). It never wraps into a block that pushes the main content down. Actions such as "Hand in" sit outside the strip. If fewer than 5 items fit across at 360px, use the button with the count ("Questions 3/16") instead of the strip.
  Sources: Saraswathi round 2 audit (exam #2); Material Design 3 Tabs (https://m3.material.io/components/tabs/guidelines): "Tabs are displayed in a single row" and "When a set of tabs can't fit on screen, use scrollable tabs"; Moodle 4.0, MDL-72278 (https://tracker-old.moodle.org/browse/MDL-72278): quiz navigation in a drawer that does not open by itself on small screens.
- **R99** From 320px up, a name that tells items apart (a question, a course, a file) wraps to two lines before it is cut; it is cut only after two lines, and the full text is one tap away. No text touches or overlaps a ring, an icon or an edge; when it won't fit, the ring or icon moves above the text.
  Sources: Saraswathi round 2 audit (exam #1, dashboard #2); WCAG 1.4.10 Reflow (https://www.w3.org/WAI/WCAG22/Understanding/reflow): "without loss of information or functionality"; Material Design 3 Tabs: "Don't truncate labels unless required, as truncated text can impede comprehension"; GitHub Primer truncation (https://primer.style/accessibility/patterns/truncation): "Wrapping allows all text to be seen".
- **R105** A row that scrolls sideways lets the next item peek in at the edge (part of it visible), so users can see it continues. It never ends exactly at the screen edge, and it never relies on arrows that show only on hover. At every phone width at least a quarter of the next item shows, at the start of the row as well as further along.
  Sources: Saraswathi round 3 audit (course #4); Material Design 3 Tabs (https://m3.material.io/components/tabs/guidelines): "Offset the first scrollable tab 52dp from the leading edge so it's clear that more content is available"; NN/g Horizontal scrolling (https://www.nngroup.com/articles/horizontal-scrolling/): partial visibility of content on either side, and no hover-only arrows. Peek amount: Saraswathi round 4 audit (E7: 8% looked like a stray line); Volvo Cars design system, Reel (https://designsystem.volvocars.com/web/components/reel/usage/): "always shows partially visible content to indicate what's coming next". "A quarter" is the skill's own figure; neither source gives a number.

## Shell (header and sidebar)

- **R1** The header and the main content never share a background colour; the header stands visibly apart. This includes the slim top bar on focus pages.
- **R2** The header and the sidebar share one background (the frame); the page body gets a different one.
- **R102** The header runs the full width of the window, with the logo or product name at its left end. The sidebar starts under the header, so the logo never sits in the sidebar's column and the header never looks cut in two. The header and the sidebar share one background colour (R2), and the main content sits on a different one (R1).
  Sources: IBM Carbon UI shell header (https://carbondesignsystem.com/components/UI-shell-header/usage/): the header "spans the full width of the viewport"; Carbon left panel (https://carbondesignsystem.com/components/UI-shell-left-panel/usage/): "positioned below the header and fixed to the left"; Microsoft Azure portal (https://learn.microsoft.com/en-us/azure/azure-portal/azure-portal-overview); Gmail (Google's diagram of the 2022 redesign). The shared header and sidebar colour is backed by Gmail and Material Design 3 Parts of layout (https://m3.material.io/foundations/layout/layout-overview/parts-of-layout), both from Google, and kept on the developer's word.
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
- **R108** An item page follows the user's state: before joining, joined, and finished or passed. Once joined, the selling parts (price, "Watch preview", "try before you join") give way to the user's progress and each part's own link, and the main button becomes "Continue" (R103). Once finished or passed, the page opens on the result (for example "Passed, 80%") with one button to see it; "before you start" content and "Open now" no longer show.
  Sources: Saraswathi round 4 audit (C3, E3); Coursera learner guide, University of Toronto (https://onlinelearning.utoronto.ca/wp-content/uploads/2020/05/Coursera-Learner-Guide-2020-SGS.pdf): "After enrolling, the button changes to say 'Go To Course'"; Canvas student guide, quiz results (https://community.instructure.com/en/instructure/kb/articles/661360-unknown): after a submit the quiz page shows "The Attempt History table includes the points and score earned for each attempt", with a "View Results" button.
- **R24** The rating and review count sit right under the title, before the description.
- **R25** A discounted price shows the old price struck through beside the new one.
- **R80** A price always says what it covers and when it is paid. A price never sits beside "no payment needed" or "costs nothing today" without a date. When the data has no payment date, show the price with what it covers, leave out any "nothing today" line, and list the missing date in the report.
  Sources: Saraswathi round 1 audit (course #2); Baymard checkout abandonment (https://baymard.com/blog/cart-abandonment-rate): "Extra costs too high" 40%, "couldn't see / calculate total order cost up-front" 12%.
- **R26** One filled main button (for example Add to cart); the second action is a plain outlined button. A sticky phone bar is the same button, not a second one (R77). In a list or a card of rows, only the first or most urgent row's button is filled; the other rows' buttons are outlined.
  Sources: Saraswathi round 4 audit (D2: 2 to 5 filled buttons in one card); Elastic UI button guidelines (https://eui.elastic.co/docs/components/navigation/buttons/guidelines): "Use only one filled button per page, modal, form, or other layout"; Queensland Government CUE checkpoint 7 (https://www.forgov.qld.gov.au/communication-and-publishing/website-standards-guidelines-and-templates/consistent-user-experience-standard/module-4-online-forms/module-4-checkpoint-7-primary-actions): "A process should only present the user with a single primary action."
- **R77** A sticky action bar on phones appears only after the page's own main button has scrolled out of view. It is the same action, not a second filled button, and it never covers the content or a focused link.
  Sources: Saraswathi round 1 audit (course #1); The Good, "Sticky add to cart" (https://thegood.com/insights/sticky-add-to-cart/): "show it after they've already scrolled past ... the buy box area", with examples from Gymshark, Skims and Ruggable.
- **R27** A short trust line sits under the buttons (money-back guarantee, last updated date).
- **R28** Key facts sit beside the main button as a short label and value list (for example level, language, duration).
- **R35** Each key fact has a small icon.
- **R29** The item's details are stacked sections down one page (About, Contents, Reviews), with optional sticky jump links; nothing hidden in tabs.
- **R30** A call or chat help button sits near the buy card, only for costly or complex items. Only where the site has a help or chat channel.

## Focus page (a lesson, a task, any page for one piece of work)

- **R31** The main menu, footer and banners go away; a slim top bar keeps the title, a Back button and progress. The sidebar swaps its menu for the item's outline. The top bar always shows progress. On phones the title stays on one line, cut short with an ellipsis, and a tap on it shows the full title. The clock beside it uses R107's short form, so the title keeps its room.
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
- **R37 countdown and R40 green and red answers:** the countdown is the normal text colour until its last 5 minutes, then R93's red (R93 wins). Green is the site's own success colour; if it has none, use the closest palette colour and say so in the report.
- **R31 one-line title vs R99 two lines:** no clash. The focus top bar is the one place a name may be cut to one line, because the full title is a tap away.
- **R29 (no tabs on an item page) vs R21 and R70 (tabs):** no clash. R29 is about an item's details only; R21 and R70 keep their tabs.
- **R82 (side column last on phones) vs R28 (key facts beside the main button):** R28 wins on phones for the buy block. The main button, price and key facts move up under the title as one block; the rest of the side column goes after the main column.
- **R97 one-row number cards vs R9 (each number in its own tinted card):** no clash. The cards keep their tints; on phones they only sit in one row.
- **R100 transparent border vs the site's "no lines" colour rule:** no clash. The border is transparent in the normal look, so no line shows; it only appears in high-contrast mode.
- **R102 and R2 frame colour vs the site's colour rules:** the site's colours pick the actual colours (for the LMS, "no white" still holds). These rules only say the header and sidebar match and the body differs.
- **R112 reduced motion vs aos-copy (which does not touch `AOS.init`):** aos-copy wins. Don't change the AOS set-up; list the missing `disable` line in the report so the developer can add it once per project.
- **R103 "Review" vs R95 one word, one thing:** no clash. A finished item says "Watch again" wherever the page also has a "Reviews" section.
- **aos-copy:** apart from R112, no clash. aos-copy decides how blocks arrive on scroll; these rules decide what is on the screen.
