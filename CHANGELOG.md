# Changelog

## [1.4.4]

- While the year is still going, the cover now says to come back in January to see the whole year, instead of December.
- On a Kindle, a sharing session longer than about 15 minutes without a touch no longer makes KOReader's auto suspend spin in a loop that could freeze the e-reader when it went to sleep. The loop is a bug in KOReader, already fixed for its next version.

## [1.4.3]

- While sharing, the power button puts the e-reader to sleep again, which ends the session. The e-reader still stays awake on its own while the screen is open.
- The network port opened for sharing only accepts connections from private networks, and a port that cannot be opened stops sharing with a message.
- When the e-reader sleeps while sharing, the message about it shows up after waking, instead of being drawn over the sleep screen.
- On devices with keys, the back key goes back from the share screen to the cards, and both screens close properly when KOReader quits.
- Titles in capital letters on the cards keep accented letters such as ä, è, ö and ø.

## [1.4.2]

- Covers of PDFs, CBZs and other books without a title in their metadata now show up, found by file name. Before, those books got a generated cover.

## [1.4.1]

- Books marked as finished in KOReader count as read to the end when the statistics don't show them, for example after a reset: on the books card, the timeline and the summary. They need at least 90% read and to be in KOReader's reading history.

## [1.4.0]

- In books where you turned on KOReader's stable page numbers, pages count in them: the year, the biggest day, the devoured book, the pace and the other cards with pages. Other books keep counting screen pages.

## [1.3.2]

- The share screen says the address can also be typed in any browser, on a computer too.

## [1.3.1]

- The Book Rewind cover on the sleep screen while the plugin is open.

## [1.3.0]

- **Save all** on the share page saves every card together in a zip file.
- Every card now redraws the whole screen with a flash, to reduce the ghost of the previous card.
- A checkbox on the cover flashes the screen twice on each card, for screens where one flash still leaves marks.
- On color e-ink, cards use the color modes of the screen, the same KOReader uses for covers.
- Texts on the share page and screen say "e-reader" instead of "Kindle".
- On the summary card, "Author" and "Month" are now "Top author" and "Best month".

## [1.2.0]

- Three themes: gray for black and white screens, a palette tuned for color e-ink, and a vibrant one for phones. Your device picks its own.
- Every card now has its own background, with shapes that fit its subject: stars, clouds, pages, hills. All themes share the same art.
- The hours card changes with your favorite time of day: morning and afternoon have the sun instead of the moon.
- **Share** replaces **Save Images**. It shows a QR code, and a browser on the same Wi-Fi network gets your recap, with moving backgrounds and a choice of theme. Saved images come in story size, 1080x1920. Nothing is stored on the e-reader anymore, and images saved by older versions stay where they are.
- New drawings for book spines and generated covers. The summary card carries a Book Rewind seal, and the warranty line on the About card is clearer.
- Fixed the sand of the hourglass, which crossed the glass, and the checkered flag of the Marathoner, which now has true squares.

## [1.1.1]

- A book opened again after it was finished keeps the day it reached the end. Before, looking something up months later moved it in the timeline, made the devoured book take longer, and could create a slow burn or a book that waited.
- A book read in a single day and opened again later can now be the book read in one day.
- The pages of your biggest day and the page where a book stopped follow the same rules as the rest of the cards, even after a change of font size.
- The reread card counts readings to the end, so turning pages back and forth no longer adds readings.
- Generated covers no longer print labels such as "Windows User" as the author, and a title shared by different books no longer brings the cover of another book.
- If Book Rewind cannot open, a notice appears and the screen rotation is restored. A card that cannot be drawn shows a message, and the others stay available.
- Saving images removes the images of that year left by an older save with more cards.
- Covers load faster in large libraries, and opening a year uses less memory.

## [1.1.0]

- 17 wildcard cards for what stands out in your year, with up to 3 per year: comebacks after a pause or after years, a book that waited for you, a book read in a single day, slow burns, rereads, series runs, books read at once, books you almost finished, your shortest and longest books, your most marked book, the first and last books of the year, your reading ritual, nights past midnight, a day to remember and each book's pace.
- Series are also recognized from the title, since most files have no series metadata.
- Cards drop site marks, website addresses, edition tags, "Microsoft Word" prefixes and file extensions from titles.
- Generic labels such as "Unknown" and "Windows User", websites and very short names no longer count as authors, and several authors in one field are separated.
- Very long titles no longer leave the screen, cut sentences short or overlap the drawing on generated covers.
- The secondary trait is now a small label right below the profile card: "With traits of...".

## [1.0.0]

First public release.

- Up to 18 illustrated cards with your year of reading, in English, Portuguese and Spanish.
- Shelf, year map, 24-hour clock, timeline of finished books, devoured book, top author and comparison with the previous year.
- Reading profile with eight illustrations, chosen by your strongest trait, with the next one as a secondary touch.
- Book covers, with a generated cover for books that have none.
- Card images saved to KOReader's screenshots folder.
- Everything stays on the device, with no internet.
