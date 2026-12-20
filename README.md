# prloom-demo

A safe sandbox for trying out [Prloom](https://github.com/LWWZH/prloom)
without risking a real repository. The open pull requests in this repo are
broken on purpose:

| PR | What's wrong | What a worker should do |
|---|---|---|
| (failing CI) | `multiply()` returns `a + b` | Fix `multiply()` to return `a * b` |
| (conflicting) | `greet()` changed on both the branch and `main` | Resolve the conflict, keeping the branch's customizable greeting |
| (clean) | Nothing — just awaiting review | Nothing; Prloom should leave it alone |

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
| `demo/failing-ci` | _recorded after creation_ |
| `demo/conflicting-greet` | _recorded after creation_ |
| `demo/add-subtract` | _recorded after creation_ |

```bash
git push origin <sha>:refs/heads/demo/failing-ci
git push origin <sha>:refs/heads/demo/conflicting-greet
git push origin <sha>:refs/heads/demo/add-subtract
```
