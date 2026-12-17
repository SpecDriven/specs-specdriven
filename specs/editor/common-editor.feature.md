# Common Editor

**Created by:** vydra

**Updated by:** vydra

Common set of features for all editors: feature, scenario, task, etc.

## S1: Increase and decrease font size @v1 [published]

**Created by:** vydra

**Updated by:** vydra

Support Increase and decrease font size. Next to 'H'

## S2: Spell check @v1 [proposed]

Every field that holds prose has the browser's spell checker on: the Markdown editor's Write tab, the merge-conflict draft, the agent's message box, a bug report, an issue title, a test note. A misspelt word gets the browser's wavy underline and, on right-click, its suggestions; the desktop app offers the suggestions too, with "Add to Dictionary" for a word that is right. Fields that hold urls, names and code (test links, test names, attribute definitions, table cells) keep the checker off, where an underline would only be noise.

- **Given** Settings
- **When** the user turns the Spell check switch off
- **Then** no editor underlines a misspelt word, editors already open included
- **And** the choice is remembered on this device, like the theme; on is the default

[test: keep the checker off whatever the switch says, since a url is never misspelt : https://github.com/SpecDriven/specdriven-app/blob/main/tests/spellCheck.test.tsx#L160 ]
[test: is on when storage is unavailable, and a flip does not throw : https://github.com/SpecDriven/specdriven-app/blob/main/tests/spellCheck.test.tsx#L61 ]
[test: shows the checker's first few guesses only : https://github.com/SpecDriven/specdriven-app/blob/main/tests/contextMenu.test.ts#L68 ]
[test: has the edit verbs in any editable field : https://github.com/SpecDriven/specdriven-app/blob/main/tests/contextMenu.test.ts#L77 ]
[test: offers Copy over a selection in the text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/contextMenu.test.ts#L82 ]
[test: is nothing over plain text, or a selection of only whitespace : https://github.com/SpecDriven/specdriven-app/blob/main/tests/contextMenu.test.ts#L86 ]
[test: is on until switched off, and the choice is remembered on the device : https://github.com/SpecDriven/specdriven-app/blob/main/tests/spellCheck.test.tsx#L49 ]
[test: tells the browser to check prose in the Write tab, which CodeMirror turns off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/spellCheck.test.tsx#L75 ]
[test: has the checker on by default : https://github.com/SpecDriven/specdriven-app/blob/main/tests/spellCheck.test.tsx#L149 ]
[test: follows the switch off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/spellCheck.test.tsx#L153 ]
[test: leads with the suggestions, which replace the word when picked : https://github.com/SpecDriven/specdriven-app/blob/main/tests/contextMenu.test.ts#L34 ]
[test: says so when the checker has no guess, and still offers to learn the word : https://github.com/SpecDriven/specdriven-app/blob/main/tests/contextMenu.test.ts#L57 ]

## S3: web links are cickable @v1 [published]

**Created by:** vydra

**Updated by:** vydra

a webink of the format 'https://abc.com' should be clickable from the editor.

## S4: Font color @v1 [proposed]

A Font color button sits next to Bold in the editor's toolbar. It opens a menu of colors that read on the light theme and the dark one alike, plus Default color. Picking a color wraps the selected text in `<span style="color: …">…</span>`, the HTML most markdown tools render, since markdown has no color of its own; the Preview tab and pages published to Confluence show the text in that color. Picking a color for text that is already colored recolors it rather than nesting another span, and Default color takes the color off.

The Write tab shows colored text in its color too, not as the span that carries it: the span's tags are hidden, and show — receding, beside the text — only while the caret is at either end of the span or in a tag, never while it is in the text, so a click or a double-click in the word never shifts the word. The caret steps over a hidden tag to the span's edge, where the tags show and can be edited like any other markup.

- **Given** the Write tab with some text selected
- **When** the user clicks Font color and picks Red
- **Then** the selection is wrapped in a red span and stays selected
- **And** the Write tab shows the text in red, hiding the span's tags while the caret is in the text
- **And** the Preview tab shows it in red

[test: the button sits next to the Bold button : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L609 ]
[test: picking a color colors the selection; Default color takes it off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L616 ]
[test: ESC closes the menu and leaves the text alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L721 ]
[test: the Write tab shows the text in its color, with the tags hidden until the caret is on it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L660 ]
[test: the caret steps over a hidden tag, to the span's edge, where the tags then show : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L689 ]
[test: wraps the selection in a colored span, leaving the text selected : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L433 ]
[test: with nothing selected, leaves the caret inside an empty colored span : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L441 ]
[test: recolors a span the selection is in, rather than nesting another : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L449 ]
[test: recolors a span selected whole, tags and all : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L457 ]
[test: Default color takes the span off, and leaves plain text alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L464 ]
[test: offers colors every one of which is a color the preview accepts : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L473 ]
[test: shows a colored span in its color, with the markdown inside it read : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L519 ]
[test: reads no other style, and no color that could break out of one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L537 ]
[test: colored text keeps its color, the way Confluence stores one : https://github.com/SpecDriven/plugins/blob/main/plugins/confluence/test/confluenceStorage.test.ts#L54 ]

## S5: Highlight @v1 [proposed]

A Highlight button sits next to Font color. It opens a menu of highlights — translucent colors that read on the light theme and the dark one alike, over any text color — plus No highlight. Picking one puts the color behind the selected text, as `<span style="background-color: …">…</span>`; the Write tab, the Preview tab and pages published to Confluence all show it. Text that is colored and highlighted carries both in one span (`color: …; background-color: …`): a highlight joins a colored span rather than nesting another, and a color joins a highlighted one. No highlight takes the highlight off, and the span with it once nothing is left to carry.

- **Given** the Write tab with some text selected
- **When** the user clicks Highlight and picks Yellow
- **Then** the selection is highlighted in yellow and stays selected
- **And** the Write and Preview tabs show the text on yellow

[test: the Highlight button sits next to Font color, and its menu highlights the selection : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L637 ]
[test: wraps the selection in a highlighted span, leaving the text selected : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L483 ]
[test: joins a highlight to a colored span, and a color to a highlighted one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L491 ]
[test: No highlight takes the highlight off, and the span with it once nothing is left : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L502 ]
[test: offers highlights every one of which is a color the preview accepts : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L512 ]
[test: shows a highlighted span with its color behind the text, and both together : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L528 ]
[test: highlighted text keeps its highlight, beside its color : https://github.com/SpecDriven/plugins/blob/main/plugins/confluence/test/confluenceStorage.test.ts#L61 ]

## S6: Undo and redo @v1 [proposed]

The Write tab keeps a history of edits: ⌘Z (Ctrl-Z off the Mac) takes the last one back and ⇧⌘Z (Ctrl-Y, or Ctrl-Shift-Z) brings it back. An edit the toolbar made — a color, a highlight, a link, a table — comes back whole, in one step, as does typing. Undo and Redo buttons lead the toolbar for anyone who does not know the keys. The history is the tab's own: it starts over when the editor is reopened or the tab changed.

- **Given** the Write tab, after Font color painted a word red
- **When** the user presses ⌘Z
- **Then** the word is plain again, in one step
- **And** ⇧⌘Z paints it red again

[test: ⌘Z takes a toolbar edit back whole, ⇧⌘Z brings it back, and the toolbar has both : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L704 ]

## S7: Tab indents a list item @v1 [proposed]

With the caret on a bulleted or numbered list item in the Write tab, or a selection reaching several, Tab nests the item under the item above it, one level deeper, and Shift+Tab brings it back out one level. The item lands where the item above starts its text (two spaces under a bullet, three under `1.`), or beside the items already nested there; the items nested under it move with it. The first item of a list, and an item already one level under the item above, have nowhere further to go: Tab changes nothing, and still stays in the editor rather than moving focus to the next pane. On any other line Tab moves focus as it always did, and after an `@` it still completes a field. The same holds in every editor: a feature, a scenario, a page, a notebook entry, a task, a test note, an issue.

A numbered item that is nested starts its own list at one, an item joining a nested list takes the next number in it, and the list it left closes the gap; lists no item left or joined keep the numbers they were written with. The whole move is one step for undo.

The Preview tab, and a page published to Confluence, show a nested item as a list inside the item above it: an item indented two columns or more further than the one above is under it, as deep as the indentation goes, with bullets inside numbers and numbers inside bullets.

- **Given** the Write tab with a bulleted list of three items, the caret on the second
- **When** the user presses Tab
- **Then** the second item is indented under the first, and the caret stays on it
- **And** focus is still in the editor
- **And** the Preview tab shows it as a list inside the first item
- **And** Shift+Tab puts it back

[test: Tab on a bulleted item nests it under the item above, and stays in the editor : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L780 ]
[test: Tab on a numbered item starts its own list under the item above : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L789 ]
[test: Shift+Tab brings a nested item back out : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L796 ]
[test: an item with nowhere to go keeps the key, so focus stays in the list : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L803 ]
[test: Tab on a line that is no list item is left to move focus : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L812 ]
[test: Tab moves every list item the selection reaches : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L821 ]
[test: one ⌘Z takes the indent back, renumbering and all : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L831 ]
[test: a read-only source leaves Tab alone : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L841 ]
[test: an item two columns or more to the right of the one above is under it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L63 ]
[test: a list may start indented, and an item further left is still at its top : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L70 ]
[test: nests a bullet under the bullet above, at that item's text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L77 ]
[test: nests under a numbered item at its text, three columns in : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L82 ]
[test: joins the items already nested under the item above, at their indent : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L87 ]
[test: goes one level deeper each time, never deeper than under the item above : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L91 ]
[test: leaves the first item of a list where it is, and still takes the key : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L98 ]
[test: is not taken on a line that is no list item : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L103 ]
[test: takes the items nested under the item along : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L109 ]
[test: moves every list item the selection reaches under the item above them : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L113 ]
[test: moves the list items in a selection that also holds other lines : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L120 ]
[test: an item and one nested under it, both selected, move once together : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L125 ]
[test: reads a tab as four columns, and writes spaces : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L130 ]
[test: brings a nested item back out to the level of the item it was under : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L136 ]
[test: leaves an item at the top level where it is, and still takes the key : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L141 ]
[test: takes the items nested under the item back out with it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L145 ]
[test: undoes a Tab : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L149 ]
[test: a nested item starts its own list at one, and the list it left closes the gap : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L156 ]
[test: an item joining a nested list takes the next number in it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L161 ]
[test: an item brought back out takes the next number after the item it was under : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L165 ]
[test: a list that starts later keeps its start : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L169 ]
[test: a list no item left or joined keeps the numbers it was written with : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L173 ]
[test: a list item indented under another renders as a list inside it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L70 ]
[test: nested lists go as deep as they are indented, and back out to the level they line up with : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L77 ]
[test: a numbered list nests in a bulleted one, and a bulleted one in a numbered : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L84 ]
[test: a list indented as a whole, or by one stray space, stays one level : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L91 ]
[test: a nested task item keeps its checkbox : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L96 ]
[test: reads a bulleted and a numbered item, with its indent and its marker : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L21 ]
[test: is nothing for a paragraph, a rule, or a marker with no space after it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L28 ]
[test: nests each item under the item it is indented beneath, and ends at the first other line : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L45 ]
[test: keeps bullets and numbers at one level as lists of their own, and starts where it is told : https://github.com/SpecDriven/specdriven-app/blob/main/tests/listIndent.test.ts#L51 ]

## S8: Find in the text @v1 [proposed]

⌘F (Ctrl+F) opens a find bar under the editor's toolbar, with the focus in its field; the toolbar's Find button, first in the row, opens and closes it too. As the user types, every match in the text is marked, whatever its case, and the bar counts them: "2 of 5", or "No results". The search starts on the first match at or after the caret, which is marked apart from the rest, selected in the text and scrolled into view. Enter goes to the next match and Shift+Enter to the one before, going round at either end; ⌘G and ⇧⌘G do the same from the text or the bar, and so do the bar's two arrows. Esc, in the bar or in the text, closes the bar: the marks go, the caret stays on the match and the focus is back in the text. With a word or a phrase selected when the bar opens, the bar opens on it.

The query is taken as typed, punctuation and all; a space in it stands for any white space, so a phrase is found across a line break. The matches follow the text as it is edited under an open bar.

The same holds in every editor: a feature, a scenario, a page, a notebook entry, a task, a test note, an issue, a read-only body, and a file in the Files tab. The key goes to the editor the focus is in, or to the first on the page when the focus is elsewhere, and one bar shows at a time. Behind an open dialog, and on a page with no editor, ⌘F stays the browser's own Find; so does a second press from the bar itself, which reaches what the editor's bar does not: the sidebar, the page's title. Another file opened in the Files tab starts without the bar.

- **Given** a notebook entry open on its Write tab, with "median" in it three times and the caret at its start
- **When** the user presses ⌘F and types `median`
- **Then** the three are marked, the first apart from the others, and the bar reads "1 of 3"
- **And** Enter moves to the second, and from the third back to the first
- **And** Esc closes the bar with the caret on the match

[test: finds every occurrence whatever its case, none overlapping another : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L28 ]
[test: takes the query as written, punctuation and all : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L40 ]
[test: reads white space in the query as any white space, so a phrase is found across a line break : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L48 ]
[test: finds nothing for an empty query : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L55 ]
[test: a search starts on the first match at or after the caret, or the first of all : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L63 ]
[test: steps go round at either end : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L71 ]
[test: ⌘F opens the bar with the focus in its field, and Ctrl+F opens it too : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L231 ]
[test: typing marks every match and counts them, the first after the caret being the current one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L249 ]
[test: Enter goes to the next match and Shift+Enter to the one before, round the ends : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L264 ]
[test: ⌘G and ⇧⌘G step from the text while the bar is open, and are the browser's while it is closed : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L286 ]
[test: Esc closes the bar, takes the marks away and leaves the caret on the match, the focus back in the text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L300 ]
[test: Esc in the text closes an open bar too, and the toolbar's Find button opens and closes it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L314 ]
[test: a query found nowhere says so and turns the steps off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L328 ]
[test: the matches follow the text as it is typed under an open bar : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L339 ]
[test: the selected word is what the bar opens on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L350 ]
[test: the key goes to the editor the focus is in, to the first on the page otherwise, and one bar shows at a time : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L404 ]
[test: a second press from the bar itself is left to the browser's own Find : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L425 ]
[test: behind a dialog the key is the browser's own, and so is a key an editor already took : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L432 ]
[test: with no editor on the page the key is the browser's own : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L451 ]
[test: a read-only body is searched too, rendered or as source : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L456 ]
[test: the plain editor marks what its find bar asks for and selects the current match : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L485 ]
[test: ⌘F over an open file finds in it, another file starts without the bar, and a markdown file's Preview is searched too : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L503 ]
[test: the Preview tab and a read-only body offer Find and the font size, and nothing else : https://github.com/SpecDriven/specdriven-app/blob/main/tests/commonEditor.test.tsx#L416 ]

## S9: Find in the Preview tab @v1 [proposed]

On the Preview tab the find bar searches the text as it is rendered: a phrase is found through the bold, the link or the code it runs into, where the source has markup between its words. A match never runs from one block into the next (the end of a heading and the start of the paragraph under it are not a word), and the controls drawn over the text, a table's Edit button among them, are not searched. The matches are painted over the rendered text without changing it, the current one apart, and the pane scrolls to it. The bar stays open across the Write and Preview tabs, with its query; each tab counts its own matches. A markdown file's Preview in the Files tab is searched the same way.

- **Given** an entry whose text has `**Author:** Priya`, open on the Preview tab
- **When** the user presses ⌘F and types `author: priya`
- **Then** "Author: Priya" is marked and the bar reads "1 of 1"
- **And** on the Write tab the same query finds nothing, the asterisks being between the words

[test: a phrase is found through the bold and the link it runs into : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L157 ]
[test: a match never runs from one block into the next, nor over a line break : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L164 ]
[test: a control drawn over the text is not searched : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L170 ]
[test: the Preview tab finds in the rendered text, paints the matches and keeps the bar across tabs : https://github.com/SpecDriven/specdriven-app/blob/main/tests/findInText.test.tsx#L364 ]
