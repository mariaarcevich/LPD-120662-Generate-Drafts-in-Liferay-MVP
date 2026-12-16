# Generate Drafts in Liferay · MVP

Live prototype: https://mariaarcevich.github.io/LPD-120662-Generate-Drafts-in-Liferay-MVP/

The MVP of the Generate Drafts in Liferay agent (epic [LPD-120662](https://liferay.atlassian.net/browse/LPD-120662), initiative LPD-120660, "AI-assisted content lifecycle for marketing teams"). From one task or subtask in Projects (CMP), with Complete Task or Complete Subtask, the AI Assistant writes the contents its subtasks need as drafts in Liferay CMS, in the content structures that already exist. When a content has no structure, it says so and asks whether to create it as Basic Content or leave it out. The person chooses the space in a selector they can type in (when there are several) and then the folder in a second selector with the space's folders (its first option creates a new folder for the project), and the chat lists each draft with a link to it. Each draft is linked to its subtask and to the project, with the task's persona and funnel stage.

Guided flows (Flows button, bottom left):
- One Task (Landing Page: every content fits a structure)
- A Content Without a Structure (Email Sequence needs an Email structure)

What the MVP leaves out (see the full version, https://mariaarcevich.github.io/LPD-120662-Generate-Drafts-in-Liferay/): the whole project or several selected tasks at once, choosing what to create, reusing contents already in Liferay, creating content structures, images, page scripts and storyboards, the folder selector, the attachments and brand voice as context, review requests and the In Progress state.

Documentation: Confluence page "Step 2 MVP: From planning to drafting in Liferay" (child of "Step 2: From planning to drafting in Liferay").
Figma: https://www.figma.com/design/yONBp5dNrvS29pjxmsIACN/AI-assisted-content-lifecycle-for-marketing-teams?node-id=37-4

Built with Lexicon Vanilla (plain HTML + CSS, opens from file://).
