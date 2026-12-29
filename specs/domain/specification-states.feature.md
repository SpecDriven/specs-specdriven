# Specification states

**Created by:** vydra

**Updated by:** vydra

A specification can be either 'draft','proposed','published', or 'implemented'

An  AI agent can only propose, only a human can publish.

Only a human should update the state of the spec to 'implemented' after testing the actual behavior.

## S1: Mark a published scenario implemented @v1 [proposed]

- **Given** a published scenario whose actual behavior a person has tested
- **When** they pick Mark as implemented, in the status menu of its editor pane or in its card's menu
- **Then** the app asks whether they tested the actual behavior, and changes nothing until they confirm
- **And** once they confirm, the scenario is `[implemented]` in the file, with the same name, version, place, body, tests and links
- **And** the change is committed and pushed right away, as a publish is

No setting has to be on for this. A draft or a proposed scenario can be marked too, without being published first: "Mark a proposed scenario implemented directly".

[test: Mark as implemented asks whether it was tested, and Back to published takes it back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/unpublishChip.test.tsx#L187 ]
[test: a published card's menu marks the scenario implemented, and back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/unpublishChip.test.tsx#L214 ]
[test: cancelling the confirmation leaves the scenario published : https://github.com/SpecDriven/specdriven-app/blob/main/tests/unpublishChip.test.tsx#L237 ]
[test: an implemented heading is read and written back as it is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L44 ]
[test: an auto-save that marked a scenario says so : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L65 ]
[test: a published spec goes on to implemented with its recorded body : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L74 ]
[test: a published scenario is marked and unmarked through the route, with no Settings switch : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L191 ]
[test: the route for published scenarios takes no other, and marks one only once : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L243 ]
[test: the mark is committed and pushed right away : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L281 ]

## S2: Take the implemented mark back @v1 [proposed]

- **Given** an implemented scenario
- **When** a person picks Back to published, in the status menu of its editor pane or in its card's menu
- **Then** the scenario is `[published]` again, with nothing else about it changed
- **And** the change is committed and pushed right away

No setting has to be on for this, and the app does not ask first. Moving it all the way back to proposed is "Unpublish a Spec" (spec-editor.feature.md).

[test: Mark as implemented asks whether it was tested, and Back to published takes it back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/unpublishChip.test.tsx#L187 ]
[test: a published card's menu marks the scenario implemented, and back : https://github.com/SpecDriven/specdriven-app/blob/main/tests/unpublishChip.test.tsx#L214 ]
[test: a published scenario is marked and unmarked through the route, with no Settings switch : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L191 ]

## S3: An implemented scenario is as immutable as a published one @v1 [proposed]

- **Given** an implemented scenario
- **When** something would change its title or body, or lower its status, by an ordinary save or an edit of the file
- **Then** the change is refused, and the scenario keeps the text it was published with
- **And** deleting it, moving it to another feature or moving it back to proposed needs the same setting as for a published scenario
- **And** it counts as published wherever the app says how many scenarios are published

[test: an implemented spec cannot be changed, dropped or moved back by a plain write : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L81 ]
[test: a text two peers' merge doubled is not what an implemented spec shows : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L94 ]
[test: an implemented scenario is locked as a published one is : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L254 ]

## S4: Publishing and merging keep the implemented mark @v1 [proposed]

- **Given** a feature with an implemented scenario
- **When** the rest of the feature is published, or two people's changes to the feature are merged and only one of them marked the scenario
- **Then** the scenario stays implemented
- **And** the other changes are kept

[test: publishing a feature or the scenario again keeps it implemented : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L53 ]
[test: a merge keeps the mark, whichever side made it : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L101 ]
[test: publishing the rest of the feature leaves it implemented : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L267 ]

## S5: An agent cannot mark a scenario implemented @v1 [proposed]

[negative]

- **Given** an agent working through the app's spec tools
- **When** it asks for a scenario to be written as implemented
- **Then** the tool refuses, and says that this is a person's act in the app
- **And** the check of a file written by hand reports an `[implemented]` status the file did not have before, and one that was taken away
- **And** new behavior for an implemented scenario is proposed as its next version, and the implemented one is left as it is

[test: no tool writes the implemented status : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L116 ]
[test: a changed implemented scenario is proposed as the next version : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L123 ]
[test: a file checked before it is saved may not gain or lose the mark, or change what it stands for : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L129 ]

## S6: An app that does not know the implemented state stops @v1 [proposed]

[negative]

- **Given** a data folder synced by an app that has the implemented state
- **When** an app from before it opens the folder
- **Then** that app shows its update screen and writes nothing (data-format.feature.md), rather than losing the implemented scenarios

[test: a folder in the first format is raised to this app's : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L76 ]
[test: the data format is pinned to the schema versions : https://github.com/SpecDriven/specdriven-app/blob/main/tests/dataFormat.test.ts#L52 ]

## S7: Mark a proposed scenario implemented directly @v1 [proposed]

- **Given** a proposed scenario, or a draft, whose actual behavior a person has tested
- **When** they open its status menu in the editor pane, or its card's menu
- **Then** Mark as implemented is listed beside Publish
- **And** picking it asks whether they tested the actual behavior; until they confirm, nothing changes and an open pane stays open
- **And** once they confirm, the scenario goes straight to `[implemented]` with what is typed in the pane, without being published first
- **And** the rest is as on a publish: its title and body are final from then on, the change is committed and pushed right away, and a merge conflict is resolved in the same dialog and still ends in `[implemented]`

Publish all does not do this: a scenario is marked implemented one at a time.

[test: a proposed scenario's status menu lists Mark as implemented beside Publish, and goes straight there : https://github.com/SpecDriven/specdriven-app/blob/main/tests/unpublishChip.test.tsx#L264 ]
[test: cancelling the confirmation keeps the proposed scenario open : https://github.com/SpecDriven/specdriven-app/blob/main/tests/unpublishChip.test.tsx#L292 ]
[test: a proposed card's menu marks the scenario implemented : https://github.com/SpecDriven/specdriven-app/blob/main/tests/unpublishChip.test.tsx#L301 ]
[test: a merge conflict on the way there is resolved as implemented : https://github.com/SpecDriven/specdriven-app/blob/main/tests/unpublishChip.test.tsx#L315 ]
[test: one scenario can be marked implemented without being published first : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L59 ]
[test: a proposed scenario goes straight to implemented, with the text it is sent with : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L204 ]
[test: a draft goes straight to implemented : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L218 ]
[test: a request to publish as implemented names its one scenario : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L227 ]
[test: a proposed scenario marked implemented is committed and pushed as that : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L292 ]
[test: a merge conflict on the way there is resolved to implemented : https://github.com/SpecDriven/specdriven-app/blob/main/tests/implemented.test.ts#L302 ]
