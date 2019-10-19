# What is Node?

Node.js is an open source server environment, in other words, it is a place you can run JavaScript outside the browser. There are better, more in depth answers to the question, but for now this will do. The goal here is to get you up and running.

## Installing Node

It's possible to jump to [installing node](https://nodejs.org/en/download/) **but this is not recommended** as this would give you one single version of the node binary on your machine. The likely hood is you'll be working on more than one node project, and they can often require [different versions of node](#node-versions). To support this, developers use node version managers - the most popular being of the same name [nvm](https://github.com/creationix/nvm) or another, [nodenv](https://github.com/nodenv/nodenv).

Once you have one of the above installed, following the instructions on the respective site, your system will now be able to run different versions of node, depending on the version specified by a project (how this is identified will be explained shortly)

## Using Node

Now that you have installed, let's say, nvm, you'll need to install a version of node (it doesn't matter which for now)

```sh
nvm install node
nvm use node
```

You should now be able to run `node` in a shell and you'll see a `>`.  
*if you see something like `sh: command not found: node` you likely haven't got nvm or nodenv set up fully*
```sh
$ node
> _
```

You can now type a simple JavaScript command and execute after each line:
```sh
$ node
  > _
$ var a = 10 + 5
  > undefined
$ a
  > 15
```
**To exit, you'll need to hit `Ctrl+c` twice**  
*Generally when in doubt, mash `Ctrl+c` till things stop... if really in doubt try `Ctrl+d`*

Now that node is installed and available on your system, you can start cracking on with learning some code! Please go back to [the main Readme](https://github.com/AHDesigns/learn-you-a-javascript-for-great-good#getting-started-with-the-exercises)

---

## Node versions
JavaScript, like any programming language, is constantly evolving to add new features. These can be to increase some aspect of performance, or to add utilities or data structures to make process of writing clean, and scalable JavaScript easier.

These can't just be added to one global Node executable otherwise teams would constantly be retesting their code ran in the same way (or the requirements for running the latest version of node may completely change and suddenly a whole website no longer runs!).

Instead, to manage these changes, new versions of node are released, each one tagged with a number, so that developers know which version they are selecting along with the requirements for that version.

[Node green](https://node.green/) is a place where you can see which features are available in a particular version. You will see features often get a yellow 'flagged' box, before going 'green' in later versions; this means that developers have to 'opt-in' to these new 'experimental' features.

This is a great way for the node team to test how new features will work 'in the wild' before marking the feature as 'green' and stable - available in all future releases.

