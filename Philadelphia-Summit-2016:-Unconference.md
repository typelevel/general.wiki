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