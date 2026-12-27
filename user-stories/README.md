<h1>
  <span class="headline">MEN Project Planning Lab</span>
  <span class="subhead">Write User Stories</span>
</h1>

**Your task** — Turn your answers from **Sections 2, 4, 6, 8 and 9** into cards in **Todo**.

## 1. Reuse your first story

In Section 9, you already wrote three stories. Start with one you still plan to build.

> As a **[type of user]**, I want to **[action]** so that **[benefit]**.

<!-- **Optional** — Add one way to check that the story works, as shown above. -->

## 2. Put it on your board

1. Click the **+** in the top-right corner of the **Todo** column.
2. A text box will appear at the bottom of your screen.

<!-- ![Add an item](./assets/github-item-box.png) -->

3. Start typing a short title for your user story.

   `Create a listing`

4. A menu will appear. Click **Create a draft**.

![Create a draft](./assets/github-draft.png)

> ⚠️ Make sure you select **Create a draft**, the second option in the menu.

1. Click the title of your newly created card.
2. Add your full user story to the description.

   > As a property owner, I want to create a property listing so that I can advertise my property.

3. Click **Save**.

> 💡 Repeat these steps for each of your user stories. Each story should have its own card.

Give the card a short title. Put the full story in the description.

<!-- ![Example card for creating a listing with a short title, a user story and one check](../assets/story-card.png) -->

<!-- <details>
<summary>Can’t find your repository?</summary>

<p>Open your brainstorming repository. Look under <strong>Settings → General → Features</strong> and check <strong>Issues</strong>. Return to your board and search for the repository by name.</p>
</details> -->

<!-- Instructor: Optional screenshot. Show the + menu with Create new issue highlighted in the Todo column. -->

<!-- > 💡 Creating several stories? Select **Create more** before clicking **Create**. -->

## 3. Cover all four CRUD actions

Find the model you chose for full CRUD in **Section 6**. Open House uses `Listing`.

Add **at least one story per action**. A story you already wrote counts.

| Action | Open House user story |
| --- | --- |
| **Create** | As a property owner, I want to create a listing so that I can advertise my property. |
| **Read** | As a visitor, I want to browse listings so that I can compare properties. |
| **Update** | As the listing owner, I want to edit my price so that visitors see the latest price. |
| **Delete** | As the listing owner, I want to delete my listing so that people stop asking about a sold property. |

**Read** can cover two different needs. We can give the Show page its own story.

> As a visitor, I want to open one listing so that I can see its full address and size.

## 4. Check the rest of your homework

**Other features** — Keep the stories from Section 9 that still fit. Include how someone uses your second schema.

- As a property seeker, I want to save a listing so that I can find it again.
- As a signed-in user, I want to ask a question so that I can check if parking is available.

**Roles** — If you planned special roles, add stories for what each role can do. Include at least one for each role.

Open House owners can edit their own listings. The same person can browse other listings. We can check `Listing.owner`, so we don’t need an `owner` account type.

If we added an admin role, we would also need a story like this.

> As an admin, I want to remove inappropriate questions so that the discussion stays helpful.

**Stretch goal** — Choose one idea from Section 8. Add at least one story. Start the title with `Stretch`.

> **Stretch • Filter by city**  
> As a property seeker, I want to filter listings by city so that I can find homes in Seef.

## 5. Put your backlog in order

Your **Product Backlog** is the ordered list of work for your app. You can change the order as you learn more.

1. Drag the stories you need for your Sprint 1 goal to the top of **Todo**.
2. Keep other required work above your stretch story.
3. Put the stretch story at the bottom.

Say which stories you plan to finish this week and how you’ll start. Those stories, your plan and your goal form your **Sprint Backlog**.

**Write the stretch story now.** Build it if your required work is done and you have time. You can return to it in an optional **Sprint 2 after the course**.

> **Check** — Can you point to a separate card for Create, Read, Update and Delete? Can you find your role stories, if needed, and your stretch story?

**[Next → Plan your relationships](../relationships/README.md)**
