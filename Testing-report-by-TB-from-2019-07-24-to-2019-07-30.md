By @timburg1

All tests were performed between 24/7/2019 and 30/7/2019 and were
repeated at least twice in order to confirm the described behaviour.

Conventions used in this document:
==================================

In order to avoid confusion, the following port names are used as a
convention throughout this document:

USB-PC = rearmost USB port for computer connection

USB1 = media port nearest the rear

USB2 = media port nearest to the SD card slot.

Power up Tests.
===============

Test 1:
-------

-   Activity as cells initialise

-   Sometimes the reading surface is completely blank, but more usually
    an l or b symbol appears in/around cell10 of line 1.

-   The state of the reading surface is maintained for around 30 seconds
    until the cells begin to populate with the product
    information screen.

A "Please wait" message would be better than a blank reading surface,
just to reassure the user that the unit hasn't crashed/powered down.

Library Menu
============

Unless otherwise stated, all tests were performed with the USB pen drive
fitted to the rear port of the Canute.

Test 1:
-------

-   War and Peace downloaded from Project Gutenberg as plain text and
    converted to .brf using Duxbury, the result being 2913kb.

-   Approximately 2000 copies of this file copied to a USB pen drive and
    inserted into the Canute.

-   Browsing the files within the Library Menu worked fine, with no
    issues using Forward and Back buttons.

-   Loading an instance of the file took approximately 27 minutes.

-   During the loading process, the Library Menu stayed on the reading
    surface, with no tactile indication of progress. The unit emits an
    audible double-clicking sound effect which I assume is a "busy"
    indicator, but this is not mentioned in the manual. Again a "Please
    wait" or "Loading..." message on the reading surface would reassure
    the user that something was actually happening.

Query: the "For cleaning and testing" entry in the Library opens a file
consisting of dot pairs. This is presumably a diagnostic, but it is not
described in the manual, so is somewhat confusing.

Test 2:
-------

-   All copies of the War and Peace file were removed from the USB pen
    drive, except for 1, in order to test if the number of files had an
    impact on loading time.

-   Loading the remaining instance of the file still took approximately
    27 minutes.

Test 3:
-------

-   Paradise Lost downloaded from Project Gutenberg as plain text and
    converted to .brf using Braille Blaster, the result being 424kb.

-   Both the .brf and the original .txt files of Paradise Lost were
    added to the USB pen drive.

-   The .txt version of the file was not listed in the Library Menu,
    which I assume is correct behaviour given that the manual says that
    only .brf and .pes files are supported.

-   Loading of the .brf version of Paradise Lost was begun at 11:26 and
    was still continuing at 12:54 with no error message or progress
    report apart from the intermittent double-click sound effects.

-   Unit powered off so as not to waste further test time.

-   Unit powered on again to check that the aborted load didn't cause
    any issues - all appears fine.

-   Browsing the files within the Library Menu worked fine.

-   Loading an instance of the file took approximately 27 minutes.

-   During the loading process, the Library Menu stayed on the reading
    surface, with no indication of progress. Again a "Please wait" or
    "Loading..." message would reassure the user that something was
    actually happening.

Test 4:
-------

-   Inspected the contents of the USB pen drive using Windows and found
    the following files in addition to the original book files:

canute.Paradise Lost.brf.txt, 09/07/2019, 05:35, 1kb

canute.War and Peace.brf.txt, 09/07/2019, 05:38, 1kb

-   Inspection of the file contents indicates that they hold the current
    page for the specified book along with an array/dictionary
    of bookmarks. This is not mentioned in the manual, leaving these
    files vulnerable to users deleting them then raising support calls
    when they are not returned to their last-read page and/or their
    bookmarks have disappeared.

-   The date/time stamps on the files are not accurate, but I could find
    no method of setting the time and date on the unit.

-   It is interesting that the time stamp for War and Peace is later
    than that for Paradise Lost (3 minutes difference), despite Paradise
    Lost being the last file that I accessed.

Test 5:
-------

-   Paradise Lost is made up of 10 books, so these were extracted from
    the original text file to create 10 individual text files. These
    files were then saved as .brf using Braille Blaster.

-   All Canute\*.txt files were deleted from the USB pen drive.

-   The new Paradise Lost files were added to the USB pen drive and
    inserted into the Canute, which was then powered up.

-   The Library Menu was activated and once the first list of files
    appeared the Forward button was immediately pressed to bring up the
    next page of file names.

