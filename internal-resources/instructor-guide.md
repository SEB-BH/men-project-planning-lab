<!-- Instructor: Keep this page out of the student navigation.

        {
          "friendlyName": "Plan Your Relationships",
          "dirName": "relationships",
          "type": "Content",
          "skill": "Decide what connects and how many",
          "learningObjective": "Explain how two schemas are connected and choose a field to store that connection.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 10
        },

Before class
- Confirm the final app deadline in the main README and both Canvas landing pages. Wednesday, 6 January 2027 is a planning target. It is separate from the board approval checkpoint.
- Give students the submission location and GitHub usernames for reviewers. A private project and a private issue repository have separate access settings.
- Use the existing brainstorming repository for issues so students can plan before starting their app repository. Check that Issues is enabled. If a student used a different homework format, any of their own class repositories with Issues enabled and suitable instructor access will work.
- For the standalone handout, share the classroom submission details alongside the file.

Suggested delivery, about 80 minutes
- Board and stories, 20 minutes. Ask for the Sprint Goal in one sentence. Let students reuse their three stories. Ask which missing stories would leave CRUD incomplete.
- Data decisions, 10 minutes. Show Fatima's two listings. Ask whether a second listing needs a second account. Then ask what would happen if Sara's favorite replaced the owner field.
- Draw and share, 20 minutes. Demonstrate one line from User to Listing. After students place the symbols, reverse the question. Ask who can own this one listing. The two bars belong beside User. Let students spot the missing Listing to Question relationship in the homework.
- Wireframes, 25 minutes. Show how to reuse the navigation. A signed-in owner and a visitor see different actions. One Show wireframe is enough.
- Check and submit, 5 minutes. Review one card and one image from an instructor account. Approval happens early in the same sprint as the build.

Optional two-minute paper activity
- Use three pieces of scrap paper. Put Fatima / U1 on one, Seef / L1 and Riffa / L2 on the others. Ask students to write the owner's ID on each listing.
- Now Sara / U2 saves both homes. Ali / U3 saves only the first. Ask where to put the new IDs without changing who can edit the listings.
- Read the resulting arrays. L1 has U2 and U3. L2 has U2. Both listings retain U1 as owner. One account can save many listings and each listing can be saved by many accounts.
- One slip per document makes “many” visible. Collapse the two listing slips into one Listing box when moving to the ERD. No printed materials are necessary.

Optional screenshots
- setup/README.md after Create project. Capture the Board option and the name Open House. Suggested filename github-new-board.png.
- user-stories/README.md after the first issue steps. Capture the plus menu in Todo with Create new issue visible. Suggested filename github-create-issue.png.
- The lab already includes the GitHub Projects tab, the menu icon, the draw.io size controls, a simplified arrow diagram and all four wireframes. A short live demo of the GitHub plus menu can replace both suggested screenshots.
- Hide usernames and unrelated repositories before using your own screenshots.

Approval checks
- Open the submitted board. Confirm one or more stories per CRUD action, role-specific stories where relevant and a stretch story.
- Check that the second additional schema supports a real feature and at least one schema relates to User. One may be embedded. Only the primary model needs full CRUD.
- The Open House example has eight story cards, including two Read cards. Eight is not a minimum. The one-line story checks are optional.
- Verify the ERD and four wireframes appear as readable images inside cards. Try a story against the ERD and matching page. Request only changes needed to make the plan coherent.
- Treat project week as Sprint 1. Leave unfinished stretch ideas in the Product Backlog. Any Sprint 2 after the course is optional.
-->
