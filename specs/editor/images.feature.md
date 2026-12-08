# Images in scenarios

**Created by:** vydra

**Updated by:** vydra

A scenario body can embed images — a screenshot pasted from the clipboard or
an image file picked from disk. Images live in the data repo like everything
else, so they sync through git with the features that reference them. In
the app an image is referenced as `![...](/api/images/<name>)`, the route
that serves it; a markdown file names it by its path in the repo,
`![...](/.images/<name>)`, so GitHub shows it where it renders the file.

- In the scenario editor pane's Write tab, pasting clipboard content that
  contains an image uploads it and inserts `![alt](/api/images/<name>)` at
  the caret. Plain text pastes are untouched.
- The 🖼 toolbar button opens the OS file picker (images only, multiple
  allowed); each chosen file uploads and inserts the same way.
- Uploaded images are stored as files under `.images/` at the data repo root.
  The dot-folder keeps them out of the sidebar's folder tree while git tracks
  them; each upload is committed and pushed like a feature edit.
- Stored names are content-addressed: `<slugified stem>-<content hash>.<ext>`.
  Uploading the same bytes twice reuses the existing file, and a served name
  never changes content, so responses carry immutable cache headers.
- Supported types: png, jpg, jpeg, gif, webp, svg, avif — anything else is
  refused, as are empty files and files over 10 MB.
- The Preview tab (and every rendered scenario body) shows the image, scaled
  down to fit the pane width.
- While an upload runs the toolbar shows "Uploading…"; a failed upload shows
  the error in the toolbar and inserts nothing.

Sizing. A pasted screenshot lands at its pixel size — on a HiDPI display
twice as big as it looked on screen — so an image can be sized in place.

- In an editable Preview tab every image carries a resize handle at its
  bottom-right corner, shown on hover or keyboard focus (always shown on a
  touch screen). Published bodies, and rendered bodies outside an editor
  such as the scenario cards, show images without one.
- A width badge ("320 px") shows beside the handle on hover, focus and while
  dragging.
- The width is kept in the body as `<img src="…" alt="…" width="…">`, which
  any markdown viewer honours, so the image shows at that size everywhere
  the text is rendered. Only the width is written: a `height` the tag
  carried is dropped so the image keeps its proportions.
- Widths are whole pixels, no narrower than 32 px and no wider than the
  pane's content width.
- Going back to the natural size turns the tag into `![alt](src)` again —
  unless the alt contains `]` or the url contains `)`, which the markdown
  form cannot carry; then the tag stays, without a width.
- Each handle sizes its own image: the nth image on screen edits the nth
  image reference in the body, whatever code blocks, quotes or tables lie
  between.

## S1: no sizing where the body cannot be edited @v1 [proposed]

- Given: a published (read-only) scenario body, or a rendered body outside
  an editor such as a scenario card
- When: the user views or hovers an image in it
- Then: the image shows at the width the body gives it, with no resize
  handle and no width badge

