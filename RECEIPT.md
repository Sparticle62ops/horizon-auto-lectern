# RECEIPT: how `auto_lectern-1.0.0.hmod` was built

**Package:** `auto_lectern-1.0.0.hmod`, 50,809 bytes,
SHA-256 `642aefe30cc794b6d3ceeef6991d1a894a7b4872fce44f8a75e8e0186b46f48d`, unsigned,
pinned to Horizon `f00125f61f794aaa3d4e950d301f353b35b6ee3d`, mixins `e59da9094f0c2fdda6c627fe9eff22dec6a906f0`,
mod API 0.2, game 26.3.

**Source revision:** `main` at `fe9fe5e137cad10aa6d129f9e45430d0d3c20912` (the obsolete `[[native.module]]` injection table removed and a
real description written; every `src/` file unchanged). Every file the package carries is
byte-identical to this tree, verified after the build.

**Toolchain:** rustc/cargo 1.99.1 (58cf8f9c3 2026-10-13), the SDK's pinned toolchain; the SDK staged
into `.horizon/sdk/api` at the pinned revision.

**Commands and result**

```text
cargo build -j 1   # BUILD_EXIT=0
cargo test  -j 1   # TEST_EXIT=0, 39 passed; 0 failed
```

Tests green on the packaged tree:

```text
tests::breaking_uses_item_sync
tests::cheapest_enchant_price
tests::commands_add_all_tradeable_and_clear
tests::commands_add_with_enchantment
tests::commands_auto_trade_modes
tests::commands_execute_command_error_paths
tests::commands_remove_and_list
tests::commands_start_stop_and_registration
tests::commands_toggles
tests::commands_unknown_bare_autolec
tests::config_bad_line_skipped
tests::config_round_trip
tests::goal_level_met_including_upstream_quirk
tests::goal_met_finds_index
tests::goal_price_met
tests::identifier_parse
tests::interact_vil_sets_rotation_and_trades
tests::mixin_check_trades_matches_goal_and_logs
tests::mixin_client_command_intercept
tests::mixin_find_cheapest_trade_picks_available_offer
tests::mixin_game_renderer_and_client_stop
tests::mixin_interaction_manager_hooks
tests::mixin_item_pickup_signal
tests::mixin_open_close_screen_tracks_merchant_sync_id
tests::mixin_send_redirect_spoofs_rotation
tests::mixin_trade_pipeline_locks_and_signals
tests::mixin_villager_prev_profession_and_librarian_switch
tests::most_expensive_enchant_price
tests::preserve_tool_stops_when_no_replacement
tests::stopping_sends_abort_and_restores_input
tests::tick_starting_not_looking_at_lectern
tests::tick_starting_to_breaking_to_placing
tests::tick_starting_without_level_goes_stopping
tests::tick_stopped_noop_and_no_player_stops
tests::waiting_prof_block_replaced_transitions
tests::waiting_prof_signal_flows_to_interact_vil
tests::waiting_trade_keep_message_has_remove_click_event
tests::waiting_trade_ok_completes_and_splices_goal
tests::waiting_trade_without_ok_goes_breaking
```

**Contents of the package** (SHA-256 of every file inside the archive):

| file | bytes | sha256 |
| --- | --- | --- |
| `Cargo.lock` | 8832 | `556a02aaadde90c534634749dcfaea94a03922c8e6120b9b72f779723caecac6` |
| `Cargo.toml` | 181 | `ee3f4a305ea7c4c41a850b23e62eda7d2d13db1dc4cce51d59d0e7850a7337f7` |
| `LICENSE` | 20858 | `eebb207588a50ba37892520595991184f225fee7813593d56349550aa4f6baef` |
| `README.md` | 2026 | `014e6a54e554aa5b8bf3b5a37f9b0b0e94e847e935dc2376874713b33bcaf46b` |
| `horizon-mod.toml` | 650 | `c70c7b76f00647f824aaf8ddbb5e6972c8ffb7c405dc879078c15d398e14a8a1` |
| `src/auto_lectern.rs` | 34084 | `8dcee1f78c81187501c52188b4b12c0e2e1182864675ddd7fdf2980968b8ccf6` |
| `src/commands_seam.rs` | 40248 | `dffe7678dd22809a1a49d422ce6c7d13c43003a6ed52c71f99b6cfb9cb58ce1a` |
| `src/dummy_input.rs` | 615 | `b849c05e2b43ec15aa58ca9289e914dedb1b48236732eede146758e9cde6983f` |
| `src/goal.rs` | 1522 | `cfb3bf47b46a8cbaf5d959d0dc46a5f38cfe872776af86d47ee52e97be4de38c` |
| `src/interfaces.rs` | 471 | `cedbe8a9b55e31f123dffb954fce79c15c390307966ab52771ddc20bb3532b8d` |
| `src/lib.rs` | 5999 | `9607c914b6cad0dfabd449f075fc65fb42bba1d2c233c2db8a0deb8ef7c382fc` |
| `src/mixins.rs` | 22681 | `17bda8936c377fab5a8542197a033e157eb466e1584b867e555abe9462f8f286` |
| `src/seams.rs` | 20222 | `22e20bfc106f0f7f66822f634ed9d5b49a15d2ccf75f5814b57de92ab71073f9` |
| `src/state.rs` | 422 | `20454a8ad3c3d8bc5ba94260a89620d47ed15413e293ea56dea480836f7711a0` |
| `src/tests.rs` | 54297 | `ef1ebbfbe51dd6b46768c049f149eceac5239eb613685aa88c2637b6dcf451fc` |
