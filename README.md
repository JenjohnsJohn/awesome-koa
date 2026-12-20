# awesome-koa

Koa resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [koajs.com](https://koajs.com/)
- [koajs/router](https://github.com/koajs/router)
- [koajs/bodyparser](https://github.com/koajs/bodyparser)
- [ladjs/supertest](https://github.com/ladjs/supertest)

## Practical comparison

Record middleware entry and exit around an asynchronous error. Verify one error response and one completion log.

Compare a top-level error boundary with per-route try blocks.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
