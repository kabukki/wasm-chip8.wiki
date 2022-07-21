# class Chip8

Interface to the underlying WebAssembly emulator.

## static new(rom: [Uint8Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array)): [Chip8](#class-chip8)

This static method returns an emulator instance with the provided ROM loaded into memory, ready to be used. It also handles the necessary WebAssembly initialization and setup, which is why this method is asynchronous and should be used instead of the regular constructor.

## static VIDEO_WIDTH: number

The display width in pixels (64).

## static VIDEO_HEIGHT: number

The display height in pixels (32).

## canvas: [HTMLCanvasElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement)

The canvas the emulator paints to.

## error: [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)

The current error, if any. It is usually caused by a panic during execution.

## logs: [Logs](https://github.com/kabukki/wasm-chip8/wiki/Logs#class-logs)

Emulator logs, produced through Rust's [log](https://crates.io/crates/log) facade.

## memory: [WebAssembly.Memory](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WebAssembly/Memory)

Current WebAssembly instance memory.

## debug: [Debug](https://github.com/kabukki/wasm-chip8/wiki/Debug#class-debug)

Debug info containing the emulator state, to inspect its inner workings.

## audio: [Audio](https://github.com/kabukki/wasm-chip8/wiki/Audio#class-audio)

Module responsible for producing and analyzing audio through the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API).

## start(): void

Start or resume emulator execution.

## stop(error?: [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)): void

Stops emulator execution.

## cycleUntil(duration: string): void

Runs a certain amount of clock cycles depending on the duration that is passed:
- `tick`: runs 1 clock cycle (~1/500s)
- `cpu`: runs 1 CPU cycles (~1/500s)
- `timer`: runs 1 timer cycle (~1/60s)

## input(key: [Button](#enum-button), state: boolean): void

Updates the input state with the provided key status.

## status: [Status](#enum-status)

Current emulator status.

## performance: [Statistics](https://github.com/robertcorponoi/game-stats/blob/master/src/interfaces/Statistics.ts)

Measures of browser frame performance.

# enum Button

A keypad button

# enum Status

Represents execution status:
- `IDLE`: emulator is paused
- `RUNNING`: emulator is running
- `ERROR`: emulator encountered an error
