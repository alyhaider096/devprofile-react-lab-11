# lab11-profiles

Developer Profiles · CS-301L Lab 11 · Hadia Abbas (242784)

## Run in Windows PowerShell

Open the extracted `lab11` folder in VS Code, then run these commands in its terminal. The terminal should be in the same folder as `package.json`.

```powershell
npm.cmd install
npm.cmd run dev
```

Open the local URL Vite prints, usually http://localhost:5173/. Use Node.js 22.12+ or a newer LTS version.

To check the production build, use another terminal in the same folder.

```powershell
npm.cmd run build
npm.cmd run preview
```

Open the preview URL Vite prints, usually http://localhost:4173/. To check linting, run `npm.cmd run lint`.

## Component tree

- `App`
  - `Header`
  - `ProfileList`
    - `AboutMe` (passed as children)
    - `ProfileCard` × 5
      - `SkillList`
        - `SkillBadge` × 3 for each profile with skills
  - `Footer`

The About Me section uses semester 5 and a 2024 start year. Update those values if needed. Profile names and sample email addresses are in `src/data/profiles.js`. Edit the About Me details in `src/components/AboutMe.jsx`. In that file, change `isOpenToWork` to `false` to hide the status. Set it back to `true` after capturing Task 2. Noor Ahmed demonstrates the default skills array, Hadia Abbas uses the default availability, and Zain Malik's card receives the mentor paragraph as children. Click any Contact button to test the alert.

## Screenshot checklist

| Task | Evidence to capture |
| --- | --- |
| 1 | Vite terminal, browser page, and Chrome DevTools **Components** tab after installing the React Developer Tools extension. |
| 2 | About Me with `isOpenToWork` set to `true` and then `false`. |
| 3 | Expand `App` in React Developer Tools to show the component tree. |
| 4 | All five cards, Noor Ahmed with “No skills listed,” Zain Malik with “Mentor of the month,” and the alert after clicking Contact. |
| 5 | In **Elements**, inspect a card and capture its generated CSS Module class names. |
| 6 | Desktop view, phone view in browser device mode, build and preview terminal, and the app at the preview URL. |

The supplied screenshots include the browser views, an embedded React DevTools tree, and terminal transcripts. For the instructor’s exact evidence, add the Chrome extension’s Components tab, the Elements tab with a generated class name, the visible Contact dialog, and screenshots of your PowerShell terminal. Keep them in `screenshots/` with names such as `task1-components.png` and `task5.png`.

## Submit to GitHub

Copy the `lab11` folder into your existing repository. From the repository root, run:

```powershell
git add lab11
git commit -m "Lab 11 - React basics"
git push
```

## Reflection questions

**1. What is JSX, and why can the browser not run it directly?**  
JSX is a JavaScript syntax extension for describing UI with tags and expressions. Vite's React tooling compiles JSX to JavaScript that the browser can execute.

**2. Why must a component start with a capital letter, and why can it return only one root element?**  
JSX treats lowercase tags as built-in HTML elements and uppercase tags as component references. A return statement returns one value, so siblings can be grouped in a Fragment.

**3. What is the difference between a prop and a normal variable? Why must a component never change its props?**  
Props are inputs from the parent. A local variable is defined inside the component. Treating props as read-only keeps the output predictable and lets the parent control its data.

**4. Why does every item in a map() list need a key, and why is the index a poor key when items can be reordered?**  
React uses the key to match each item across renders. An index describes the item's position, so after reordering, the same index can point to a different item. A stable ID follows the item.

**5. When would you choose a CSS Module, and when an inline style?**  
A CSS Module scopes reusable rules such as a card's layout and its `:hover` effect. An inline style fits values that depend on props, such as a skill bar's width.
