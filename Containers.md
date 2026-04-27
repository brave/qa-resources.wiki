# Containers

**Precondition — feature enabled**

- Enable the Containers feature.
- Restart the browser.
- Open `brave://settings/braveContent`.
- Verify a **Containers** section is visible (not only when the flag is
  default-off in your build; adjust preconditions to match the build under
  test).

---

**Settings — Containers section and defaults**

- With Containers enabled, open `brave://settings/braveContent`.
- Verify a **Containers** section is present on that page.
- Verify exactly four default entries appear, labeled **Personal**, **Work**,
  **Social**, and **School** (or the localized equivalents if testing a
  non-English locale).
- Verify each row is recognizable as a container (icon or styling as designed);
  no duplicate names among the four defaults.

---

**Settings — feature disabled**

- Disable Containers feature, restart.
- Open `brave://settings/braveContent`.
- Verify the **Containers** section is **not** shown.

---

**New tab (+) — context menu lists containers and manage**

- Open a normal window with at least one tab.
- Right-click the **+** control (new tab button) in the tab strip.
- Verify the menu includes a list of containers: Personal, Work, Social, School
  (or localized names).
- Verify an entry such as **Manage containers** (or equivalent string) is
  present.
- Choose **Manage containers** (or equivalent).
- Verify `brave://settings/braveContent` opens (or focuses) and the Containers
  section is visible.

---

**New tab (+) — open new tab in a container**

- Right-click the **+** button.
- Choose one container (for example **Work**) from the submenu.
- Verify a **new** tab opens in that container (tab strip or URL bar shows
  container association per UI spec).
- Navigate the new tab to `https://example.com` (or any URL) and confirm
  navigation works.

---

**Tab strip — “Open in container” submenu**

- Open a tab that is **not** in a container (or in **Personal**, per your
  baseline).
- Right-click that tab’s title / tab handle in the tab strip.
- Verify the context menu includes **Open in container** (or equivalent).
- Hover or open that item and verify the same four containers appear as in the
  **+** menu, plus **Manage containers** if that is part of the same submenu
  design.
- Choose a different container (for example **Social**).
- Verify the tab’s container changes to the chosen one (per visual / URL bar /
  tooltip spec).

---

**Tab strip — manage from tab context menu**

- Right-click a tab, open **Open in container**, then choose **Manage
  containers** (if offered there).
- Verify settings open to `brave://settings/braveContent` with Containers
  visible (same as **+** menu path).

---

**Link context menu — “Open link in container”**

- Open any page with a normal link (for example a simple HTML page or the frames
  test page below).
- Right-click a link (not the page background).
- Verify **Open link in container** (or equivalent) appears.
- Open the submenu and verify Personal, Work, Social, School (and **Manage
  containers** if applicable).
- Choose **Work** (or any container).
- Verify the link opens in a **new** tab assigned to that container (or the
  documented behavior: new tab vs same tab).

---

**Storage isolation — frames test page**

- In a tab in container **Personal**, open
  https://dev-pages.bravesoftware.com/storage/frames.html
- Use the page control to **set** a storage value; note the displayed values for
  the main frame and iframes.
- Open the same URL in a tab in container **Work** (via **+** menu, tab menu, or
  link flow).
- On the Work tab, **set** a **different** value than on Personal.
- Switch back to the Personal tab and refresh or re-read displayed storage per
  page behavior.
- Verify the Personal tab still shows the **Personal** value for the main frame,
  not the Work value.

---

**Open link in container — preserves isolation**

- In a **Personal** tab on
  https://dev-pages.bravesoftware.com/storage/frames.html, set a distinctive
  main-frame value and note it.
- On the same page, use a normal navigation or a second link if available;
  alternatively open another site that links to the same frames URL.
- Right-click the link to
  `https://dev-pages.bravesoftware.com/storage/frames.html`, choose **Open link
  in container** → **Work**.
- On the new Work tab, verify main-frame storage does **not** match Personal
  until you explicitly set Work’s value (fresh container storage).

---

**Consistency — same submenu contents**

- Compare container lists from: right-click **+**, right-click tab → **Open in
  container**, right-click link → **Open link in container**.
- Verify the same four defaults appear everywhere.

