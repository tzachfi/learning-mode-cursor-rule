```markdown
# Learning Mode in Action

Here is an example of what working with Cursor feels like when `.cursor/rules/learning.mdc` is active. In this example, a backend engineer is learning React.

---

**You:**
> Task: Create a UserProfile React component that fetches data from an API. 
> Deliver: scaffold + numbered TODO(you) comments. I'll implement top-to-bottom.

**Cursor AI:**
> I have set up the file structure and the TypeScript interfaces for you in `UserProfile.tsx`. 
> 
> ```tsx
> import React, { useState, useEffect } from 'react';
> 
> interface User {
>   id: string;
>   name: string;
>   email: string;
> }
> 
> export const UserProfile: React.FC = () => {
>   // --- Task 1a: Setup State ---
>   // TODO(you) 1a-1: Initialize a state variable 'user' of type User | null.
>   // TODO(you) 1a-2: Initialize a state variable 'loading' of type boolean (default true).
> 
>   // --- Task 1b: Fetch Data ---
>   // TODO(you) 1b-1: Write a useEffect hook that runs once on mount.
>   // TODO(you) 1b-2: Inside useEffect, fetch from '/api/user', parse JSON, and update 'user' state.
>   // TODO(you) 1b-3: Set 'loading' to false in a finally block.
> 
>   // --- Task 1c: Render ---
>   // TODO(you) 1c-1: If loading is true, return a <p>Loading...</p>
>   // TODO(you) 1c-2: If user exists, render their name in an <h1> and email in a <p>.
>   
>   return (
>     <div className="p-4 border rounded shadow-sm">
>        {/* TODO(you) 1c-1 and 1c-2 go here */}
>     </div>
>   );
> };
> ```
> Run `npm run dev` to verify the page loads (it will be empty for now). Let me know when you want a review!

*(You write the code, but you get stuck on the useEffect syntax...)*

**You:**
> I'm stuck on 1b-1. Can I get a hint?

**Cursor AI:**
> A `useEffect` hook takes two arguments: a callback function containing your logic, and a dependency array. If you want it to run only once on mount, think about what you should pass as the second argument. 

**You:**
> Ah, an empty array. Got it.
> Okay, I finished the implementation. Please review.

**Cursor AI:**
> Reviewing your code:
> - **Syntax:** Looks great.
> - **Logic:** Your fetch logic is correct.
> - **React Idioms (Critique):** I noticed you didn't include a `.catch()` block in your fetch chain. In React, unhandled promise rejections can cause silent failures in the UI. Consider adding an `error` state.
> 
> Fix that, and we can wrap up!

**You:**
> Fixed. We are done with this task — clean up learning comments.

**Cursor AI:**
> *(AI removes all `TODO(you)` comments, section headers, and leaves you with a perfectly clean `UserProfile.tsx` file)*
> Cleanup complete. Ready for the next task!
