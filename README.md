# Zed Jest Debugging Issue

I'm having an issue when setting breakpoints in jest tests.
It prints "Debugger attached." and then nothing happens.

### Steps

- `git clone git@github.com:icholy/zed-jest-debugger-repro.git`
- `cd zed-jest-debugger-repro`
- `nvm use 24`
- `npm ci`
- Open Zed
- Set a breakpoing in example.spec.ts on line 2
- Run 'Run Example Test' debug config.

Note: if I remove the breakpoint, it works as expected.

### Demo

![](./JestZedBug.gif)
