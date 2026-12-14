---
name: maintain-worklog
description: Create and update weekly tabs and daily entries in the user's Google Docs worklog.
---

# Maintain worklog

Find the worklog for the relevant year in Google Drive. Use `gwscli drive`, `gwscli docs`, and `gwscli calendar` for the relevant operations. Inspect command help as needed, and filter large document responses to the relevant tab and fields without printing the full worklog. Do not use `gog`.

Read the relevant tab before drafting an edit. Keep the Todo and Upcoming priorities tabs in place. Name weekly tabs `Week of YYYY-MM-DD` and place each new tab immediately above the previous week's tab. Add later working days to the existing weekly tab.

Show the user the exact proposed entry or replacement and wait for their approval before changing the document. Preserve other days and existing content outside the approved edit.

For each day, use a `YYYY-MM-DD` date chip as the main heading, followed by Meetings, Learnings, Questions, and Tasks. Always name the final heading `Tasks`, even when its list is empty. The Tasks heading is never a checklist item. Add one bullet per meeting, with a Calendar event chip and a notes document chip when notes exist. Highlight meeting entries in yellow when more than one meeting overlaps in a timeslot. Leave Learnings and Questions as empty lists when there is no content. Use a real Google Docs checkbox list below the Tasks heading, starting with one empty unchecked item when no tasks are supplied.

For tasks involving a PR or Jira issue, a link is usually sufficient. Use document chips for writing or review work. Do not invent meetings, notes, tasks, learnings, or questions.

If a required chip or checkbox cannot be created or verified through the available tools, tell the user before claiming the entry is complete. After an approved edit, read the affected tab to verify its content and formatting.
