### Fixed

- A Kiro CLI custom agent on the V2 engine, the default of `kiro-cli acp`, can change its model again.
  Before, each turn on a model other than the session's first model stopped with
  `Method not found: session/set_config_option`.
