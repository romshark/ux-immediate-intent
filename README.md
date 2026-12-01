# UX: Why immediate intent is better than optimistic updates.

Don't bother looking into the AI-generated HTML sources (Claude Opus 5.5); I didn't read them and neither did I plan to make them well coded because all I cared for was sending the message and explaining it well in the little time that I had. Look at the [rendered site](https://romshark.github.io/ux-immediate-intent/) instead.

It's [not AI-slop](https://www.slopmanifesto.com/) because I spent many hours getting the site, the texts and animations just right, and you'll likely only spend minutes looking at it, so I hope it's worth your time.

## Terminology

It appears there's no one common and clear interpretation of "optimistic updates". So to be clear, I define "optimistic updates" as UI updates that show you the final result of an operation that's assumed to succeed but hasn't completed yet, without explicitly indicating that the result is still unconfirmed.

The docs for [React's useOptimistic](https://react.dev/reference/react/useOptimistic), [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates), [Pinia Colada](https://pinia-colada.esm.dev/guide/optimistic-updates.html) (Vue) and [Phoenix LiveView](https://hexdocs.pm/phoenix_live_view/syncing-changes.html) all show examples similar to my immediate intent examples. However, they also use the same term for examples that present unconfirmed results as final, with potential rollback in case of failure. Such ambiguity easily leads to misunderstandings and bad decisions in UX design and frontend code. That's why I call the honest pattern "immediate intent" rather than any flavor of "optimistic update".

Also, by my interpretation, "pessimistic UI" doesn't require any sort of feedback between the invocation of the action and displaying the final result. Pessimistic UI can basically be clicking a button, seeing no changes for a while, until finally seeing the result (success/error). Immediate intent rules that out and requires *immediate* feedback on the *intent*.