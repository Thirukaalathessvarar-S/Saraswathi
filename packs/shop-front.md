---
name: saraswathi-shop-front
description: Saraswathi pack for buyer item pages: a product page, a course sales page, a plan page. Load it with the core SKILL.md, never alone.
---

# Saraswathi shop-front pack

These rules add to the core SKILL.md for a page where a buyer looks at one item to choose or pay for it. Everything in the core still holds, and the core's clash order still decides when rules clash.

## Item page for buyers

- **R24** The rating and review count sit right under the title, before the description.
- **R23** Every card a buyer chooses from shows its star rating and review count, for example 4.7 ★ (34). In a staff list, a rating column is optional.
- **R25** A discounted price shows the old price struck through beside the new one.
- **R80** A price always says what it covers and when it is paid. A price never sits beside "no payment needed" or "costs nothing today" without a date. When the data has no payment date, show the price with what it covers, leave out any "nothing today" line, and list the missing date in the report.
  Sources: Saraswathi round 1 audit (course #2); Baymard checkout abandonment (https://baymard.com/blog/cart-abandonment-rate): "Extra costs too high" 40%, "couldn't see / calculate total order cost up-front" 12%.
- **R77** A sticky action bar on phones appears only after the page's own main button has scrolled out of view. It is the same action, not a second filled button, and it never covers the content or a focused link.
  Sources: Saraswathi round 1 audit (course #1); The Good, "Sticky add to cart" (https://thegood.com/insights/sticky-add-to-cart/): "show it after they've already scrolled past ... the buy box area", with examples from Gymshark, Skims and Ruggable.
- **R27** A short trust line sits under the buttons (money-back guarantee, last updated date).
- **R28** Key facts sit beside the main button as a short label and value list (for example level, language, duration).
- **R35** Each key fact has a small icon.
- **R29** The item's details are stacked sections down one page (About, Contents, Reviews), with optional sticky jump links; nothing hidden in tabs.
- **R30** A call or chat help button sits near the buy card, only for costly or complex items. Only where the site has a help or chat channel.

## Phones

- **R82** On a phone, keep every part of the computer page, in this order: the title block; then the main button with the price and key facts (R28); then the main column; then the rest of the side column. A side grid or list (for example an exam's question grid) becomes a one-row strip above the main content (R98), not a block below it.
  Sources: Saraswathi round 1 audit (course #5, exam #7) and round 2 audit (course #3); Capterra Canvas p1; Capterra Moodle p1 and p2; Capterra Blackboard p1; George Mason student LMS survey (293 students picked "better mobile access"); Coursera course page at phone width (https://www.coursera.org/learn/python/): Enroll, modules, rating, level and schedule under the title; Udemy course page at phone width (https://www.udemy.com/course/100-days-of-code/): price and buttons under the title, then the side card's "This course includes" list.

## When rules clash in this pack

- **R29 (no tabs on an item page) vs R21 and R70 (tabs):** no clash. R29 is about an item's details only; R21 and R70 keep their tabs.
- **R82 (side column last on phones) vs R28 (key facts beside the main button):** R28 wins on phones for the buy block. The main button, price and key facts move up under the title as one block; the rest of the side column goes after the main column.
