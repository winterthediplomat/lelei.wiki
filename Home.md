Welcome to the lelei wiki!

## What's Lelei? ###

Lelei is a source-to-source non-validating compiler from XML to WireShark Generic Dissector format.

### What are generic dissectors and when they become useful? ###

As you probably know, Wireshark is one of the best tools around if you develop network-based applications. If your problems require such a solution, you may need to create custom protocols over TCP or UDP: that's when dissectors become useful.  
There are a lot of ways to create your dissector to tell Wireshark how it should interpret your packets: C, Python or Lua are good languages to write plugins and dissectors. Another cool plugin, written in C, is [WSGD](http://wsgd.free.fr), which lets you define your protocol in a declarative way. It enables non-programmers (testers, for example) to write Wireshark dissectors without having to learn a programming language.

### So, what does Lelei offers to be useful? ###

Lelei builds on top of WSGD, and offers an XML interface to generate generic dissectors in a easy way
with a faster feedback loop (sometimes, Wireshark takes a bit to start, and wsgd errors may be not _that_ clear).

### XML? 90s called, they want their markup language back ###

Lelei uses an AST to let future contributors create a different frontend ("parser"). You can do it, if you want :D