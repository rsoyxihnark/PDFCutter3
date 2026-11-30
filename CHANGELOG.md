# Changelog

## 1.4.2

- Fixed a long PDF name cutting off its page count in the bar in the Files box.
- Fixed a long error in the bar in the Files box being cut off with no sign that there is more.

## 1.4.1

- PDF Cutter now uses the current ttkbootstrap, with the same look, so a future ttkbootstrap update will not stop the window from opening.

## 1.4.0

- PDF Cutter now has its own icon on the window, in the taskbar and on PDF_Cutter.exe in Windows Explorer.
- The title bar is now dark to match the rest of the window.
- The window now fades in gently when PDF Cutter starts.
- The loaded PDF and its page count now sit in a bar in the Files box, with a green dot when it is ready and a red one when it cannot be read.
- Dragging a PDF over the window now turns the bar in the Files box blue and says Release to load this PDF.
- The Drop a PDF anywhere in this window to load it hint now sits at the right end of the bar in the Files box.
- Extract pages/ranges into one PDF and Split into parts of N pages are now two tabs side by side, showing only the box the chosen one needs.
- The Operation box now shows what a job will save, such as 45 pages → 5 files, report_part1_p1-10.pdf to report_part5_p41-45.pdf.
- The tip to use 1 for single-page PDFs now sits beside the Pages per part (N) box.
- The status bar now shows how far a job has got as a percentage beside the progress bar.
- The version you are running now also shows in the top right corner of the window.
- Choosing a file or folder with Browse..., or dropping a PDF, now shows the end of the path, so the name is never hidden.
- Buttons, tabs and the Open output folder when done box now show a hand pointer when you point at them.
- The Extract · Split · Save line under the title is now easier to read.
- The Files and Operation boxes now sit closer together, without the line between them.

## 1.3.4

- Fixed links in some PDFs, such as ones saved from a web browser, leading nowhere in the new file.

## 1.3.3

- Fixed links, highlights and comments being left out of the new file for some PDFs.
- Fixed a page with links to other pages still bringing those pages into the new file in some PDFs.

## 1.3.2

- Fixed a page with links to other pages, such as a table of contents, bringing those pages into the new file and making it far too big.
- Fixed PDFs with a great many links between pages failing to extract or split.
- Fixed links between pages saved into the same new file not taking you to the right page.
- Links to pages that are left out of the new file are now removed instead of leading nowhere.

## 1.3.1

- Fixed a password left in the Password (optional) box from another PDF stopping a PDF that needs no password from opening.

## 1.3.0

- The Pages per part (N) box now marks what you type with a tick or a cross and says what is wrong, so a mistake shows up before you press Start.
- The status bar now turns green when a split is ready to run, the way it already did when extracting.

## 1.2.0

- The File version column in Windows Explorer now shows which version of PDF Cutter you have.
- The Details tab of the PDF_Cutter.exe properties now carries the program name and description as well as the version.

## 1.1.0

- The page range box now says exactly what is wrong with what you typed, instead of only that something is wrong.
- A split that fails partway now clears away the files it had already made, so running it again gives you clean names.

## 1.0.1

- Typing an output folder no longer stalls the window while it re-reads the input PDF.
- The Open button beside the output folder now updates as you type instead of a moment later.

## 1.0

- PDF Cutter is now a ready-to-run Windows program, so there is nothing to install.
- Pull any mix of single pages and page ranges out of a PDF into one new file.
- Split a PDF into parts of a chosen size, or into one file per page.
- Open password-protected PDFs by typing the password.
- Load a PDF by dropping it anywhere on the window.
- The page range box marks what you type with a tick or a cross, so a mistake shows up before you start.
- A progress bar follows the work, and Cancel stops it and clears away the files it had started.
- Pick the output folder and the name your new files are built from, and have the folder open as soon as the job finishes.
- The window opens on whichever screen the mouse is on.
- The title bar shows which version you are running.
