<h1>
  <span class="headline">MEN Project Planning Lab</span>
  <span class="subhead">Sketch Four Wireframes</span>
</h1>

**Your task** — Use [Excalidraw](https://excalidraw.com/) to plan **four pages**. Add each image to your board.

A **wireframe** is a quick sketch. It shows what the user can see and what they can click.

## 1. Set up your canvas

1. Open **Excalidraw → Library**. Use the UX components you already have.
2. Draw a large rectangle for the page. Use **Text** to label it.
3. Add your navigation. A box with an X can stand in for a photo.
4. Select the page outline and navigation together. Copy and paste three times. Leave space between pages.

<details>
<summary>Missing your UX library?</summary>

<p>Rectangles and text are enough. For ready-made buttons, inputs and photo boxes, open <strong>Library → Browse libraries</strong>. Search for <strong>Basic UX/wireframing elements</strong> by gabi.macakova. Choose <strong>Add to Excalidraw</strong> and confirm the import.</p>
</details>

Use Sections 6 and 7. Open House puts photos first, so we’ll give them plenty of space. Colors and fonts can wait.

> 💡 Keep an editable copy. Click outside the text. Press **Ctrl + S** on Windows or **Command + S** on Mac to save your drawing.

## 2. Landing page

**What does the app do? Where should I click first?**

Add your app name, a short introduction and a clear first action.

![Open House landing page with a photo placeholder, a short description and Browse listings](../assets/wireframe-landing.png)

## 3. Index page

**How can I compare several items?**

Show more than one item. Include a way to open one of them.

![Open House Index wireframe showing three property cards with a city, price, size and View listing button](../assets/wireframe-index.png)

## 4. Show page

**What can I learn or do with one item?**

Show the details and actions for one record. Check your permission stories.

![Open House Show wireframe for the owner with a property photo, details, Edit and Delete buttons and questions](../assets/wireframe-show.png)

Fatima owns this listing, so she sees **Edit** and **Delete**. If Sara signs in, she can save the listing or ask a question instead. One Show wireframe is enough.

## 5. Form page

**What does the user need to enter?**

Choose **one** page, `new.ejs` or `edit.ejs`. Add labels, inputs and a submit button. For Edit, show the current values.

![New listing form with street address, city, price, size, image URL, Create listing and Cancel](../assets/wireframe-form.png)

Compare the form with your ERD. We need a price input. We already know the owner from the signed-in account, so we can leave `owner` off the form.

## 6. Put all four images on your board

Capture **one page at a time**. Zoom in so you can read the button labels.

| Windows | Mac |
| --- | --- |
| **Windows + Shift + S**, then **Ctrl + V** | **Control + Shift + Command + 4**, then **Command + V** |

1. Drag around a single wireframe with the screenshot tool.
2. In **Done**, click **+ → Create new issue**. Choose your brainstorming repository.
3. Enter the matching title below. Paste the image into the **description**.
4. Wait for the upload. Click **Create** and check the card.
5. Repeat until you have four wireframe cards.

- [ ] `Wireframe • Landing`
- [ ] `Wireframe • Index`
- [ ] `Wireframe • Show`
- [ ] `Wireframe • New listing` or `Wireframe • Edit listing`

Use your own model name in the last title.

> **Check** — Point to the buttons that take you from the landing page to the index and then to a single item. Where would a signed-in user open your form?

**[Next → Submit for approval](../submit/README.md)**
