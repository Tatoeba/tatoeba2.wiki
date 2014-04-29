## Introduction
See [Bookmarklets](http://en.wiki.tatoeba.org/articles/show/bookmarklets) for an introduction to bookmarklets, including instructions for installing them.

## Link To This Sentence
The following bookmarklet should be executed from the page for a sentence (A) to which you want to link another sentence (B). It prompts you for the URL or sentence number of sentence B.
 
`javascript:var%20a=window.prompt('Enter%20the%20URL%20or%20number%20of%20the%20sentence%20to%20link%20to%20this%20one','');if(a!=null){var%20t=/(http:\/\/tatoeba.org\/[a-z]{3}\/sentences\/show\/)?([1-9][0-9]*)/;var%20r=a.match(t);if(r!=null){var%20an=r[2];location.href=location.href.replace('sentences/show','links/add')+'/'+an};}`

## Go To A Random Page of Sentences in a Specified Language
If you click on this bookmarklet, it will bring you to a random page within the first N pages of the specified language. The example here will take you to a random page within the first 400 pages of Esperanto sentences that have not been translated into English.


*     To change the source language, edit the string "epo".
*     To change the destination language, edit the string "eng".
*     To change the minimum page number, edit the string "1".
*     To change the maximum page number, edit the string "100".

`javascript:var%20p=Math.floor((Math.random()*400)+1);location.href="htt"+"p://t"+"atoeba.org/eng/sentences/show_all_in/epo/und/eng/indifferent/page:"+p;`