-   The second page of files appeared very quickly, so the Back button
    was pressed, the list refreshed in about 2 minutes. However, the
    double-click sound effect continued to be heard for about another 4
    minutes, when the reading surface refreshed itself. The sound effect
    then continued for another 8 minutes. Query: is this due to the
    background generation of the Canute\*.txt files? Whatever the
    reason, this should be documented in the manual.

-   Paradise Lost 02 was then selected, which loaded almost immediately.

Test 6:
-------

-   With a file open, the USB pen drive was disconnected with the result
    that the reading surface refreshed and showed the initial product
    screen, as might be expected. This behaviour is not documented in
    the manual.

Test 7:
-------

-   The USB pen drive was inserted into the Canute whilst the power was
    turned on and the initial product screen was shown. The reading
    surface refreshed after a couple of seconds, but no other change
    was noticeable.

-   Bringing up the Library Menu showed the contents of the drive
    displayed correctly.

Test 8:
-------

-   The USB pen drive was removed and one of the .txt files was renamed
    as BRF Test.brf.

-   The drive was re-inserted into the Canute and the Library
    list activated.

-   File list 1:

1 &gt; Library Menu

2 &gt; Canute 360 by Bristol Braille

3 &gt; For cleaning and testing

4Paradise Lost (this is the original, large file)

5 &gt; Paradise Lost 01

6 &gt; Paradise Lost 02

7 &gt; Paradise Lost 03

8 &gt; Paradise Lost 04

9 &gt; Paradise Lost 05

-   Pressed Forward and the second page of files was displayed:

1 &gt; Library Menu

2 &gt; Paradise Lost 06

3 &gt; Paradise Lost 07

4 &gt; Paradise Lost 08

5 &gt; Paradise Lost 09

6 &gt; Paradise Lost 10

7 &gt; War and Peace

-   This is all as expected, though I have twice encountered the "For
    cleaning and testing" entry appearing in both the first and second
    lists, but have been unable to recreate this on demand with
    reproducible steps. It is also worth noting that the BRF test.brf
    file is not listed, which is correct in the sense that it is, in
    fact, a text file masquerading under false pretences, but it is only
    correct if the code is doing some underlying check on the contents
    of the file. If the listing is based purely on file extension then
    the fake file should be listed.

Test 9:
-------

-   Pressing the 1&gt; button from the file listing (identified as
    "Library Menu") returns the user to their active book. Maybe this
    label is confusing? In any case, the behaviour is not documented in
    the manual.

Test 10:
--------

-   Placed some large (above 1mb) .brf files onto an SD card.

-   Powered up the Canute

-   Inserted the SD card into the Canute.

-   Activated the Library Menu

-   The built-in "Canute" and "For Cleaning" titles were listed, but no
    files were visible from the XFAT-formatted SD card.

-   The Double-click sound effect started and continued for about 15
    minutes, when the unit was powered off due to no visible activity.

Test 11:
--------

-   Placed the smaller Paradise Lost individual .brf and .txt files onto
    the SD card after deleting the larger files.

-   Powered up the Canute

-   Inserted the SD card into the Canute.

-   Activated the Library Menu

-   The "Canute" and "For Cleaning" titles were listed, but no files
    were visible from the XFAT-formatted SD card.

-   A "b" symbol was displayed around column 7, line 4 and the
    double-click sound effect started to play, continuing until
    power-off around 10 minutes later.

Test 12:
--------

-   Same as the previous test, but with the SD card inserted into the
    Canute before power-up.

-   The "Canute" and "For Cleaning" titles were listed, but no files
    were visible from the XFAT-formatted SD card.

-   Turned off after 10 minutes, as no progress was evident

Test 13:
--------

-   Same as the previous test, but with the SD card formatted as FAT32.

-   All appropriate files were listed correctly.

-   Loaded Paradise Lost 01 with no problems and no significant delay.

Test 14:
--------

-   Same as the previous test, but with the SD card not inserted
    at power-up.

-   The SD card was inserted after completion of the start-up sequence.

-   Activated the Library Menu.

-   The "Canute" and "For Cleaning" titles were listed, but no files
    were visible on the XFAT-formatted SD card.

-   No "b" symbol was displayed around column 7, line 4 this time, but
    the double-click sound effect started to play.

-   After approximately 1 minute the reading surface reverted to its
    power-up state with no user intervention.

-   Activated the Library Menu again.

-   All appropriate files were listed correctly.

-   Loaded Paradise Lost 01 with no problems and no significant delay.

