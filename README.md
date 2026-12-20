# prloom-demo

A safe sandbox for trying out [Prloom](https://github.com/LWWZH/prloom)
without risking a real repository. The open pull requests in this repo are
broken on purpose:

| PR | What's wrong | What a worker should do |
|---|---|---|
| #1 (failing CI) | `multiply()` returns `a + b` | Fix `multiply()` to return `a * b` |
| #3 (conflicting) | `greet()` changed on both the branch and `main` | Resolve the conflict, keeping the branch's customizable greeting |
| #2 (clean) | Nothing — just awaiting review | Nothing; Prloom should leave it alone |

## Try it

```bash
git clone https://github.com/LWWZH/prloom-demo.git
cd prloom-demo
prloom            # press r on a PR to manually dispatch a worker
```

Prloom pushes fixes only to each PR's own head branch in this sandbox,
so experimenting here is safe. Auto-resolve is off by default.

## Resetting the demo (owner)

Close the demo PRs, then re-create their branches from the recorded
head SHAs and open fresh PRs:

| Branch | Head SHA |
|---|---|
| `demo/failing-ci` | `c74e6942d26c6c0c773fa17b92cd9a1dbdf62924` |
| `demo/conflicting-greet` | `81b7d3316a143b80cbaca240db9cec7a1aac9b80` |
| `demo/add-subtract` | `47204c89af6c3b00e67f7233ad8e6d69d67c32a8` |

```bash
git push origin <sha>:refs/heads/demo/failing-ci
git push origin <sha>:refs/heads/demo/conflicting-greet
git push origin <sha>:refs/heads/demo/add-subtract
```
