# Product Wingman

Seventeen product management frameworks as boards in your chat, by Response Shift.
The boards, the checks they run and the optional Response Shift review are built on
Response Shift's product management knowledge.

Ask your agent about a product decision. It picks the framework that fits, or more
than one, and opens it as a board with what you already said: the same board
each time, with your own points side by side. Anything your agent
filled in is marked as its own until you change or confirm it. You drag, score and
edit, and the board shows what your entries add up to as you work: a first place
that hangs on one estimate, a scope where most things are a Must, a feature planned
before what it depends on. Nothing goes to your agent until you press Submit; your
agent then works from the board as your input and can reopen it with changes.

## What to ask, and what you get

**Decide what to build first.** Ask:

> I have one engineer next quarter and three requests: bulk export, single sign-on and a
> mobile app. Which comes first?

A RICE board opens with the three filled in. You add your numbers. It ranks them and
shows when first place hangs on one estimate.

**Agree who owns what.** Ask:

> Product, marketing, sales and support are all on our pricing launch. Who should own
> what?

A RACI board opens with the four teams. It shows when nobody is accountable.

**See what customers are trying to get done.** Ask:

> Freelancers tell us they want to get paid faster. What are they really hiring our
> invoicing tool for?

A Jobs To Be Done board opens with what you know. What your agent added stays marked
until you confirm it.

**Ask a short question, no board needed.** Ask:

> Many people try our app once and never come back. Should we send them more emails?

Your agent answers in text from short notes on twelve product subjects that come with
the plugin: why people try it and do not return, two ways to go and the
sign that would tip it. The choice stays yours.

## Set it up once

Add the plugin, open it under **Plugins**, **Installed**, and sign in once with a Response
Shift account. Then ask in any conversation.

From the command line:

```
agy plugin install https://github.com/RSDev1-1/product-wingman-antigravity
```

Then open `/plugin`, expand the plugin under **Installed** and choose **Sign in**.

## A review only when you ask

Your boards go to your own agent. Your agent reviews a board when you ask it to. Only when you ask for a Response Shift review, on the board or through your
agent, is that board sent to our reviewer. A
review costs Product Mastery credits, and a connection can ask for one only if you
allowed it when you connected it or later in Settings.

Our reviewer is an AI model, not a person, and not your own agent. The Response Shift
review is written by an AI model run by Anthropic. Our server sends Anthropic
the board you asked us to review and nothing else from your chat. Before that, TypeSafe
checks that the request is safe to send to an AI model. The
[privacy statement](https://product.responseshift.com/plugin/privacy) lists every
company that handles a review.

Frameworks: Opportunity Solution Tree, Impact vs Effort, Jobs To Be Done, Feature
comparison, Positioning, RICE, ICE, MoSCoW, RACI, Roadmap builder, KPI tree, Affinity
diagram, SWOT, Business model map, Ansoff Matrix, Value proposition fit and
Lean Canvas.

## Your work, kept between chats

If you choose it when you connect, Product Wingman also keeps:

- **Projects:** one product from discovery to launch, step by step. A board you submit
  for a step is saved in that step.
- **Second brain:** your decisions, customer feedback, client processes and what your
  stakeholders think, as short notes. Your agent looks them up at the start of product
  work and saves what you tell it.

Keeping work is off for each app until you say yes. Until then your agent may show you a
card with that question, once in a chat, when you mention something worth keeping;
“Don't ask again” on it ends that. The card holds nothing from your chat, and your agent
sends none of your decisions or notes to be kept before you say yes. Then they go to
your Response Shift account. Your agent says where each note went, and you can undo it.
You see, export and delete everything on your own pages, and it stays until you delete
it.

Where the AI tidy-up is on for your account, it is also done by an AI model run
by Anthropic. It reads notes in Second brain and answers only whether one note already
says everything in another, or whether two decisions disagree. Nothing the model writes
is stored or shown. The privacy statement says which notes it reads, and how to turn it
off.

## One Response Shift account

The first time you use it, Antigravity asks you to sign in with a Response Shift account.
Each account has 60 tool calls an hour and 300 a day, shared by
all the apps you connect. Response Shift stores a board
only when you save it to a project step. It keeps your account id with your connections, the day you first opened a
board with each and the first later day you opened one again, this hour's and today's call counts, a credit
record for each review you ask for, and an anonymous daily count of use per tool,
framework and kind of app. Read the [privacy statement](https://product.responseshift.com/plugin/privacy).

## Where the boards show

Boards show in the Antigravity desktop app. In the command line, in an editor and on a
phone your agent works through the framework with you in text.

The server also lists a few tools that only the board's own buttons use, such as the one
behind Submit. Your agent is told to leave those alone.

How to add it to other apps is on
[product.responseshift.com/plugin](https://product.responseshift.com/plugin).

## Support

support@responseshift.com
