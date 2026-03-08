### Hi, I'm Robin

Developer from Switzerland. I build things that make coding with AI better.

#### What I'm working on

**[Benoît](https://github.com/SanTiepi/benoit)** — A programming language that transpiles to JavaScript, designed for the AI era.
- Inline test assertions as first-class syntax
- Pattern matching, pipe operator, async/await
- 68% fewer tokens than equivalent JavaScript
- ~500 lines, zero dependencies, MIT licensed

```
fibonacci n ->
  match n ->
    | 0 => 0
    | 1 => 1
    | _ => fibonacci(n-1) + fibonacci(n-2)

fibonacci(0) == 0
fibonacci(10) == 55
```

Named after my brother Benoît, who loved science.

`npm install benoit`

---

*"The right amount of complexity is the minimum needed for the current task."*
