This article explains the meaning of the [labels][1] that we are using in our [issues][2].

We are in the process of cleaning up our labels therefore some issues may not be labelled as explained in this article, but our goal is to review all the issues so that the labels correspond to what is described in this article.

[1]:https://github.com/Tatoeba/tatoeba2/labels
[2]:https://github.com/Tatoeba/tatoeba2/issues


### Type of issue

* [`enhancement`][enhancement] - The issue describes a problem that requires a modification in the current functionalities of Tatoeba, to provide a better user experience. This enhancement can be some optimization (for instance making something load faster), or can be the implementation of a completely new feature.
* [`bug`][bug] - The issue describes a problem with a feature that doesn't work as expected.
* [`optimization`][optimization] - The issue describes a problem of performance, which can cause slow response time for end users.
* [`lang-request`][lang-request] - The issue contains a request related to languages in Tatoeba: [adding a new language][3], changing the icon or changing the name of a language.

Note that when there is no clear, written, agreed specifications of what a feature is supposed to do (which is currently the case with Tatoeba), the line between a bug and an enhancement is not always obvious. This can result in some issues being labelled `enhancement` instead of `bug` or vice versa.

[enhancement]: https://github.com/Tatoeba/tatoeba2/labels/enhancement
[bug]: https://github.com/Tatoeba/tatoeba2/labels/bug
[lang-request]: https://github.com/Tatoeba/tatoeba2/labels/lang-request
[optimization]: https://github.com/Tatoeba/tatoeba2/labels/optimization
[3]: http://en.wiki.tatoeba.org/articles/show/new-language-request


### Status

* [`status:pending`][status:pending] - The issue is being analyzed and discussed, but has no solution yet or is still missing information. This label is useful for non-developers who would like to help define issues and/or find solutions for issues that are currently in the spotlight.
* [`status:accepted`][status:accepted] - The issue is valid and there is enough information to start implementing a solution. This label is useful for developers to quickly find issues they can safely work on.
* [`status:rejected`][status:rejected] - The issue is considered to be likely invalid, or likely not something that we can fix. An issue that is marked as rejected will not be closed right away. We leave it open another couple of weeks for members to react before we decide to really close it.

[status:pending]: https://github.com/Tatoeba/tatoeba2/labels/status:pending
[status:accepted]: https://github.com/Tatoeba/tatoeba2/labels/status:accepted
[status:rejected]: https://github.com/Tatoeba/tatoeba2/labels/status:rejected


### Effort

* [`effort:low`][effort:low] - The issue can be solved by someone who does not have a lot of experience in programming. This label is useful for new members who want to join the development team.
* [`effort:medium`][effort:medium] - The issue requires a more experienced developer. This label is useful for developers who are familiar with Tatoeba's codebase and are aspiring to become core developers.
* [`effort:high`][effort:high] - The issue requires expert knowledge.

Only issues that have been accepted should have an effort label. We cannot estimate the effort before deciding on a solution.

The effort label is obviously not going to be always very accurate, but it gives an indicator for developers to decide what they can work on.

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

We used to have such labels (namely `priority:low`, `priority:medium` and `priority:high`) but they have been removed because we do not have any reliable formula to define priority and priority was never a driver for us to solve a certain issue before another.