[test: is not on a published (read-only) body : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageSizing.test.tsx#L32 ]
[test: is not on a preview outside an editor : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageSizing.test.tsx#L39 ]

## S2: paste an image from the clipboard @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: the user pastes clipboard content containing an image into the body
- Then: the image is uploaded to `.images/` in the data repo, committed and
  pushed
- and `![alt](/api/images/<name>)` is inserted at the caret

[test: stores under .images/ with slug + content hash name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/images.test.ts#L24 ]
[test: a name with no usable stem falls back to 'image' : https://github.com/SpecDriven/specdriven-app/blob/main/tests/images.test.ts#L46 ]
[test: inserts at the caret and leaves the caret after it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L355 ]
[test: a selection becomes the alt text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L362 ]
[test: image routes match by method : https://github.com/SpecDriven/specdriven-app/blob/main/tests/api.test.ts#L51 ]

## S3: repeated upload of the same image @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: an image with bytes already stored under `.images/` is uploaded again
- Then: the existing file is reused — same name, no new commit

[test: same bytes upload to the same name, once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/images.test.ts#L32 ]
[test: different bytes under the same original name coexist : https://github.com/SpecDriven/specdriven-app/blob/main/tests/images.test.ts#L39 ]
[test: a stored name while the bytes are the ones it was given for; its stem with their hash once they differ : https://github.com/SpecDriven/specdriven-app/blob/main/tests/images.test.ts#L63 ]

## S4: restore an image's natural size @v1 [proposed]

- Given: a sized image in an editable Preview
- When: the user double-clicks its resize handle, or presses Backspace or
  Delete with the handle focused
- Then: the width is removed from the body, and the reference reads
  `![alt](src)` again
- and where the alt contains `]` or the url contains `)`, the `<img>` tag
  stays, without a width
- Otherwise: the image is already at its natural size, and the body is
  unchanged

[test: Backspace and Delete ask for the natural size : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageSizing.test.tsx#L77 ]
[test: the natural size is the markdown form again : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L238 ]
[test: an alt or url the markdown form cannot carry keeps the tag : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L243 ]
[test: leaves the text alone when there is no such image, or no such width : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L260 ]

## S5: size an image by dragging its handle @v1 [proposed]

- Given: an image in the Preview tab of an editable body
- When: the user drags the handle at the image's bottom-right corner
- Then: the image follows the pointer live, with the badge naming its width,
  held between 32 px and the pane's content width
- and on release the width is written into the body as
  `<img src="…" alt="…" width="…">`, through autosave like any other edit
- Otherwise: the user releases at the width the image started at, or the
  drag is cancelled, and the body is unchanged

[test: is on every image of an editable preview : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageSizing.test.tsx#L23 ]
[test: keeps a width between the floor and the room, in whole pixels : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageSizing.test.tsx#L90 ]
[test: turns the markdown form into a sized tag : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L222 ]
[test: targets the nth image only : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L226 ]
[test: re-sizes a tag, dropping a height so the proportions hold : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L232 ]
[test: quotes in the alt survive the round trip : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L248 ]
[test: a width is whole pixels, at least one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L255 ]
[test: reads CRLF as the preview does : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L267 ]
[test: places each image in the source : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L176 ]
[test: follows the preview's order and skips code : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L185 ]
[test: reads the tag's attributes back, entities decoded : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L209 ]
[test: an image whose url is refused is not one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L214 ]

## S6: size an image from the keyboard @v1 [proposed]

- Given: the resize handle of an image in an editable Preview has keyboard
  focus — it is a slider, announced with the image's alt and its width in px
- When: the user presses an arrow key — Right or Up to widen, Left or Down
  to narrow
- Then: the width changes by 10 px, or by 50 px with Shift held, and is
  written into the body as with a drag
- and Home sizes the image to 32 px, End to the pane's content width
- Otherwise: the user presses any other key, and the handle leaves it to
  the page

[test: arrows nudge the width; Shift takes bigger steps : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageSizing.test.tsx#L59 ]
[test: stops at the floor and at the pane's width : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageSizing.test.tsx#L68 ]
[test: other keys are not the handle's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageSizing.test.tsx#L82 ]
[test: names an unnamed image plainly : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageSizing.test.tsx#L45 ]

## S7: unsupported file is refused @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: the uploaded file is not a supported image type, is empty, or exceeds
  10 MB
- Then: nothing is stored and the toolbar shows the reason

[test: rejects unsupported types, empty and oversized files : https://github.com/SpecDriven/specdriven-app/blob/main/tests/images.test.ts#L52 ]

## S8: upload an image file @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

- When: the user clicks 🖼 and picks one or more image files
- Then: each file is uploaded and inserted like a pasted image

[test: stores under .images/ with slug + content hash name : https://github.com/SpecDriven/specdriven-app/blob/main/tests/images.test.ts#L24 ]
[test: inserts at the caret and leaves the caret after it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L355 ]
[test: a selection becomes the alt text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L362 ]

## S9: show an image in a rendered body @v1 [proposed]

- Given: a body that references an image as `![alt](/api/images/<name>)` or
  as `<img src="…" alt="…" width="…" height="…">`
- When: the body is rendered — in the Preview tab or anywhere else a
  scenario body is shown
- Then: the image is served from `.images/` with its image type and shows
  scaled down to fit the pane, at any width or height the tag gives it
- Otherwise: an `<img>` tag with an unsafe or missing src stays as text;
  other attributes on the tag and any other html are not rendered; a name
  the app would never generate, or one with no file, is not served

[test: markdown image : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L129 ]
[test: an <img> tag renders with its src, alt, width and height : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L135 ]
[test: anything else on the tag is dropped; a bad size is no size : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L145 ]
[test: an unsafe or missing src leaves the tag as text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L153 ]
[test: other html stays escaped : https://github.com/SpecDriven/specdriven-app/blob/main/tests/markdown.test.tsx#L163 ]
[test: null for missing images : https://github.com/SpecDriven/specdriven-app/blob/main/tests/images.test.ts#L77 ]
[test: refuses names storeImage would never generate : https://github.com/SpecDriven/specdriven-app/blob/main/tests/images.test.ts#L83 ]
[test: maps stored extensions : https://github.com/SpecDriven/specdriven-app/blob/main/tests/images.test.ts#L100 ]
[test: image routes match by method : https://github.com/SpecDriven/specdriven-app/blob/main/tests/api.test.ts#L51 ]

## S10: an image shows where GitHub renders the file @v1 [proposed]

- Given: a feature or a page whose text embeds stored images
- When: the app writes its markdown file
- Then: each image is named by its path from the data repo's root,
  `![alt](/.images/<name>)` or `<img src="/.images/<name>" …>`, which GitHub
  resolves against the repository, so the file shows its images there
- and the app reads either form as `/api/images/<name>`, so the editor, the
  document and a published scenario's body are unchanged and the image
  loads from the app's own route
- and a file written the old way, with `/api/images/<name>`, is rewritten in
  the new form by the next sync, with no edit absorbed and nothing refused
- and an image a file names by its repo path counts as referenced, so it is
  not offered as unused
- Otherwise: a longer address that only ends like one
  (`http://host/api/images/<name>`), or a name the app would never
  generate, is left as written

[test: a stored image goes by its repo path in a file and by its route in the app : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageRefs.test.ts#L39 ]
[test: an address that only ends like a stored image is left as written : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageRefs.test.ts#L54 ]
[test: a feature file names its images by their path in the repo : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageRefs.test.ts#L86 ]
[test: a feature reads the same from a file in either image form : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageRefs.test.ts#L93 ]
[test: a page names its images by their path in the repo and reads either form : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageRefs.test.ts#L104 ]
[test: a file written the old way moves to the new form without touching its published scenario : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageRefs.test.ts#L112 ]
[test: a page written the old way moves to the new form : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageRefs.test.ts#L135 ]
[test: an image a file names by its repo path counts as referenced : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageRefs.test.ts#L149 ]
[test: an image named by its path in the repo loads from the app's route : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageRefs.test.ts#L167 ]
[test: the path a file names is where the image is stored, for every image type : https://github.com/SpecDriven/specdriven-app/blob/main/tests/imageRefs.test.ts#L178 ]
