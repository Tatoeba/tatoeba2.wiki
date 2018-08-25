This article explains the meaning of the [labels][1] that we are using in our [issues][2].

[1]:https://github.com/Tatoeba/tatoeba2/labels
[2]:https://github.com/Tatoeba/tatoeba2/issues


### Type of issue

* [`enhancement`][enhancement] - The issue describes a problem that requires a change in the current functionalities of Tatoeba.
* [`bug`][bug] - The issue describes a problem with a feature that doesn't work as expected.
* [`regression`][regression] - The issue describes a bug for a feature that used to work just fine.
* [`optimization`][optimization] - The issue describes a problem of performance (the feature works, but is very slow).
* [`lang-request`][lang-request] - The issue contains a request related to languages in Tatoeba: [adding a new language][3], changing the icon or changing the name of a language.

Note that when there is no clear, written, agreed specifications of what a feature is supposed to do (which is currently the case with Tatoeba), the line between a bug and an enhancement is not always obvious. This can result in some issues being labelled `enhancement` instead of `bug` or vice versa.

[enhancement]: https://github.com/Tatoeba/tatoeba2/labels/enhancement
[bug]: https://github.com/Tatoeba/tatoeba2/labels/bug
[regression]: https://github.com/Tatoeba/tatoeba2/labels/regression
[lang-request]: https://github.com/Tatoeba/tatoeba2/labels/lang-request
[optimization]: https://github.com/Tatoeba/tatoeba2/labels/optimization
[3]: http://en.wiki.tatoeba.org/articles/show/new-language-request


### Effort

* [`effort:low`][effort:low] - The issue can be solved by someone who does not have a lot of experience in programming. This label is useful for new members who want to join the development team.
* [`effort:medium`][effort:medium] - The issue requires a more experienced developer. This label is useful for developers who are familiar with Tatoeba's codebase and are aspiring to become core developers.
* [`effort:high`][effort:high] - The issue requires expert knowledge.

The effort label is obviously not going to be always accurate, but it gives an indicator for developers to decide what they want to work on.

[effort:low]: https://github.com/Tatoeba/tatoeba2/labels/effort:low
[effort:medium]: https://github.com/Tatoeba/tatoeba2/labels/effort:medium
[effort:high]: https://github.com/Tatoeba/tatoeba2/labels/effort:high


### Severity

* [`severity:low`][severity:low] - The issue has no significant impact on user experience. It is noticeable, but not bothering.
* [`severity:medium`][severity:medium] - The issue is moderately annoying for users, but they can still live with it.
* [`severity:high`][severity:high] - The issue is a handicap for users.

The severity of an issue does not always correlate with how soon it gets fixed. Some issues may be high severity but are very difficult problems, and may require months (or maybe years) to be solved. It does however influence how much effort we want to put into solving it.

[severity:low]: https://github.com/Tatoeba/tatoeba2/labels/severity:low
[severity:medium]: https://github.com/Tatoeba/tatoeba2/labels/severity:medium
[severity:high]: https://github.com/Tatoeba/tatoeba2/labels/severity:high


### Priority

We do not have, and do not plan to have, priority labels. 

We used to have such labels (namely `priority:low`, `priority:medium` and `priority:high`) but they have been removed because we do not have any reliable formula to define priority and it was never a driver for us to solve a certain issue before another.

We however have a label for issues we know we won't be working on at all (or at least not in the next 5-10 years):

* [`out-of-scope`][out-of-scope] - The issue may be a valid enhancement but we decide to abandon it in order to be able to focus on other issues that we consider much much more important.

There are tons of features we could implement to make Tatoeba an even more awesome tool than it is but unfortunately, at some point, we have to face the fact that we cannot do everything, neither can we do everything perfectly. In order to keep the list of issues free of "noise", we close `out-of-scope` issues a few weeks after labeling them, unless there is any reasonable objection.

[out-of-scope]: https://github.com/Tatoeba/tatoeba2/labels/out-of-scope