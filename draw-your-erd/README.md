<h1>
  <span class="headline">MEN Project Planning Lab</span>
  <span class="subhead">Draw Your ERD</span>
</h1>

**Your task** — Use **Sections 3, 4 and 5** to draw your ERD in [draw.io](https://app.diagrams.net/) and put the image on your board.

![example-schema](./assets/example-schema.png)

## 1. Start with ownership

An **Entity Relationship Diagram (ERD)** is a picture of the data your app stores and how it connects. A developer should be able to see how each "thing" or "entity" in your database is related to another. It’s easier to fix a missing connection now than to rewrite a working page later.

Who can edit what?  Is it important for a user to be able to view the items they created?  Will there be items in your databse that anyone can edit?

A good ERD will easily answer these questions for anyone looking at it.

<!-- Fatima lists an apartment in Seef. Sara saves it to her favorites. Both users are connected to the same listing.

**Should Sara see the Edit button?** Which field tells us?

Instructor: Pause here. Ask what could go wrong if our only line said “User has Listing”. -->

## 2. Find your boxes

Look at your fields in Sections 3 and 4. Give each group a **singular name**.

| `men-project-planning` | Future ERD box | What one document represents |
| --- | --- | --- |
| User schema | `User` | One account |
| First additional schema | `Listing` | One property advertisement |
| Second additional schema | `Question` | One question on a listing |

An embedded schema gets a box too. Label it **embedded** so another developer knows where it lives.


## 3. Create a blank diagram


1. Open **[draw.io](https://app.diagrams.net/)**. Choose **Device** if it asks where to save.
2. Select **Create New Diagram**. If you see an empty canvas, you’re ready.
3. Choose **Blank Diagram**, name it after your app and click **Create**.
4. Save the editable `.drawio` file on your computer.

## 4. Add a box for each schema

1. Drag a **List** from **General** onto the canvas.
2. Double-click inside it. Type the schema name first.
3. Click outside the box. Drag a corner to make it bigger.
4. Drag a **List Item** for each new line. Add each field and its type.
5. Repeat for your remaining schemas.

Here’s what we would type for our first box.

```text
User
------
username : String
password : String
```

Mongoose adds `_id` by default, even for embedded questions. No need to include it in your boxes.

<!-- | To show… | Write… |
| --- | --- |
| One reference | `owner — ObjectId → User` |
| An array of references | `favoritedByUsers — [ObjectId] → User` |
| An array of embedded documents | `questions — [Question]` | -->

## 5. Connect two boxes

![make-connection](./assets/make-connection.gif)

Start with **one** relationship. For Open House, we’ll connect `User` to `Listing`.

1. Hover over **User** until the blue arrows appear.
2. **Drag** an arrow to **Listing**. Release when the box lights up.
3. Double-click the line. Type `owns` and click outside it.

> 💡 Move one box a little. Both ends of the line should stay attached.

## 6. Choose the ends of your line

![add-crows-foot](./assets/add-crows-foot.gif)

The **crow’s foot** is the end with three branches. It means **many**.

<!-- ![A bar mean exactly one. A three-pronged crow’s foot mean zero or many.](../assets/crow-foot-key.png) -->

**Start at one box. Read the symbol beside the other box.**

<!-- <details>
<summary>What if my app has a different rule?</summary>

<ul>
<li><strong>Zero or one</strong> — Choose a circle and a bar.</li>
<li><strong>One or many</strong> — Choose a bar and a crow’s foot. Use this only when at least one is required.</li>
</ul>
</details> -->

| Start with one… | Ask… | Put this symbol beside… |
| --- | --- | --- |
| User | How many listings can they own? MANY| **Listing** gets a crow’s foot. |
| Listing | How many users own it? ONE | **User** gets a single line. |

1. Click the **line**. Open **Style → Line** on the right.
2. Find the two arrow menus above **Size**. Scroll near the bottom of each list.
3. For **Line Start** (User), choose **two bars**.
4. For **Line End** (Listing), choose **a circle and crow’s foot**.
5. In the **Size** row, try **15 pt** for **both** ends. Press **Enter** after each change.

<!-- ![Guide to the two arrow menus and Size boxes. A line drawn from User to Listing starts with two bars and ends with a circle and crow’s foot.](../assets/arrow-controls.png)

If you drew the line from Listing to User, swap the two choices. The end beside **Listing** should still have the crow’s foot. -->
<!-- 
## 7. Make the symbols bigger



- Still hard to see? Try **20 pt** and increase the **line width** to **2 pt**.
- Leave **Offset** or **Spacing** alone. It changes the gap beside the box.

<details>
<summary>Where are the Size boxes? See the draw.io screenshot.</summary>

<p>Use the top row inside the red outline. The values shown are examples.</p>

<img src="../assets/drawio-size.png" alt="The draw.io Style panel with the Size row above Offset and columns for Line Start and Line End.">

<p>Missing the panel? Open <strong>View → Format Panel</strong> or click the format panel icon on the right of the toolbar. Select the line again.</p>
</details>

Instructor: Optional live demo. Start with the default size and enlarge both symbols while students watch. -->

## 7. Finish your own diagram

Repeat for **every relationship**. 

Open House needs two separate lines between `User` and `Listing`. For the second line, drag from a small connection point on one box to a different point on the other. This keeps the lines apart.

![Complete Open House ERD showing the owner, favorites, question author and embedded questions with field names, types and crow’s feet](./assets/example-schema.png)

| Line | Read it in both directions |
| --- | --- |
| **owner** | A user can own zero or many listings. Each listing has one owner. |
| **favorites** | A user can save zero or many listings. A listing can be saved by zero or many users. |
| **asks** | A user can ask zero or many questions. Each question has one author. |
| **contains** | A listing can contain zero or many questions. Each question lives in one listing. |

<!-- > **Developer check** — Show someone only your ERD. Ask them to explain what the app stores and how two boxes connect. If they have to guess, improve the labels. Working alone? Read each line backwards. -->

## 9. Put the image directly on your board

Save your work. Screenshot your ERD and add it to your GitHub Project board.

<!-- Click an empty part of the canvas to hide selection handles. Zoom until the full diagram fills your screen. -->

| Computer | Screenshot Command |
| --- | --- | --- |
| Windows | **Windows + Shift + S** |
| Mac | **Control + Shift + Command + 4** |

1. In the **Done** column of your Project Board, click **+ → Create new issue**. Choose your brainstorming repository.
2. Title it `Plan - ERD`.
3. Click the card to open the **description** and paste or drag your screenshot here. Wait until the upload finishes.
4. Click **Create**. Reopen the card and check that you can see the diagram and read the fields.

If the card appears in **Todo**, drag it to **Done**. If pasting fails, save the screenshot as a PNG and drag the file into the description.
