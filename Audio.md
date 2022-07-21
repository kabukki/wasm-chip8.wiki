# class Audio

Interface to the emulator audio.

## start(): void

Enables sound output.

## stop(): void

Disables sound output.

## play(): void

Plays oscillator.

## pause(): void

Stops oscillator.

## analyze(): void

Manually update analyzer data.

## data: object

Contains analyzer data:
- `timeDomain`: time domain data from [getByteTimeDomainData](https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode/getByteTimeDomainData)
- `frequency`: frequency data from [getByteFrequencyData](https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode/getByteFrequencyData)

## get sampleRate: number

The audio context's sample rate.

## get type: [OscillatorType](https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode/type)

The oscillator's type.

## set type: [OscillatorType](https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode/type)

Sets the oscillator's type.

## set volume: number

Sets the output volume, between 0 and 1.

## set frequency: number

Sets the oscillator frequency in hertz.

