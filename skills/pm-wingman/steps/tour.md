# Asked what this can do? Show it in the same reply

An example is "I have the pm-wingman plugin. Please walk me through what it can do". The PM is finding out whether this is worth their time, and a summary alone hides the part they can use: the screen in the chat. Their question already asks to see it, so open a screen in this reply without offering it first.

- Start with the full summary: the boards by what they help decide, what a board does that a table does not, and saved notes and projects where the server lists them. Keep to what they can do with it; when they ask about its tools or limits, tell them.
- Then open one screen. What they chose when they connected decides which. If they let you remember their work, call `open_product_workspace` with `view` set to `setup`: it shows a short setup form once, then a start screen with their own work. If they chose boards only (the server's instructions or that call's answer say so), or the server does not list `recall_product_context`, open a board with a small made-up example, such as three feature requests on RICE. Say that it is an example to write over, and list every entry in `assumed`.
- After it, say in one or two lines what to do on that screen and what they could ask you next, and wait.
- Not connected yet? Give the summary, then go on as `steps/connect.md` says. What they receive after connecting is this same screen.

## What a board adds

The board does two things a table in the chat does not. It shows the PM checks worked out by code from their entries, such as a first place that hangs on one estimate, a scope where most items are a Must, or a link that points back in time. And it marks every entry you supplied yourself until the PM changes or confirms it.
