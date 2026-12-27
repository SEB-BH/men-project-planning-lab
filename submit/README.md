<h1>
  <span class="headline">MEN Project Planning Lab</span>
  <span class="subhead">Submit for Approval</span>
</h1>

**Submit one link to your GitHub Projects board.**

## 1. Check your board

![Open House approval board with stories in Todo and the ERD and four wireframes in Done](../assets/approval-board.png)

### Stories in Todo

- [ ] I have a separate story for each CRUD action on my main model.
- [ ] I included a story for each special role, if my app has roles.
- [ ] I included at least one stretch story.

### Five images in Done

- [ ] **ERD** with my schemas, fields, types, labelled lines and readable crow’s feet.
- [ ] **Landing** page.
- [ ] **Index** page.
- [ ] **Show** page.
- [ ] **One form** page, either New or Edit.

Open each card. **The picture should appear inside it.** A link to an editor or a filename alone is not enough.

## 2. Give your instructors access

If your project is private, open the **…** menu at the top right of your board and make it public.

![GitHub project menu with the three dots highlighted](../assets/github-menu.png)

<!-- 1. Open **Settings → Manage access**.
2. Under **Invite collaborators**, find your instructor’s GitHub username.
3. Choose **Read** and click **Invite**. Repeat for the other reviewers. -->

<!-- **Check the repository too.** A private repository can hide the cards even when the board opens. -->
<!-- 
<details>
<summary>My brainstorming repository is private.</summary>

<p>Check whether your instructors already have access. If they need an invitation, go to the repository and open <strong>Settings → Collaborators → Add people</strong>. Search for each instructor and send the invitation. On a personal repository, collaborators can also edit the repository.</p>
</details> -->

<!-- Instructor: Add your GitHub usernames and the submission link here. -->

## 3. Submit your board

Copy the URL from your browser. Submit that one URL **[here](https://docs.google.com/spreadsheets/d/1MwBzn8pWjm6rORGzu4bbrapN7NonBupGMc2_eFD3HWM/edit?usp=sharing)** (make sure you're on the blue UNIT 2 tab)


## Set Up Your Project Repository 🤓

Get started on the project.  Assume you've been approved until an instructor specifically reaches out with clarification or other instructions.

### 1. Clone your auth template

You can use your own MEN Auth Template or the [instructor's version](https://github.com/SEB-PT-10/men-auth-template).

Copy the repository's clone URL and run the following command, replacing `project-2` with your project name.

```bash
git clone https://github.com/SEB-PT-10/men-auth-template.git project-2
```

> 💡 Adding a name at the end of the command renames the folder as you clone it!

### 2. Remove the existing Git history

Navigate into your new project folder.

```bash
cd project-2
```

> ⚠️ Double-check that you're inside your new project folder before continuing.

```bash
rm -rf .git
```

### 3. Initialize a new Git repository

Make sure `.env` is included in your `.gitignore` before committing.

```bash
git init
git add .
git commit -m "Initial commit"
```

### 4. Connect your repository to GitHub

1. Go to [GitHub](https://github.com/new).
2. Create a new **public** repository with your project name.
3. Leave the README, `.gitignore` and license options unchecked.
4. Click **Create repository**.
5. Under **Quick setup — if you've done this kind of thing before**, find the last set of commands titled **…or push an existing repository from the command line**.
6. Copy those three commands and run them in your terminal.

### 5. Submit your repository

Refresh your GitHub repository page and confirm that your project files are visible.

**[Submit your public GitHub repository link here](https://docs.google.com/spreadsheets/d/1MwBzn8pWjm6rORGzu4bbrapN7NonBupGMc2_eFD3HWM/edit?usp=sharing)**


Happy coding! 🎉


<!-- ## During Sprint 1

| When | What to do |
| --- | --- |
| **Daily Scrum** | Check progress toward your goal. What will you work on today? What’s in the way? Move the card you start to **In Progress**. |
| **When a story works** | Test it as the user in the story. Move it to **Done** when it passes. |
| **Sprint Review** | Demo the working app and use feedback to update your backlog. |
| **Retrospective** | Pick one thing you would do differently next time. |

Keep any unfinished ideas in your backlog. You can revisit them in **Sprint 2 after the course** if you choose.

**[Back to the lab](../README.md)** -->
