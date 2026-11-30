## ADDED Requirements

### Requirement: Own Neovim when started alone
The front end SHALL start its own headless Neovim, with relay loaded, when it is started without an
address, and SHALL NOT look for a Neovim on a fixed port.

#### Scenario: Two windows
- **WHEN** `ops.exe` is started twice without an address
- **THEN** each window talks to its own Neovim and neither shows the other's state

#### Scenario: Quit
- **WHEN** a window started without an address closes
- **THEN** its Neovim ends too

### Requirement: Attach when given an address
The front end SHALL attach to the Neovim at the address given as its first argument or in
`NVIMOS_ADDR`, and SHALL show the connect screen when that address does not answer.

#### Scenario: Address given
- **WHEN** `ops.exe 127.0.0.1:7000` runs and a Neovim with relay listens there
- **THEN** the app shows that Neovim's repo and starts no Neovim of its own

### Requirement: Ops command attaches to its Neovim
`:Ops` SHALL start the front end on the Neovim it runs in, on the address that Neovim already serves
or else on a free port, never on a port shared by default with other Neovims.

#### Scenario: Two Neovims
- **WHEN** `:Ops` runs in two Neovims
- **THEN** two windows open, each attached to the Neovim it came from
