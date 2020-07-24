## This only covers modules distributed inside the `Modules.zip` on the release page and does not cover translations.

***

# Chaos
| Config Option | Value Type | Default Value | Description |
|:------------------------:|:----------:|:-------------:|:------------------------------------------:|
| `cooldown` | int | 50 | Cooldown for the Chaos command in seconds. |
| `cost` | int | 50 | Energy [AP] cost for the Chaos command. |
| `level` | int | 2 | Minimum level required for the Chaos command. |
| `broadcast_message` | string | `warning . chaosinsurgency detected in the surface` | CASSIE announcement to play when the command is used. |

# Generator/Gen
| Config Option | Value Type | Default Value | Description |
|:------------------------:|:----------:|:-------------:|:------------------------------------------:|
| `cooldown` | int | 60 | Cooldown for the Gen command in seconds. |
| `cost` | int | 50 | Energy [AP] cost for the Gen command. |
| `cost_blackout` | int | 50 | Additional energy [AP] cost for the Gen 5 and 6 commands. |
| `level` | int | 2 | Minimum level required for the Gen command. |
| `level_blackout` | int | 2 | Sets the minimum level for the generator 5 and 6 command, as it causes a blackout. |
| `blackout_penalty` | int | 60 | For how long there will be a time penalty (in seconds) after using gen 5 or gen 6. |

# Info
| Config Option | Value Type | Default Value | Description |
|:------------------------:|:----------:|:-------------:|:------------------------------------------:|
| `alive_level` | int | 60 | Minimum level required to see how many SCPs are alive. |
| `decont_level` | int | 60 | Minimum level required to see the time until LCZ Decontamination. |
| `escaped_level` | int | 60 | Minimum level required to view how many ClassD/Scientists have escaped. |
| `rsc_cdp_level` | int | 60 | Minimum level required to view the amount of alive ClassD/Scientists. |
| `mtf_chi_level` | int | 60 | Minimum level required to view the amount of alive MTF/Chaos. |
| `gen_level` | int | 60 | Minimum level required to view the status of generators. |
| `mtf_est_level` | int | 60 | Minimum level required to view the estimated time until MTF spawns. |
| `mtf_op` | bool | true | Gives a much more accurate estimated time for when MTF will spawn when enabled. |
| `long_time` | bool | true | Parses all time into seconds when enabled. |
| `color` | string | `red` | Color that the stylizer will use. |

# MTF
| Config Option | Value Type | Default Value | Description |
|:------------------------:|:----------:|:-------------:|:------------------------------------------:|
| `cooldown` | int | 60 | Cooldown for the MTF command in seconds. |
| `level` | int | 2 | Minimum level required for the MTF command. |
| `cost` | int | 70 | Energy [AP] cost for the MTF command. |
| `max_scp` | int | 5 | Maximum amount of alive SCPs that can be stated in the announcement. |

# SCP
| Config Option | Value Type | Default Value | Description |
|:------------------------:|:----------:|:-------------:|:------------------------------------------:|
| `cooldown` | int | 30 | Cooldown for the SCP command in seconds. |
| `level` | int | 1 | Minimum level required for the SCP command. |
| `cost` | int | 40 | Energy [AP] cost for the SCP command. |
| `max_scp` | int | 5 | Maximum amount of alive SCPs that can be stated in the announcement. |

# Tesla
| Config Option | Value Type | Default Value | Description |
|:------------------------:|:----------:|:-------------:|:------------------------------------------:|
| `cost` | int | 40 | Energy [AP] cost for the Tesla command. |
| `level` | int | 1 | Minimum level required for the Tesla command. |
| `tesla_remaining` | int | 5 | Remaining seconds to start the countdown for SCP-079 about when the teslas will be re-enabled. |