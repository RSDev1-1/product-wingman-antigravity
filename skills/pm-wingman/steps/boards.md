# Boards, the less usual steps

The Product Wingman server lists its frameworks with `list_frameworks` and opens them as boards with `open_framework`. Four more tools open the same boards, each for the frameworks of one kind of work: `prioritization_scoring_board`, `strategy_positioning_board`, `customer_discovery_board` and `roadmap_roles_metrics_board`. On some accounts there is also `review_board`. Response Shift runs a model only for `review_board`. The PM signs in once with a Response Shift account; each account has 60 tool calls an hour and 300 a day. You choose the framework, and the board the PM submits is their input for what you are working on together.

## Choose and fill

- When the question spans more than one, open more than one. For example, score the options with RICE, then sequence the winners with the roadmap builder.
- Call `open_framework`, or the tool named for that kind of work, with `framework_id`. Add `product_name` or `product_context` only when the PM gave them.
- On the scoring boards (RICE, ICE) the PM types their own numbers for each option and the board works out each score and the ranking as they type. A PM who wants their own numbers on the options gets one of them, with the options filled in and the scores left empty.
- When the PM asks you to draft the board, you may add entries or estimates of your own. List the text of every one of them in `assumed`, including entries whose numbers are your estimate. The board marks them as yours. Never pass your own estimate off as the PM's, and do not add entries only to make the board look complete.

## After Submit

- The submission arrives as the PM's message handing you the board as input for what you are working on together. It carries the board as text, the board data, the facts and checks the board computed, and which entries are still yours.
- Do not review the board or grade it unless the PM asks. When they ask, review it in your own way.
- The facts and checks are worked out by code from the entries. You do not need to recompute them.
- Entries that are still yours are your own estimates: the PM has not changed or confirmed them yet.
- Offer to reopen the board with the changes the PM wants.
- To reopen a submitted board with changes, pass `board` set to the submitted board data, edited. Do not send `prefill` as well. List in `assumed` the entries the submission says are still yours, and any you add.

## A Response Shift review, only when the PM asks

- Where the server lists `review_board`, the PM can ask for a review by Response Shift, on the board or in the chat. Call it only when the PM asks for one; never offer it in place of your own review. When they ask, call it straight away, without asking them to confirm it.
- Send the board data from the PM's latest submission and the entries that are still yours in `assumed`. Send nothing else from the conversation. If the PM may have changed the board since you last saw it, ask them to press Submit first.
- A review the PM asked for on the board reaches you as context. Work with it as the PM's material, like a submission.
- If the tool refuses, tell the PM what it says, including the page it names.

## No board? Work in text

When a tool ends with the app asking the PM to sign in, the PM receives the board in the next turn after signing in, with the entries you pass then. Say that in one line.

If no board appears for another reason, for example in a terminal, work through the framework's sections with the PM in the conversation, one at a time. The `open_framework` result lists the sections and the checks the board raised; tell the PM the checks.
