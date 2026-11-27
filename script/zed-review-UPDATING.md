# zed-review fork: updating and installing

This fork adds one CLI flag to Zed, `zed --branch-diff <BASE_REF> <PATH>`, and the `script/zed-review` launcher. It lives on branch `cli-branch-diff`.

## The fork's changes

- `crates/git_ui/src/branch_diff.rs`: `BranchDiff::deploy_for_cli`
- `crates/cli/src/{main.rs,cli.rs}`: the `--branch-diff` flag and the `branch_diff_base` request field
- `crates/zed/src/zed/open_listener.rs`: opens the branch diff after the workspace opens
- `crates/zed/src/zed.rs` and `windows_only_instance.rs`: `branch_diff_base: None` in existing request literals
- `script/zed-review`, `script/zed-review-test`, and this file
- `script/claude-skill/zed-review/SKILL.md`: the Claude Code skill that drives `zed-review`

## Rebase onto a new Zed release

```sh
cd ~/dev/personal/zed
git fetch upstream main
git rebase upstream/main          # conflicts, if any, are in the files above
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
cargo check -p zed                # non-test build: catches test-only APIs that tests and clippy miss
cargo test -p git_ui deploy_for_cli
cargo test -p cli branch_diff
cargo test -p zed branch_diff
script/zed-review-test
git push --force-with-lease origin cli-branch-diff
```

## Build and install

The fork builds on Zed's **Dev** channel (`crates/zed/RELEASE_CHANNEL` = `dev`). That gives it a separate app, "Zed Dev", with its own socket and window state, while it shares settings, keymaps and extensions with stock Zed.

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
CARGO_PROFILE_RELEASE_DEBUG=0 script/bundle-mac
rm -rf "/Applications/Zed Dev.app"
cp -R "target/release/bundle/osx/Zed Dev.app" /Applications/
ln -sf "/Applications/Zed Dev.app/Contents/MacOS/cli" ~/.local/bin/zed-dev
ln -sf "$PWD/script/zed-review" ~/.local/bin/zed-review
ln -sfn "$PWD/script/claude-skill/zed-review" ~/.claude-b/skills/zed-review   # personal Claude profile
```

Xcode 27 needs its Metal toolchain installed once: `xcodebuild -downloadComponent MetalToolchain`.

If disk is tight, `rm -rf target/debug/incremental` is safe: it's a rebuildable cache.
