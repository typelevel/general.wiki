# Unconference Proposals for March 3

See the [event page](http://typelevel.org/event/2016-03-summit-philadelphia/) for the Day 1 schedule.

You can already add proposals for the Unconference here. Please use the following template:

### Becoming a dog person (title)

```
* Type: talk/round table/tool demo/...
* Speaker (or moderator): Tigger & Maja
* Length: 30 min/60 min/...
* Description: Everybody is talking about Cats, but what about Dogs?
```

If you don't want to give a talk, you can still use the template, but write _(wishlist)_ in the title.
Prospective participants or speakers/moderators, please feel free to add yourself if you're interested.
This page is informal – talks can be listed here to gauge interest and connect with people who have similar interests.

**This is a wiki, feel free to edit away!**

## Proposals

### How to make an API behave

* Type: talk
* Speaker: Lars Hupel (@larsrh)
* Length: 30 min
* Description: Isabelle is a theorem prover which is written mostly in Standard ML. However, it uses Scala as its "systems programming language", e.g. for the IDE plugin and the underlying communication protocol. That Scala API is written in a completely different style than usual in Scala. To be able to reuse it in different context, I've applied some tricks to make it more well-behaved: introduction of type classes, class-loading magic against mutable state and replacing actors by monadic futures. All that with no changes to the original code. I will demonstrate some of the tricks I've learned during that process.

### Fun and Games with Doobie and Cofree

* Type: talk/demo
* Speaker: Rob Norris (@tpolecat)
* Length: 30 min
* Description: One of the great things about functional programming with interesting types is that APIs can often be applied in unexpected ways. In this talk I will demonstrate using the Cofree comonad (which provides a useful generic way of working with recursive structures) with doobie's pure monadic API to provide a natural mapping from a recursive structure to an efficient relational representation.
* Trigger warning: fixpoints


### Automatic context passing with Shapeless

* Type: talk/demo
* Speaker: Ratan Sebastian (@ratansebastian)
* Length: 30 min
* Description: I recently came across some code that was dynamically verifying that the stages of a pipeline ( a list of functions ) could be composed ( the input of a stage was a subset of the outputs of previous stages ). I figured there had to be a way to do this kind of verification at the type level and this started my first peak under the hood of Shapeless. I came up with a solution that seems pretty generic and novel to me. I'd like to demo it. Also hope to present some broader type level programming intuitions that I came to in the process as a n00b. An early version of the solution is [here](https://gist.github.com/rjsvaljean/7be5918f5a4b08738a72)

### End-to-End HTTP Streaming with Finch

* Type: talk/demo
* Speaker: Vladimir Kostyukov (@vkostyukov)
* Length: 30 min
* Description: Finch 0.10 was shipped with an initial HTTP streaming support powered by Twitter's [AsyncStream](https://github.com/twitter/util/blob/develop/util-core/src/main/scala/com/twitter/concurrent/AsyncStream.scala). So it's now very possible (and easy!) to enable an idiomatic request/response streaming for Finch endpoints. In this talk/demo, we will walk through `AsyncStream` API and see how it's incorporated in Finch. No Finch/Finagle experience is required: having a basic understanding how `List.map` and `List.foldLeft` work is sufficiently enough to start writing streaming endpoints.

### Visually diffing Scala data structures
* Type: demo
* Speaker: Jan Christopher Vogt (@cvogt)
* Length: 10 min
* URL: http://github.com/xdotai/diff
* Description: At @xdotai we built an open source tool to quickly and easily see the exact differences between two larger, nested Scala data structures made out of case classes, collections, etc. It's implemented using type classes and Shapeless. I could give a short demo and a quick run through the implementation.

### Awesome, cute, convenient ad-hoc lenses
* Type: demo
* Speaker: Jan Christopher Vogt (@cvogt)
* Length: 5 min
* URL: https://gist.github.com/cvogt/1ff6b368f511bd292d0a
* Description: At @xdotai we contributed a patch to Monocle that allows generating lenses for chained paths into case classes and built a tiny wrapper for ad-hoc lenses on top of it. Instead of `a.copy(b = a.b.copy(c = 5))` you can now do `a.lens(_.b.c).set(5)` as well as `a.lens(_.b.c).modify(_ + 1)`. I'll show usage and implementation.

### Cuckoo: Typelevel Scala as a Typesafe Scala plugin?
* Type: demo
* Speaker: Miles Sabin
* Length: 15 min
* Description: Cuckoo is a proof of concept demonstrating that contrary to popular belief it's possible to alter the Scala parser and name/typer using a compiler plugin in a vanilla released Scala compiler. I'll demo the plugin, and discuss of the pros and cons of plugins vs. a forked compler.

### Typelevel: Mission and Governance
* Type: round table
* Moderator: To be nominated on the day
* Length: 60 min
* Description: Focussed discussion of the following topics and anything else relevant as decided on the day,
  * Discussion about Typelevel's aims and purposes, decision making processes and general constitution.
  * Can/should Typelevel have a "corporate voice"?
  * What are the membership criteria for prospective Typelevel projects?
  * How should Typelevel reach out to the wider Scala community?
  * How can Typelevel be more diverse?
  * Should there be a non-profit Typelevel corporate entity?

We should attempt to put together an agenda for discussion beforehand.

### Whither Scala?
* Type: round table
* Moderator: To be nominated on the day
* Length: 60 min
* Description: Focussed and constructive discussion of the following topics and anything else relevant as decided on the day,
  * The evolution of Scala and its ecosystem.
  * Lightbend Scala/Typelevel Scala/Dotty.
  * The standard library and alternatives.
  * Typelevel's relationship with Typesafe/Lightbend.
  * How should Typelevel work with EPFL?
  * The status of the SIP/SLIP process(es).

We should attempt to put together an agenda for discussion beforehand.
  
### Organizers and Programme Committee report
* Type: round table
* Moderator: An organizer/PC member
* Length: 30 min
* Description: Report back from the organizers and PC on how the organization of the conference went. Things that went well, things that went not so well, lessons we should learn for next time.

### Type classes, laws and local instances
* Type: round table
* Moderator: TBD
* Length: 30 min
* Description: Are local instances evil or something valuable and distinctive which Scala has to offer? Are lawless type classes unredeemable reprobates, or can they be managed and put to good use? There is controversy in the Typelevel community on these and related questions which has an effect on the evolution of Typelevel libraries, especially Algebra, Cats, Alleycats and Kittens. This round table will give us an opportunity to present all sides of the debate and come to a consensus which we can build on.

### "How do dogs relate to cats?"
* Type: round-table
* Moderator: stew
* Length: a couple of thousands of seconds
* Description: We have had a hard time figuring out what role generic data structures should play in cats. We eschewed `IList` and `Maybe` from scalaz, but we embraced creating our `Xor` instead of using `scala.Either`. We currently have `Streaming` in cats (but perhaps not for long).  Stew has started collecting all these data-structures in the [dogs](https://github.com/stew/dogs) project, but he is unsure if dogs should depend on cats or cats should depend on dogs. On one hand it would be nice to start to create what might become somewhat of an alternate standard library that cats and other projects could sit on, but when trying to create a better standard library, one finds oneself quickly yearning for some of the typeclasses in cats. The purpose of this session would be to figure out how we can reach a consensus on what data-structures we should have in cats, and which don't belong, and to figure out how all these libraries (including algebra) should relate.

### "Teaching Typelevel Scala"
* Type: round-table
* Moderator: Dave Gurnell (@davegurnell)
* Length: 30 min (or maybe 60 min... unsure)
* Description: This is the session Noel proposed following Raul's talk yesterday. A round-table discussion about tools and teaching material to help people get into Scala and Typelevel. What are we developing? What can people get involved with? Can we brainstorm new and awesome ideas? Improvements to documentation? Teaching methodologies and content? And so on.



