# Changelog

What changed in each version of ClientLedger Trial Balance, newest first.
Versions with a suffix such as `-beta.1` are test versions (GitHub
pre-releases).

## 0.1.9

- **Installing with the app open:** Setup no longer tells you to close the app
  and start again. It asks, then closes the app for you the way File > Exit
  does, so the backup on closing is still made. It then waits while the app
  finishes closing and carries on.
- If the window was already closed but the app was still finishing (its
  backup, or stopping its database), Setup now simply waits for it.
- Claude Desktop's connection to the app no longer blocks Setup. Setup ends
  it. If Claude cannot reach the app after the update, quit Claude Desktop
  and open it again.
- If something still will not close after five minutes, Setup names it and
  asks before ending it.
- A silent install (winget, a script) closes an open app without asking, and
  never forces anything: it stops with a message instead.
- The uninstaller closes the open app the same way.

## 0.1.8

- **Year-end guide for Claude:** with Claude Desktop (or another AI app)
  connected, Claude now gets this app's own guide to a client's year-end
  through the connection, with nothing to install. Ask it for a year-end and
  it works phase by phase: reading what you upload, finding or setting up the
  client, roll forward, the prior year tie-out, lead sheets and tax codes,
  loading balances or entering activity, reconciling each area and proposing
  entries, M-1, the tax export check, a review memo and a client request
  list. It asks before it enters anything. With Read-only ticked it does the
  same work as a review and shows what it would enter.
- **General ledger review:** part of that guide. Give Claude the client's
  general ledger and it reads the transactions for likely problems, such as
  expenses that should be capitalized, loan principal or owner items in
  expense, mixed-up payees, duplicates and cutoff, then goes through what it
  found with you by question and answer.
- **Settings > Claude Desktop > Save the year-end skill...** saves the same
  guide as a file to upload in Claude Desktop (Customize > Skills), for those
  who want it in Claude's own Skills list.
- **Working Trial Balance report:** the last column no longer runs off the
  right edge of the page, and thin lines now separate the columns.

## 0.1.7

- **Clients:** "Ready for review" now means every lead sheet with accounts is
  signed by the preparer, or every checklist task is finished. A new status,
  "Reviewed", shows once the reviewer has signed every one. A signature the
  balances have moved under does not count.
- **Roll forward** starts on "Close income to retained earnings". Carrying
  every balance and starting every account at zero are still there.
- **Importing a trial balance:** lines that do not balance wait for an
  "Import anyway" tick before they can be imported.
- **Reconcile:** deleting an unfinished reconciliation asks first.
- **Locking a period:** the window says that a lead sheet can still be signed
  after the lock, and that a signature can no longer be removed.
- **Assign lead sheets** says when it has added the standard lead sheets to a
  client that had none.
- A period with no accounts reads "No balances yet" instead of "In balance".
- The version in the status bar no longer runs over the balance in a narrow
  window.
- **Claude Desktop:** a Read-only tick in Settings lets Claude read and
  report without changing anything. It starts unticked.
- **Ask the assistant** says where this app differs from the Vibe Trial
  Balance help pages.

## 0.1.6

- **Uninstalling** asks whether to delete all clients, documents and backups on
  this computer too. The answer is No unless you choose Yes, twice. The second
  copy of your backups is never deleted. Installing, updating and silent
  uninstalls still leave your data alone.
- **Claude Desktop:** uninstalling takes the app out of Claude Desktop's
  settings.

## 0.1.5

- **Switching periods or clients:** a screen could show the last period's
  figures under the new period's name until it was refreshed. Fixed on the
  trial balance, adjusting entries, bank transactions, tax codes, chart of
  accounts, compare periods, general ledger and prior year tie-out.
- **Closed periods** refuse new dates and checklist changes until they are
  unlocked.
- **Adjusting entries:** an entry changed from book to tax, or back, takes the
  next number of its new kind instead of failing.
- If the database stops unexpectedly, the app restarts it in a case where it
  used to give up.
- **Starting the app:** it could take Windows' secure password storage for
  unavailable and report the key to your books as missing when it was there.
- **Claude Desktop** can open a client without naming a period.
- Security updates to the parts the app is built from.
- Works with Vibe Trial Balance 0.1.59.

## 0.1.4

- **Statement Writer:** the first PDF on a new install no longer fails. The
  current portion of long-term debt has its own line under current
  liabilities in new statement sets. The compilation report names both years
  when two are shown, no longer mentions notes that are not there, and says
  that disclosures are left out (untick it on the Report tab for a client
  whose notes you attach). A report that still says "I (we)" can't be
  finalized until you choose I or We.