Test 15:
--------

-   Deleted all canute\*.\*.\* files from the USB pen drive and renamed
    all the .brf and .txt files.

-   Powered up the Canute with both the USB pen drive and SD
    card inserted.

-   Activated the Library Menu

-   Files listed on page 1:

1 &gt; Library Menu

2 &gt; Canute

3 &gt; For Cleaning

4 &gt; Paradise Lost

5 &gt; Paradise Lost 01

6 &gt; Paradise Lost 02

7 &gt; Paradise Lost 03

8 &gt; View System Menu

9 &gt; View Library Menu

-   The double-click sound effect started to play and continued for over
    10 minutes with no update of the reading surface.

-   Pressed the Forward button

-   The Sound effects were still playing after a further 10 minutes with
    no reading surface update, so the unit was turned off.

Test 16:
--------

-   Powered up with the USB pen drive fitted to the USB2 socket and an
    SD card fitted into its slot.

-   Activated the Library Menu

-   Files listed on page 1:

1 &gt; Library Menu

2 &gt; Canute

3 &gt; Cleaning

4 &gt; Paradise Lost

5 &gt; Paradise Lost 01

6 &gt; Paradise Lost 02

7 &gt; Paradise Lost 03

8 &gt; Paradise Lost 04

9 &gt; Paradise Lost 05

-   The Double-click sound effect was heard for around 1 minute then
    some kind of Braille refresh occurred, but I couldn't make out what
    had changed on the reading surface.

-   Double-clicking started.

-   Pressed Forward

-   A reading surface refresh occurred, but no readable difference in
    content was observed.

-   Pressed Forward again and the next page of the library was listed:

1 &gt; Library Menu

2 &gt; Paradise Lost 06

3 &gt; Paradise Lost 07

4 &gt; Paradise Lost 08

5 &gt; Paradise Lost 09

6 &gt; Paradise Lost 10

7 &gt; Tim (full version)

8 &gt; Tim 01

9 &gt; Tim 02

-   Pressed Forward and got the next page of files:

1 &gt; Library Menu

2 &gt; Tim 03

3 &gt; Tim 04

4 &gt; Tim 05

5 &gt; tim 06

6 &gt; tim 07

7 &gt; Tim 08

8 &gt; Tim 09

9 &gt; Tim 10

-   Pressed Forward and got the next page of files:

1 &gt; Library Menu

2 &gt;

3 &gt;

4 &gt;

5 &gt;

6 &gt;

7 &gt;

8 &gt;

9 &gt;

-   It could be argued that this last page should not be displayed as
    there are no contents. However, it would seem that having two media
    devices inserted using the middle USB and the SD card does list the
    contents of both devices correctly.

-   Pressed Back and the correct previous page contents were displayed.

-   Pressed Back again and the correct page contents were displayed.

-   Pressed Back for a third time and the correct page contents
    were displayed.

-   Pressed Back for a fourth time and no reading surface update
    occurred, which is correct.

-   The device continued to issue the double-click sound effect during
    all of this activity, for no apparent reason. This only stopped at
    power-off after being played for about 20 minutes in total.

Test 17:
--------

-   Powered up with the USB pen drive fitted to the USB socket located
    next to the SD card slot. No SD card was fitted.

-   Activated the Library Menu and got the correct contents listing:

1 &gt; Library Menu

2 &gt; Canute 360 by Bristol Braille

3 &gt; For cleaning and testing

4 &gt; Tim

5 &gt; tim 01

6 &gt; tim 02

7 &gt; Tim 03

8 &gt; Tim 04

9 &gt; Tim 05

-   Pressed Forward

1 &gt; Library Menu

2 &gt; Tim 06

3 &gt; Tim 07

4 &gt; Tim 08

5 &gt; tim 09

6 &gt; tim 10

-   Pressed Forward and nothing happened (correct, as there are no
    more files)

-   Pressed Back and the first page of contents was correctly displayed,
    though double-clicking started and continued for the next 5 minutes
    until power-off.

Test 18:
--------

-   Powered up with USB pen drives fitted to both sockets. No SD
    card fitted.

-   Activated the Library Menu and got the correct contents listing:

1 &gt; Library Menu

2 &gt; Canute 360 by Bristol Braille

3 &gt; For cleaning and testing

4Paradise Lost

5 &gt; Paradise Lost 01

6 &gt; Paradise Lost 02

7 &gt; Paradise Lost 03

8 &gt; Paradise Lost 04

