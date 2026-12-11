# Contributor guidance

Run `cargo test --locked --workspace`. Use ordinary temporary image fixtures for archive and staging checks. Keep source image parsing in the unprivileged app and keep staged contents private. Raw device, privilege and installer checks require an explicitly chosen disposable environment.
