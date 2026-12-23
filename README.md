# Screen reader extension test pages

Two pages used to compare what screen reader browser extensions announce.

- `screen-reader-test-page.html` - **twenty checks**, from heading levels and landmarks down to a
  `div` dressed up as a button. Each section states what a working screen reader should say.
- `live-region-test-page.html` - **nine ways a page can announce something without moving focus**:
  `aria-live` polite and assertive, `role="status"`, `role="log"`, `role="alert"`, `aria-atomic`,
  `aria-relevant`, `aria-busy`, and `aria-live="off"`, which must stay silent. Plus a focusable
  control buried inside `aria-hidden` content.

Every section carries an "Expected" line, so you can judge a tool without taking anyone's word for
what it should have said.

## Using them

Open either page, turn your screen reader or extension on, and work through the sections. On the
live region page, press each button and listen: nothing on that page moves keyboard focus, so
every announcement should arrive on its own.

A control run matters more than it sounds. Run a real screen reader over the same page first,
write down what it says at each check, and compare the extension against that rather than against
your own expectations.

## A note on what these pages are

Parts of both pages are **wrong on purpose**: an image with no `alt`, a field labelled only by its
placeholder, a `div` acting as a button, text hidden from assistive technology. They are fixtures
for testing tools, not examples to copy.

Published so that anyone reading the comparison these pages feed can inspect the method and
disagree with it.
