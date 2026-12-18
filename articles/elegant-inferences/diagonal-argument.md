---
layout: page
title: Infinity and beyond (Cantor's diagonal argument)
permalink: /elegant/cantor-diagonal
last_modified_at: 17-12-2026
---

Many of us get a rush when we learn about infinity. Our immediate physical world
is finite, and we have dim appreciation than even things like the number of
grains of sand on all the beaches of the world are finite. So infinity really
stretches the mind.

The farthest I personally got with infinity was the fascinating and elegantly
simple demonstration that there are multiple levels of infinity: some things are
more infinite than others. This is due to Cantor, and is called Cantor's
diagonal argument.

The first infinity, and the one most of us get to, is "countable infinity" and
is the notion that the natural numbers 1, 2, 3, ... go on for ever.

So, if 1, 2, 3, ... goes on for ever, how can there even be something more?

Cantor's magic trick is something else. Here it is. Don't blink. Keep your eyes
on the cards.

Let us construct an infinite sequence of As and Bs like `ABBBAAABBABABB ...`.
Since this sequence is infinite, we can have an infinite number of such
sequences all different from each other.

We can imagine writing down all of these different permutations in an infinite
list numbered 1,2,3 ...

```
1   A A B B B B A B B B B B B ...
2   B B A B B B A B A B B B B ...
3   A A B A B B A B B B A B B ...
4   A B B B B B A B B A A B B ...
5   A A B B B B A B A A A A A ...
...
```

Looks harmless. A number for each sequence and a sequence for each number,
right? 

Now that we have been lulled into a sense of complacency, Cantor springs a
brutal intellectual ambush. It's so brutal we don't even see it, even
though we've been told we are being ambushed. Right. Now.

Let us, Cantor suggests, do some cross-checking. 

Let us construct a sequence `S'` as follows:

1. Take the first letter of sequence 1 and flip it. 'A -> B' This is the first
   digit of `S'`.
1. Take the second letter of sequence 2 and flip it. `B -> A`
   This is the second digit of `S'`.
1. Keep doing this.

```
1  [A]A B B B B A B B B B B B ...
2   B[B]A B B B A B A B B B B ...
3   A A[B]A B B A B B B A B B ...
4   A B B[B]B B A B B A A B B ...
5   A A B B[B]B A B A A A A A ...
...
```
So we build up the sequence

`S' B A A A A ...`

Since `S'` is just a sequence of `A`s and `B`s it's just one of those sequences
we have in our infinite list of sequences, right?

So, asks Cantor, please look into our infinite roster of all such sequences _in
the universe_ and tell us what is the index, the roster number, of `S'`.

This is an easy task. Let's go down the roster systematically.

1. It can't be 1: The first letter is different. 
2. It can't be 2: The second letter is different.
3. It can't be 3: The third letter is different.

...

Now do you see it?

This sequence _can't_ be in the roster. 

**There is something missing from our _infinite_ roster.**

I see the proof, I know it's correct, but I can't accept it! I feel something
like outrage at this travesty.

The card trick here, the sleight of hand, I suspect, has something to do with
the fact that these are _infinite_ sequences. We have an infinite list of
infinite sequences and there is something squirmy there.

Regardless, the proof is clear. No matter how you look at it, there are more of
these infinite sequences than there are infinite natural numbers.

When I think about this, I can't go to sleep.