9 &gt; Paradise Lost 05

-   Pressed Forward and got the correct contents after about 30 seconds
    delay:

1 &gt; Library Menu

2 &gt; Paradise Lost 06

3 &gt; Paradise Lost 07

4 &gt; Paradise Lost 08

5 &gt; Paradise Lost 09

6 &gt; Paradise Lost 10

7 &gt; Tim (full version)

8 &gt; Tim 01

9 &gt; Tim 02

-   Pressed forward.

-   No reading surface update was observed after about 5 minutes, so
    pressed Forward again and got the correct next page:

1 &gt; Library Menu

2 &gt; Tim 03

3 &gt; Tim 04

4 &gt; Tim 05

5 &gt; tim 06

6 &gt; tim 07

7 &gt; Tim 08

8 &gt; Tim 09

9 &gt; Tim 10

-   Pressed Forward and, correctly, there was no update

-   Pressed Back and the reading surface updated to the correct page

-   Pressed Back again and the reading surface updated to the correct
    first page of contents

-   Again, the double-click sound effect was playing for all of the
    operations after activating the Library Menu and were still playing
    at power-off.

Test 19:
--------

-   Renamed files on the SD card and the second USB pen drives to aid
    recognition: Tim\*.\* renamed to USB2\*.\* and Alice In
    Wonderland.\* renamed to SD\*.\*. The complete Paradise Lost file
    was removed completely, leaving Paradise Lost 01 through Paradise
    Lost 10.

-   Powered up with USB pen drives (USB1 contains Paradise Lost\*.\*,
    USB2 contains USB2\*.\*) fitted to both sockets and an SD card
    fitted to its slot.

-   Activated the Library Menu. The following files were listed:

1 &gt; Library Menu

2 &gt; Canute 360 by Bristol Braille

3 &gt; For cleaning and testing

4 &gt; Paradise Lost 01

5 &gt; Paradise Lost 02

6 &gt; Paradise Lost 03

7 &gt; Paradise Lost 04

8 &gt; Paradise Lost 05

9 &gt; Paradise Lost 06

-   Pressed Forward and got the following file listing:

1 &gt; Library Menu

2 &gt; Paradise Lost 07

3 &gt; For cleaning and testing

4 &gt; Paradise Lost 08

5 &gt; Paradise Lost 09

6 &gt; Paradise Lost 10

7 &gt; SD

8 &gt; USB2

-   After about 30 seconds the reading surface refreshed with no user
    intervention and re-ordered to show:

1 &gt; Library Menu

2 &gt; Paradise Lost 07

3 &gt; Paradise Lost 08

4 &gt; Paradise Lost 09

5 &gt; Paradise Lost 10

6 &gt; SD

7 &gt; USB2

-   Pressed Menu and was returned to the Canute start-up display instead
    of activating the Main Menu itself.

-   Pressed Menu again and the Main Menu appeared. This double-Menu
    press was repeatable. I would have expected pressing Menu from
    within a sub-Menu (i.e. Library) to have taken me back up a level
    rather than cancel the Menu, but this is still acceptable so long as
    the behaviour is documented.

\
System Menu
===========

Test 1:
-------

-   Activated the System Menu then selected Shutdown.

-   The Canute powered-down in the same manner as pressing the power
    button, as expected.

-   The documentation does not describe if there is any difference
    between this Menu option and using the power button, or any
    reassurance that the 2 methods are equivalent (if they are, why have
    this Menu option at all?).

Test 2:
-------

-   Removed all media then powered up.

-   Activated the System Menu then selected Backup log to USB stick.

-   The double-click sound effect plays, but no error message is
    displayed to indicate that there is no USB media present.

-   No documentation of this feature appears in the manual.

-   Pressed Menu and the Canute start-up display was shown, but the
    double-click sound effect continued until power-off.

Test 3:
-------

-   Inserted a pen drive into USB2 then powered up.

-   Activated the System Menu then selected Backup log to USB stick.

-   The double-click sound effect plays, but there was no message to
    indicate what is happening.

-   Pressed Menu and the Canute start-up display was shown, but the
    double-click sound effect continued until power-off.

-   Inspection of the USB pen drive contents on a Windows PC showed no
    additional file(s), so no log appears to have been processed.

-   Test 4:
    -------

-   Inserted an SD drive into the Canute then powered up.

-   Activated the System Menu then selected Backup log to USB stick.

-   The double-click sound effect plays, but there was no message to
    indicate what is happening or that a USB drive is required.

