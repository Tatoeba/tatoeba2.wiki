Somehow you've stumbled upon Tatoeba, found the project (very?) interesting and would like to contribute to it as a developer. This article is here to help you get started.


## Get in touch with us

The first thing you need to do is to contact us and let us know about you. There are 2 main ways to get in touch with us:

- **Google group**: you should use in priority our [Google group](https://groups.google.com/forum/#!forum/tatoebaproject) to announce that you'd like to join the dev team. Note that the Google group is public and anyone on the Internet can see your post.
- **Email:** team@tatoeba.org (if you are too shy to post in the Google group).

You can keep it short and simply say you would like to join the dev team, and tell us your **GitHub username** (required). But we would appreciate if you tell us a bit about yourself as well (optional):

- Where are you from? Which languages do you speak?
- How much experience you have in programming/web development? Don't worry, you don't need to be an expert or anything.
- How did you discover Tatoeba and what is your username on Tatoeba (if you have an account)?
- Is there something specific you'd like to work on?


## Github

Our source code is hosted on [Github](https://github.com/Tatoeba/tatoeba2) so you'll need to create an account there, if you don't already have one. 
If you are new to Git and/or Github, you'll have to spend a bit of time learning about it. You'll especially need to understand how to submit a pull request. **Please read [our guidelines][1].**

You can take a look at our [issues](https://github.com/Tatoeba/tatoeba2/issues) and see if there's any problem listed in there that you'd like to try and solve. If you want to get started ASAP, you should focus in priority on the ones that are labeled [status:accepted](https://github.com/Tatoeba/tatoeba2/labels/status%3Aaccepted) because the other issues still need to be discussed and analyzed. You can also check the ones labeled [bug](https://github.com/Tatoeba/tatoeba2/labels/bug).

[1]: https://github.com/Tatoeba/tatoeba2/wiki/Guidelines-for-submitting-pull-requests


## Install Tatoeba and explore the code

You will need to install Tatoeba on your machine so that you can test your code before you submit it to us.

The instructions to install Tatoeba can be found in the [README](https://github.com/Tatoeba/tatoeba2#tatoeba) of the Github repository.

If you have any trouble installing and running Tatoeba locally, do not hesitate to ask for help in the Google group or on IRC (server: freenode, channel: #tatoeba).

You should then explore the code. In order to not get lost in the code, you will need to learn about [CakePHP](http://cakephp.org/). We currently use [version **1.3**](http://book.cakephp.org/1.3/en/).
Note: Tatoeba's code is located in the `app` folder. You don't really need to look at the other folders.


## Team invitation

After you've contacted us and told us your GitHub username, you will receive an invitation to join one of our teams on GitHub.

At the beginning, you will only have **read access** to the repository. It means that you cannot push code directly to it, and must open a pull request. Again, if you are new to Github, please take the time to search and read about [pull requests][1] and about keeping your fork repository in sync with Tatoeba's repository. You will need to know about these things because you will be sending us code only via pull request for your first tasks.

Later on, if you are motivated to continue in the long term with us, we will move you into another team where you will have **write access** to the repo and won't necessarily have to open pull requests anymore (for small issues at least).


## Your first tasks and pull requests

If you managed to find an issue you want to work on, you can start right away. Just let us know that you want to work on that issue by posting a comment saying "I would like to work on this issue". Don't hesitate to ask questions if the issue does not have enough information.

You don't have to wait to be invited to our team and you don't have to wait for a confirmation from us before you start working on an issue. Just post your comment and start working in it. 
Make sure however that you are not starting an issue that is already assigned to someone. If an issue is assigned, it means the assignee is working on it, or at least plans to.

If you haven't found any issue you could work on, somebody (most likely [Trang](https://github.com/trang)) will try to find for you an issue that should be easy enough to get started.


## Our workflow

### Website updates

We update Tatoeba more or less twice a month.

There is a [milestone](https://github.com/Tatoeba/tatoeba2/milestones) created for each update. If you've sent us a pull request and are wondering when your code will be integrated and deployed into production, you can simply check if your issue is added to one of the milestones.

You can check the [closed milestones](https://github.com/Tatoeba/tatoeba2/milestones?state=closed) to get an idea of what has been released in the past updates.


### Dev website

We have a [dev website](http://dev.tatoeba.org) where our users can test some of our code before we release the code on the real (production) website.

When we introduce changes, we will most of the time release it on the dev website first. We then ask our users to test and give feedback. We fix stuff or improve stuff based on the feedback. And then we release on the production website.

If you'd like to explore the features of Tatoeba without being afraid of polluting the database of the production website, feel free to use the dev website.


## Thanks for your interest and happy coding

That's pretty much all you need to know to get started. If there's anything that is not clear or if there's anything important to know for new developers that we didn't mention, don't hesitate to let us know.