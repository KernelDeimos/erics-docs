# Practical Commits

## Setting the Scene

Here's the idea: like [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0-beta.2/)
but easier to adapt. Instead of being incompatible with the conventions
so many are familiar with, such as practices many have adopted from the
Linux Kernel repository and what is described in Tim Pope's well known
article [A Note About Commit Messages](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html),
embrace these conventions.

There are two competing conventions, as I see it:
- "Kernel Style", like [Tim Pope's article](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
- [Conventional Commits](https://www.conventionalcommits.org/)

A new standard can be introduced while still avoidiing the situation
described in [XKCD #927](https://xkcd.com/927/), because it turns out
these conventions ***are not inherently mutually exclusive***.

## Developing the Solution

### Pros of Conventional Commits

What do we get from something like Conventional Commits that's
missing from Kernel-style commits? Categorization. We can tag
commits into categories (the `type(scope)` in Conventional Commits)
and that allows us to build tools that write changelogs, process
documentation, automate maintainer assignment, and anything else you
can think of that you might do with `type(scope)` prefixes in
commit messages.

Standardizing footers seems like a good idea.
What about the footers? Well, those seem to work fine in both
conventions. I don't think anybody is arguing against using footers.

### Cons of Conventional Commits
- Why is every non-functional change called a "refactor"?
  I think this doesn't follow everybody's definition of the term;
  many associate "refactor" with large architectural changes.
- The specification for "footers" looks like it's aiming to be
  compatible with Git trailers, but when interpreting the
  specification literally it is not. By the letter of the spec,
  new footers are allowed to start in the middle of what would be
  considered the value of a trailer.
- **the big problem:** you have to police your contributors or
  always squash-and-merge PRs and re-write messages.


## Enter: Practical Commits

The idea here is that all possible commit messages adhere to the spec,
but the spec has recommendations for well-formed commit messages and
describes how they are interpreted by software.

This is not a formal spec, but instead a series of examples that could
inform a formal spec.

In general, the following format is still adhered to:

```
<Summary>

<Body>

<Trailers>
```

Kernel-style commits are allowed:

```
Fix S3 file upload
```

As well as type-prefixed commits:

```
fix: S3 file upload
```

### The `<Summary>`

#### Typed vs Untyped

A prefixed summary specifies its "type"; this has type `doc`:

```
doc: clarify second argument to db.write
```

The "null prefix" implies a type of `update`:

```
: clarify second argument to db.write
```

Most Kernel-style summaries also have implied type `update`:

```
// original
Clarify second argument to db.write
// interpreted
update: clarify second argument to db.write
```

**Some** Kernel-style summaries may be interpreted differently:

```
// original
Fix S3 file upload
// interpreted
fix: S3 file upload
```

I propose the following "first-words" be interpreted as types:
- `fix`, `refactor`, `revert`, `fixup`, `lint`

and the following "first-words" be translated to types:
- `Document` as `doc`

Commit summaries that are ambiguous have implied
type `update` as well:

```
// original
clarify second argument to db.write
// interpreted
update: clarify second argument to db.write

// original
clarify second argument: db.write
// interpreted
update: clarify second argument: db.write
```

Some summaries are "auto-corrected":

```
// original
doc : update the documentation
// interpreted
doc: update the documentation

// original
doc:update the documentation
// interpreted
doc: update the documentation
```

### 

#### "Slash" commits

Commits beginning with `/` are instructions for tools like
changelog generators, semver determiners, etc.

These commits may be empty. (i.e. created with `--allow-empty`)

#### `/retrofix`

Perhaps `/retrofix` is used to retroactively change how
previous commits are interpreted.

```
/retrofix: migrate "chore" prefix to "tool"

given
  has-type chore
then
  set-type tool
```

```
/retrofix: oops, didn't want to do that

undo-retrofix: c632e476
```

#### Well-Formed 

A Well-Formed commit summary is one where the intended interpretation
is clear. It either looks like a Kernel-style summary, or a prefixed 
summary. This means:
1. It starts with a capital letter; OR
2. It begins with a lower-case letter or `:`, and the first `:`
   occurs before any whitespace character.

Kernel-style summaries have an implied representation in prefixed
style:

```
Write a short summary
```

is the same as:

```
update: write a short summary
```

#### Not Well-Formed

```
this is an example: not well-formed
```

This commit may be skipped for certain tasks like changelog
generation, and may display a warning. If it's interpreted, it
should be interpreted like this:

```
update: this is an example: not well-formed
```