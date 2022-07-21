# class Debug

This class represents the state of the emulator for in-depth debugging purposes. After each cycle, the emulator's debug object is replaced with a new instance to stay up-to-date. For performance reasons, all fields are memoized getters: this way, instead of fetching everything at every frame (which would be very expensive), we only pay for what we actually use.

> If we try to access a property while the emulator is in an erroneous state, the getter will warn us about it and return `null`.

## get cpu: object

- `clock`
- `clockTimer`
- `pc`
- `sp`
- `v`
- `i`
- `stack`
- `dt`
- `st`

## get disassembly: object

- `total`
- `at(address: number): Disassembly`
- `address_to_index(addres: number)`
- `index_to_address(addres: number)`

## get memory: object

- `ram`

## get input: boolean[]

## get clock: object