- **Starting out:** a new client with no accounts can import its balances.
  An import takes this year's columns when the file has last year's too.
- **Adjusting entries** take only the client's own accounts, and Claude's
  entries follow the same rules as the window's. An entry's lines stay in the
  order you entered them.
- **Bank reconciliation:** tick every row at once.
- **Lead sheets:** a tickmark lands where you click.
- **Firm server:** a period that has an accountant's report chosen opens here.
- **Templates:** General Business has an interest expense account.
- Changes made through Claude Desktop show as soon as you come back to the
  window. Long lists are no longer cut off, and headings are easier to see.

## 0.1.3

- If the key that opens your books goes missing from Windows' secure
  storage, the "stopped working" screen now offers **Start over from a
  backup…**: it sets your books folder aside (renamed, never deleted), and
  the next start offers your newest backup to restore. It checks first that
  the key is really gone, so a briefly locked keychain changes nothing.
- The app's saved keys now stay on this computer instead of travelling with
  a work (domain) Windows profile, where a profile sync could remove them.
  Keys saved by earlier versions are moved the next time they are read.

## 0.1.2

- Look at a lead sheet attachment in the app: **View** opens it with the
  ten-key tape (add up amounts typed or picked from the page, and paste the
  tape on the attachment after asking). A locked period's attachments open
  too, with the tape to copy; nothing is written on them. **Open in PDF
  program** (under More) opens it in your own PDF program as before.
- Documents: a PDF opens in the app with the ten-key tape (copy only);
  other files open in their own program.
- Setup asks whether to install for you only (the default, no administrator
  rights) or for all users of the computer (Program Files, administrator).
  An upgrade keeps the earlier choice. Your clients and backups stay with
  each person either way.

## 0.1.1

First release (an early version for testing), Windows x64 only, under the
VibeMyFirm Community License 1.0 (see LICENSE.md). Version 0.1.0 was
published under the MIT License on 2026-11-22 and withdrawn the same day; 0.1.1
is the same program under the new licence. Pro License Keys are not sold yet:
until they are, Professional Use of the 0.x test versions needs no key.

- Clients and periods: roll forward into the next year (carry balances or
  close income to retained earnings, recurring entries, W/P references),
  edit, lock and unlock a period; deleting a period or a client asks you to
  type its name and backs up everything first.
- Trial balances with book and tax adjusting entries and reclassifying
  entries (in the balances, never on the letter to the bookkeeper),
  prior-year comparison,
  a flux flag column, lead sheets, W/P references, tickmarks and notes, and
  Export to Excel.
- Prior year tie-out: put the bookkeeper's prior year (a file, a PDF read by
  AI, or keyed in) beside this app's, see what differs, and post the true-up.
- Chart of accounts: add, change and remove accounts (removed accounts are
  kept and can be brought back), change many at once, import a chart from
  CSV or Excel, copy from another client, units and tickmarks.
- Compare the open period with any other period of the client, and a
  general ledger with running balances, both exportable.
- Bank transactions: import OFX, QFX, QBO, QIF and CSV files (and PDF
  statements read by AI, when you ask), payee rules and payee memory, key in
  checks and deposits by hand, read a scanned sheet, classify, and
  reconcile.
- Tax codes for UltraTax CS, CCH Axcess, Lacerte, GoSystem Tax RS and a
  generic export; M-1 adjustments and their workbooks.
- Financial statements and reports as PDF, the Statement Writer, workpaper
  packages with all fifteen statements and reports, documents and
  checklists.
- A ten-key adding-machine tape beside every PDF: key in amounts or pick
  them from the page, check a total, keep the tape with the period.
- Stamp tickmarks and notes onto attached PDFs.
- Chart of accounts templates, the program's and your firm's, all editable.
- AI review and the assistant with your own Anthropic key, a local Ollama or
  an OpenAI-compatible server; Claude Desktop and other MCP apps can work in
  every area of the app, ten-key tapes included (never deleting a client or
  period, never your settings), and are told what they can only read.
- Firm server (off unless you turn it on): open a period from your firm's
  Vibe Trial Balance server, work offline, and send it back.
- Backup and restore: on close and daily, a second copy folder (OneDrive,
  Dropbox, USB), optional passphrase, a restore wizard, and moving to a new
  computer.
- Help > Check for updates opens this releases page; the app makes no update
  check of its own.
