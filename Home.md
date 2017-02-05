Shared Parser is a platform for tackling the enormous task of parsing the world’s open-source text.  At the most basic level, Shared Parser is a peer-to-peer (p2p) network of browsers organized by a single cloud server/database.  The server has a queue of every Wikipedia article and GitHub repo, and the p2p network takes items off the queue to parse them.

The parsing done by the browsers is extremely costly and redundant.  A variety of parsing METHODS are used, and a master dictionary of usages is (probably?) kept on the cloud server.

The results of the every parsing method is stored for every queue item, and the most prolific methods are dynamically tracked and used live.

The goal is to be able to access any parsed source and compare, paragraph by paragraph, function by function, the source to every other source.  Similarity is established using the currently most successful parsing METHODS.

In this way, the gigantic task of parsing the world’s text is taken on by the ‘super computer’ network of all active p2p users.

Shared Parser also presents an open API for query the text.  Queries can be made using anything from a single word to an entire article/repo.

In the future, the goal would be for users to be able to have an online ‘desktop’ full of documents that they upload or write on the website.  They are then connected to users or articles/repos that contain similar text.

Users that have identical text would be connected, and in a sense, they ‘share’ a document.  They more they make changes to that document which are not shared by their peer, the more they diverge and become ‘less similar’.

This is sort of like a ‘google docs on top of GitHub’, or perhaps a GitHub on top of GitHub.  Users can ‘fork’ each other live, and immediately see all other forks and the various levels of similarity.

As a user, I can work on my GitHub project and see (down to the line of code) similar or identical code.  I can even get extremely useful code completion, or even paragraph completion.
