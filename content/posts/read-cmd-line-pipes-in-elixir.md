+++
title = "Micro: Read cmd line pipes in elixir"
date = 2019-04-09
aliases = ["/2019/04/09/read-cmd-line-pipes-in-elixir.html"]
+++
# Read cmd line pipes in elixir

Say you want to delete all branches that start with `feature-`.

You can use: [IO.read](https://hexdocs.pm/elixir/IO.html#read/2)

```bash
git branch | grep feature | elixir -e 'IO.read(:all) |> IO.puts'`
```

Ok so now that you know this is going to work, we can write the actual script:

```bash
git checkout -b feature-new-branch \
  && git checkout master \
  && git branch \
  | grep -v '* master' \
  | grep 'feature-' \
  | tr -d '\n' \
  | elixir -e 'IO.read(:all) |> String.trim("\n") \
  |> fn args -> "git branch -D #{args}" end.() \
  |> to_charlist |> :os.cmd |> IO.puts'
```

So now you can start piping your heart out!

You might notice:

```elixir
IO.read(:all)
|> String.trim("\n")
|> fn args -> "git branch -d #{args}" end.()
```

There is an anonymous function that takes in the pipe output and executes itself (think IIFE in JS).

This is the easiest workaround to not making a variable! 🙏

Here is the output:

```shell
Switched to a new branch 'feature-new-branch'
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
Deleted branch feature-new-branch (was a4144dd).
```

I really do enjoy using ruby to do this as well, but you end up using a ton of semi-colons (`;`) and defining really small cryptic variables.
Otherwise your "_one liner_" becomes quites long.

I am sure `awk` and `sed` can continue to be used instead, but sometimes using elixir is more fun! 🎉

To be fair using `tr` and `xargs` this problem is solved in a much simpler fashion:

```bash
git checkout -b feature-new-branch \
  && git checkout master \
  && git branch \
  | grep -v '* master' \
  | grep 'feature-' \
  | tr -d '\n' \
  | xargs git branch -D
```

😂
