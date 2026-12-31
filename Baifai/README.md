# BAIFAI

BAIFAI ("By AI, For AI") is a statically typed, pure functional programming language designed for AI agents to write. Functions can carry contracts and termination measures, effects are tracked, and the strict build refuses a module when it cannot prove that its functions terminate, cannot trap and keep their contracts. The compiler is written in BAIFAI. The language is experimental and open source (MIT).

## Run the example

```sh
baifai build-total examples/hello_world.bfc hello_world.bf
baifai run hello_world.bf --allow-io
```

## References

- [Website](https://baifai.dev/)
- [Language guide](https://baifai.dev/docs/guide/)
- [Source code](https://github.com/tommac/baifai)
- [Code library](https://github.com/tommac/baifai-library)
