<div align="center">
  <img src="./imgs/image.png" alt="rakoon" width="300">
</div>

- - - 

Transaction fuzzer for the Ethereum protocol with per-transaction custom mutators, a live terminal UI, and interactive runtime controls. Huge thanks to [Marius van der Wijden](https://github.com/MariusVanDerWijden) for building [tx-fuzz](https://github.com/MariusVanDerWijden/tx-fuzz), which I used as reference in many parts of this project, as well as to the [alloy team](https://github.com/alloy-rs), as I leveraged heavily on them to build this.

## Usage

It is as simple as doing

```shell
./rakoon
```

to open the terminal UI. If the binary is not built yet, run:

```shell
make build
```

to compile it.

### Commands

The following commands are available in the terminal interface:

#### Set Configuration
- `set global rpc <URL>` - Set the global RPC URL
- `set global sk <private_key>` - Set the global private key
- `set global seed <number>` - Set the global seed

- `set <runner> rpc <URL>` - Set RPC URL for a specific runner
- `set <runner> sk <private_key>` - Set private key for a specific runner
- `set <runner> seed <number>` - Set seed for a specific runner

Where `<runner>` can be one of `al`, `blob`, `eip1559`, `eip7702`, `legacy`, `random`

#### Reset Configuration
- `reset global all` - Reset all global configuration
- `reset global rpc` - Reset global RPC URL
- `reset global sk` - Reset global private key
- `reset global seed` - Reset global seed

- `reset <runner> all` - Reset all configuration for a specific runner
- `reset <runner> rpc` - Reset RPC URL for a specific runner
- `reset <runner> sk` - Reset private key for a specific runner
- `reset <runner> seed` - Reset seed for a specific runner

#### Runner Control
- `start` - Start all runners
- `start <runner>` - Start a specific runner
- `stop` - Stop all runners
- `stop <runner>` - Stop a specific runner

#### Other Commands
- `exit` - Exit the application

## Reported issues

- Crash in Anvil: [foundry-rs/foundry#10444](https://github.com/foundry-rs/foundry/issues/10444)
