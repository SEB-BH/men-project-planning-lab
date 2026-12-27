<h1>
  <span class="headline">MEN Project Planning Lab</span>
  <span class="subhead">Draw Your ERD</span>
</h1>

**Your task** — Draw your ERD in [draw.io](https://app.diagrams.net/) and put the image on your board.

## 1. Create a blank diagram

1. Open **draw.io**. Choose **Device** if it asks where to save.
2. Select **Create New Diagram**. If you see an empty canvas, you’re ready.
3. Choose **Blank Diagram**, name it after your app and click **Create**.
4. Save the editable `.drawio` file on your computer.

## 2. Add a box for each schema

1. Drag a **rectangle** from **General** onto the canvas.
2. Double-click inside it. Type the schema name first.
3. Press **Shift + Enter** for each new line. Add each field and its type.
4. Click outside the box. Drag a corner to make it bigger.
5. Repeat for your remaining schemas. Leave room for lines.

Here’s what we would type for our first box.

```text
User
_id — ObjectId
username — String
password — String (hash)
```

Mongoose adds `_id` by default, even for embedded questions. Include it in your boxes.

| To show… | Write… |
| --- | --- |
| One reference | `owner — ObjectId → User` |
| An array of references | `favoritedByUsers — [ObjectId] → User` |
| An array of embedded documents | `questions — [Question]` |

## 3. Connect two boxes

Start with **one** relationship. For Open House, we’ll connect `User` to `Listing`.

1. Hover over **User** until the blue arrows appear.
2. **Drag** an arrow to **Listing**. Release when the box lights up.
3. Double-click the line. Type `owns` and click outside it.

> 💡 Move one box a little. Both ends of the line should stay attached.

## 4. Choose the ends of your line

The **crow’s foot** is the end with three branches. It means **many**. A circle means **zero is allowed**.

![Two vertical bars mean exactly one. A circle and a three-pronged crow’s foot mean zero or many.](../assets/crow-foot-key.png)

**Start at one box. Read the symbol beside the other box.**

<details>
<summary>What if my app has a different rule?</summary>

<ul>
<li><strong>Zero or one</strong> — Choose a circle and a bar.</li>
<li><strong>One or many</strong> — Choose a bar and a crow’s foot. Use this only when at least one is required.</li>
</ul>
</details>

| Start with one… | Ask… | Put this symbol beside… |
| --- | --- | --- |
| User | How many listings can they own? | **Listing** gets a circle and crow’s foot. |
| Listing | How many users own it? | **User** gets two bars. |

1. Click the **line**. Open **Style → Line** on the right.
2. Find the two arrow menus above **Size**. Scroll near the bottom of each list.
3. For **Line Start** (User), choose **two bars**.
4. For **Line End** (Listing), choose **a circle and crow’s foot**.

![Guide to the two arrow menus and Size boxes. A line drawn from User to Listing starts with two bars and ends with a circle and crow’s foot.](../assets/arrow-controls.png)

If you drew the line from Listing to User, swap the two choices. The end beside **Listing** should still have the crow’s foot.

## 5. Make the symbols bigger

- In the **Size** row, try **15 pt** for **both** ends. Press **Enter** after each change.
- Still hard to see? Try **20 pt** and increase the **line width** to **2 pt**.
- Leave **Offset** or **Spacing** alone. It changes the gap beside the box.

<details>
<summary>Where are the Size boxes? See the draw.io screenshot.</summary>

<p>Use the top row inside the red outline. The values shown are examples.</p>

<img src="../assets/drawio-size.png" alt="The draw.io Style panel with the Size row above Offset and columns for Line Start and Line End.">

<p>Missing the panel? Open <strong>View → Format Panel</strong> or click the format panel icon on the right of the toolbar. Select the line again.</p>
</details>

<!-- Instructor: Optional live demo. Start with the default size and enlarge both symbols while students watch. -->

## 6. Finish your own diagram

Repeat for **every relationship**. Give each line a verb.

Open House needs two separate lines between `User` and `Listing`. For the second line, drag from a small connection point on one box to a different point on the other. This keeps the lines apart.

![Complete Open House ERD showing the owner, favorites, question author and embedded questions with field names, types and crow’s feet](../assets/open-house-erd.png)

| Line | Read it in both directions |
| --- | --- |
| **owns** | A user can own zero or many listings. Each listing has one owner. |
| **favorites** | A user can save zero or many listings. A listing can be saved by zero or many users. |
| **asks** | A user can ask zero or many questions. Each question has one author. |
| **contains** | A listing can contain zero or many questions. Each question lives in one listing. |

> **Developer check** — Show someone only your ERD. Ask them to explain what the app stores and how two boxes connect. If they have to guess, improve the labels. Working alone? Read each line backwards.

## 7. Put the image directly on your board

Save your work. Click an empty part of the canvas to hide selection handles. Zoom until the full diagram fills your screen.

| Computer | Copy part of your screen | Paste |
| --- | --- | --- |
| Windows | **Windows + Shift + S** | **Ctrl + V** |
| Mac | **Control + Shift + Command + 4** | **Command + V** |

1. Use the shortcut and drag around **just your ERD**.
2. In **Done**, click **+ → Create new issue**. Choose your brainstorming repository.
3. Title it `Plan • ERD`.
4. Click in the **description** and paste. Wait until the upload finishes.
5. Click **Create**. Reopen the card and check that you can see the diagram and read the fields.

If the card appears in **Todo**, drag it to **Done**. If pasting fails, save the screenshot as a PNG and drag the file into the description.

**[Next → Sketch your wireframes](../wireframes/README.md)**
