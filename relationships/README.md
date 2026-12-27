<h1>
  <span class="headline">MEN Project Planning Lab</span>
  <span class="subhead">Plan Your Relationships</span>
</h1>

**Your task** — Use **Sections 3, 4 and 5** to decide what each line in your diagram means.

## 1. Start with ownership

Who can edit what?  Is it important for a user to be able to view the items they created?  Will there be items in your databse that anyone can edit?

<!-- Fatima lists an apartment in Seef. Sara saves it to her favorites. Both users are connected to the same listing.

**Should Sara see the Edit button?** Which field tells us?

Instructor: Pause here. Ask what could go wrong if our only line said “User has Listing”. -->

An **Entity Relationship Diagram (ERD)** is a picture of the data your app stores and how it connects. A developer should be able to see how we track ownership and favorites. It’s easier to fix a missing connection now than to rewrite a working page later.

## 2. Find your boxes

Look at your fields in Sections 3 and 4. Give each group a **singular name**.

| `men-project-planning` | Future ERD box | What one document represents |
| --- | --- | --- |
| User schema | `User` | One account |
| First additional schema | `Listing` | One property advertisement |
| Second additional schema | `Question` | One question on a listing |

An embedded schema gets a box too. Label it **embedded** so another developer knows where it lives.

## 3. Test one relationship

<!-- Look at the sentences in Section 5. Pick one verb, such as **owns**.

Imagine Fatima adds a second listing. Where do we put her ID?

![Fatima has ID U1. Two different listings in Seef and Riffa each store U1 as their owner.](../assets/owner-cards.png) -->

- Start with **one user**. How many listings can they own? **Zero or many.**
- Start with **one listing**. How many owners can it have in our app? **Exactly one.**

Each listing stores **one** user ID in `owner`. The same ID can appear on several listings.

## 4. Try favorites

Sara and Ali both save the Seef listing. Sara also saves the Riffa listing.

**Could one user ID in `owner` tell us who saved each listing?**

<details>
<summary>Check your answer</summary>

<p>No. Fatima still owns the listing. We store Sara’s and Ali’s IDs in a separate array called <code>favoritedByUsers</code>.</p>

<p>One user can save many listings. One listing can be saved by many users. Either count can also be zero.</p>
</details>

![User owns Listing has two bars at User and a crow’s foot at Listing. User favorites Listing has crow’s feet at both ends.](../assets/two-relationships.png)

## 5. Look for a missing line

Section 5 tells us **who asked** a question. Section 3 also tells us **where it was asked**.

| What does the app need to remember? | Where do we store it? |
| --- | --- |
| Who owns this listing? | `Listing.owner` holds one User ID. |
| Who saved this listing? | `Listing.favoritedByUsers` holds a list of User IDs. |
| Who asked this question? | `Question.author` holds one User ID. |
| Which questions go with this listing? | `Listing.questions` holds the questions themselves. |

A **reference** stores an ID for something that exists separately. An **embedded document** stores the details inside its parent.

## 🎓 You Do

For each connection in your app, finish these sentences out loud.

- One ___ can have ___.
- Going the other way, one ___ can have ___.
- We store this connection in ___ because ___.

Check whether **zero** is allowed. For example, a new listing can exist before anyone asks a question.

**[Next → Draw your ERD](../draw-your-erd/README.md)**
