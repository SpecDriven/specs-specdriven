# Excalidraw support

**Assigned:** David

**Created by:** vydra

**Updated by:** Jeffrey Miller

Excalidraw is an open-source proejct for creating diagrams.

We should be able to use it from inside of our editor.

## S1: Create new Excalidraw diagram @v1 [proposed]

**Created by:** vydra

**Updated by:** Jeffrey Miller

If the Excalidraw plugin is on, show Excalidraw icon.

Click on the icon to open Excalidaraw pane and use it to create the diagram.

Link to the diagram will be embedded into the feature file similar to how we handle images.

Excalidraw is a built-in plugin that is on in every folder; a person who turns it off in Settings → Plugins keeps it off in that folder.

[test: is on in every folder that has not switched it off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/excalidrawPlugin.test.tsx#L39 ]
[test: takes its buttons away when it is switched off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/excalidrawPlugin.test.tsx#L46 ]
[test: shows the diagram button once the plugin is on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/excalidrawPlugin.test.tsx#L61 ]
[test: has no diagram button while the plugin is off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/excalidrawPlugin.test.tsx#L57 ]
[test: never offers it on a read-only body : https://github.com/SpecDriven/specdriven-app/blob/main/tests/excalidrawPlugin.test.tsx#L69 ]
[test: draws a new diagram with the caret in ordinary text : https://github.com/SpecDriven/specdriven-app/blob/main/tests/excalidrawPlugin.test.tsx#L163 ]
[test: draws a new one when the caret is in an ordinary image : https://github.com/SpecDriven/specdriven-app/blob/main/tests/excalidrawPlugin.test.tsx#L177 ]
[test: is absent altogether while the plugin is off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/excalidrawPlugin.test.tsx#L182 ]

## S2: Edit Excalidraw diagram @v1 [published]

**Created by:** RomanWright

**Updated by:** RomanWright

Given a link to an Excalidraw diagram in a text file, user is able to edit the existing diagram.

After the user saves the editted diagram, overwrite the existing diagram shown in that text file.

## S3: Import Excalidraw file @v1 [proposed]

**Created by:** vydra

**Updated by:** vydra

Given a diagram saved as a `.excalidraw` file (the format excalidraw.com and the Excalidraw desktop app save), user is able to bring it into the editor.

In the Excalidraw pane, an Import button lets the user pick a `.excalidraw` file; its drawing replaces what is on the canvas (after confirming, if the canvas is not empty) and, for a new diagram, the diagram takes the file's name. Insert then embeds it like a diagram drawn in the pane.

The editor's image picker also accepts `.excalidraw` files: picking one opens the pane with it loaded, ready to insert.

A file that holds no Excalidraw drawing is reported, and the canvas is left as it was.

[test: offers .excalidraw files once the plugin is on : https://github.com/SpecDriven/specdriven-app/blob/main/tests/excalidrawPlugin.test.tsx#L195 ]
[test: takes only images while it is off : https://github.com/SpecDriven/specdriven-app/blob/main/tests/excalidrawPlugin.test.tsx#L202 ]