-   Pressed Menu and the Canute start-up display was shown, but the
    double-click sound effect continued until power-off.

-   Inspection of the SD drive contents on a Windows PC showed no
    additional file(s), so no log appears to have been processed.

Test 5:
-------

-   Inserted an SD drive into the Canute then powered up.

-   Activated the System Menu then selected Select Language.

1 &gt; Language: English UEB G2

2 &gt; English UEB Grade 2

3 &gt; English UEB Grade 1

Selected Grade 1

-   The Main Menu was shown and rendered in UEB Grade 1.

-   Pressed Menu to cancel the menu. The reading surface showed the
    active book rendered as Grade 2, which is correct according to
    the manual.

-   Activated the System Menu then chose Select Language.

-   Selected Grade 2

-   The Main Menu was shown and rendered in UEB Grade 2, except for the
    file name, which makes sense.

-   Pressed Menu to return to the book which was rendered, correctly, in
    Grade 2.

\
Main Menu
=========

Test 1:
-------

- Loaded a book.

- Pressed Menu then selected Go To Page.

- Used the line number buttons to select page 1 then pressed Forward.
The first page of the book was displayed.

- Pressed Menu then selected Go To Page.

- Used the line number buttons to select page 10 then pressed Forward.
The reading surface was updated to display the required page.

- Pressed Back and was taken to the previous page (i.e. page 9). This is
slightly confusing, as the wording of the manual seems to indicate that
I should have been taken to the "last page that was read" (i.e. page 1).
Is this a bug? If so, is the issue with the code or the manual?

- Note that I found the wording describing the Undo function of the Back
button when using Go To Page confusing, as the actual functionality
completely deletes the input page number, ready for you to try again. It
would be better if this button deleted one digit at a time then have the
function described as "backspace" rather than "undo".

Test 2:
-------

- Loaded a book.

- Pressed Menu then selected Go To Page.

- Navigated to page 1.

- Pressed Menu then selected Insert Bookmark at Current Page. There was
no feedback to confirm success, though the double-click sound effects
started to play.

- Selected Go To Page.

- Navigated to page 3.

- Pressed Menu then selected Insert Bookmark at Current Page. Again,
there was no feedback to confirm success, though the double-click sound
effects started to play.

- Selected Choose From Existing Bookmarks.

1 &gt; Book: Paradise Lost 01

2 &gt; Start Of Book

3 &gt; 3

4 &gt; End Of Book

- Setting a bookmark at page 1 obviously failed as the system does this
by default (Start Of Book). It could be argued that an error message
should have been displayed that would educate the user about this
special case, but the fact that there are special bookmarks for the
start and end of the book is covered in the manual.

- Selected bookmark 3 and was taken to the correct page.

- Pressed Menu then selected Choose From Existing Bookmarks.

- Selected Start Of Book and was taken to page 1.

- Pressed Menu then selected Choose From Existing Bookmarks.

- Selected End Of Book and was taken to the final page.

Additional Notes
================

-   I was unable to test the firmware update process, as no update was
    available for installation.

-   I sent a test email to the address provided in the manual, but have
    received no reply as of 12:00 30/7/2019.

-   I checked that the web site address provided in the manual
    is active. It is, but there is no content in the FAQ section.

-   Note that there is no documentation concerning which USB port
    to use. Devices can be fitted to both USB ports and/or the SD card
    reader at the same time? Testing indicates that some combinations
    work better than others.

-   Note that there is no documentation concerning supported formatting
    of USB/SD drives.

-   Note that there is no documentation concerning the computer USB port
    or the audio headphone jack. These should be described, even it is
    to say that they are provided for future features and do nothing
    for now.

Conclusion.
===========

The overall performance is timely and accurate, but the most important
bug from a user's perspective is the long load time for files of any
length. The War And Peace example is a little extreme, but was only a
factor of about 2 larger than typical titles available via the RNIB and
Project Gutenberg.

The lack of folder support for storage media will be a significant
problem in real-life operation, especially if large files need to be
broken up into smaller chapters to get around the slow loading issue.
Organising books into individual folders could significantly speed up
finding the file the user wishes to read, given a 10-second refresh time
for each page of the Library Menu. Given the capacity of modern storage
media, it is unreasonable to expect a user to only store a few tens of
files on the root of such media.

The double-clicking progress indication is very annoying when it gets
beyond about 30 seconds in duration, so managing its use would enhance
the user's experience and give confidence that nothing is going wrong
under the hood.