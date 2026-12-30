---
name: saraswathi
description: Design rules for any dashboard or admin panel (store, pharmacy, inventory, LMS and the like) so the UI feels friendly, warm and cared for, not artificial. Load it whenever you build, change or review a dashboard screen, and always when the user gives a design reference (a screenshot, an image, a ThemeForest or live page, an artifact) to follow. It makes you copy the reference instead of inventing your own design.
argument-hint: "the screen to build, plus the reference image or URL if there is one"
---

# Saraswathi

Two jobs: follow the reference the user gives you, and keep every dashboard friendly with the rules below.
Your own taste is never an input. Each rule here was picked by the developer and is backed by at least two production sites.

## Follow the reference

1. **Study it first, no code.** Open the reference at its own width (1440 for a page; an image's pixel width is the viewport). Write down that width.
2. **List what it shows.** Top to bottom, every section and every element in order: text, buttons, icons, images, badges, inputs. Note counts (nav links, cards, columns, stars), spacing, sizes, font weight, radius and colours. Measure them: read computed styles on a live page, crop and zoom an image. Mark a guess with `~`.
3. **Build to the list, one section at a time.** Add nothing it doesn't show, remove nothing it shows, keep the order. No "improvements" to layout, spacing or sizes. Copy only images the real app can fill with real data (R7).
4. **Compare side by side before calling it done.** Take a Playwright screenshot at the same width, put it next to the reference, and write each difference as one line: section, element, reference, current. Fix, shoot again. At least 2 rounds; after 5, report what is still different.
5. **Report.** Give the side-by-side image and a short list of every place you did not match the reference, with the rule that made you (for example `R1` or `digital-copy: no h-[...]`).

Where the reference shows nothing for a part of the screen, use the rules below.

## Rules for every screen

- **R4** Statuses (Completed, In progress, Pending) sit in coloured pills, never plain text.
- **R5** All cards share one corner radius and one gap size across the page.
- **R7** Copy only images the real app can fill with real user data; drop demo-only pictures.
- **R11** Each colour means one thing, and that colour is used for the item's icon, number and chart bar alike.
- **R13** Every list item gets a small icon in its own tinted square; a list never reads as bare text.

## Shell (header and sidebar)

- **R1** The header and the main content never share a background colour; the header stands visibly apart.
- **R2** The sidebar, the header and the page body each get their own background.
- **R22** The active sidebar item is a solid filled pill, so the user always knows where they are.

## Dashboard home

- **R8** A personal welcome at the top greets the user by name with their own photo.
- **R10** The welcome speaks like a person, with a friendly line about the user's progress, not just a title.
- **R6** The welcome area shows only the user's one uploaded photo; no second cut-out or decorative person photo.
- **R3** A stat tile shows an icon, a small label and one big number.
- **R9** Each key number sits in its own soft-tinted card, so the page feels lively, not grey and flat.
- **R12** A small trend badge (for example +18.4%) shows whether a key number is going up or down.
- **R14** Progress shows as a bar or ring with the number beside it (89% and 89/100).
- **R15** An upcoming event card shows its date and duration, each with an icon, plus one clear action button.

## Lists and cards

- **R17** A page title carries a small count badge (for example "30 items") and one friendly line under it.
- **R16** One toolbar row holds the result count, search and filter; no grid/list view toggle.
- **R21** A few simple tabs above a list split it by status (All, Finished, Not started). Use a filter instead when the options are many or are combined.
- **R18** An item card has a picture, a title and small meta with icons (for example parts, users).
- **R23** Every card for something a user might buy or choose shows its star rating and review count, for example 4.7 ★ (34).
- **R20** Cards side by side in a row share one height, so they line up.
- **R19** Long lists use page numbers. Use "Load more" only where the user opens an item on another page and comes back.

## Item page (product, course, any single item)

- **R24** The rating and review count sit right under the title, before the description.
- **R25** A discounted price shows the old price struck through beside the new one.
- **R26** One filled main button (for example Add to cart); the second action is a plain outlined button.
- **R27** A short trust line sits under the buttons (money-back guarantee, last updated date).
- **R28** Key facts sit beside the main button as a short label and value list (for example level, language, duration).
- **R35** Each key fact has a small icon.
- **R29** The item's details are stacked sections down one page (About, Contents, Reviews), with optional sticky jump links; nothing hidden in tabs.
- **R30** A call or chat help button sits near the buy card, only for costly or complex items.

## Focus page (a lesson, a task, any page for one piece of work)

- **R31** The main menu, footer and banners go away; a slim top bar keeps the title, a Back button and progress. The sidebar swaps its menu for the item's outline.
- **R32** The outline marks each finished part with a check mark and shows a done count.
- **R34** Each outline group shows done/total and its time (2/5 · 4.4 min); each part shows its own length.
- **R33** There is one clear way to the next part: a Next button or auto-play.

## Quiz

- **R43** The quiz name and the item it belongs to sit at the top.
- **R36** The user's position shows, for example "Question 1 of 5", with a progress bar or numbered steps.
- **R44** One question per screen, with Next to move on.
- **R38** Each answer is a full-width row, clickable anywhere, with one clear Next button below.
- **R45** Answer options carry letters (A, B, C).
- **R46** The chosen answer is clearly highlighted before moving on.
- **R37** A time limit shows as a red countdown near the question.
- **R39** The result page opens with a summary: correct count, wrong count, total score.
- **R40** Each answer can be reviewed afterwards, right in green and wrong in red.
- **R47** Each reviewed question shows the points earned (3/3) beside a Correct or Incorrect tag.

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
- **R54** It says how many attempts are left, with a clear Retake button.

## Assignments

- **R41** Each assignment shows its due date clearly, ideally with time left ("3 days remaining").
- **R42** A summary shows counts by status (pending, submitted, graded).

## Notifications and their settings

- **R58** The bell shows how many are unread (a number badge or a "new" count).
- **R59** Each notification has a photo or icon, one line of what happened, and time ago.
- **R60** Unread items carry a small dot.
- **R61** The dropdown ends with "See all notifications"; a small gear opens the settings.
- **R62** The full notifications page uses the same item as the dropdown, with the person's name in bold.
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

- **R20 equal card heights vs digital-copy "no `h-[...]`":** digital-copy wins. Get equal heights from the flex row stretching its children, never from a fixed height.
- **R31 focus page hides the menu and footer vs digital-copy C14 (a page never renders or hides Header, Footer or `<main>`):** digital-copy wins on how. Put focus pages under their own route layout in `src/layout/` that places only the slim top bar and the outline sidebar around `<Outlet>`.
- **R72 two-column fields vs digital-copy W19 (a short field's width follows its value):** digital-copy wins on widths. Two columns are `w-[48%]` flex children; short fields (pin, phone, date) stay narrow inside them.
- **R73 and R26 main buttons vs digital-copy dead space (no button stretched to fill a row):** digital-copy wins. The button keeps its content width.
- **R19 page numbers:** use digital-copy's own `Pagination` component and `usePagination` hook; don't build a new pager.
- **R37 red countdown, R40 green and red answers, R9 tints, R1 and R2 backgrounds vs the site's colour rules:** the site's colours win. Use the site's own warning, success and tint colours. If the site has none (the LMS palette has no red), use the closest palette colour and say so in the report.
- **R29 (no tabs on an item page) vs R21 and R70 (tabs):** no clash. R29 is about an item's details only; R21 and R70 keep their tabs.
- **aos-copy:** no clash. aos-copy decides how blocks arrive on scroll; these rules decide what is on the screen.
