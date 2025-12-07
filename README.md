# ra8875-async

> A small `no-std` Rust async driver crate for RA8875 displays (work-in-progress).

## Overview

This repository provides an async-friendly Rust library to interact with RA8875 display controllers. It focuses on non-blocking APIs suitable for use with async executors on embedded or desktop targets.

It also implements the `embedded_graphics::draw_target::DrawTarget` and `embedded_graaphics::geometry::OriginDeimensions` traits. However, as these traits are not async it implements them blocking mode. As such, using these traits is quite slow.

**Status**: Early development — API and functionality may change.

## Features

- Async-friendly interfaces for display operations
- Basic drawing primitives and text rendering helpers
- Minimal, no_std compatible core where applicable (see crate docs)




## Usage

Add this crate to your `Cargo.toml` (replace with the published crate name or local path as appropriate):

```toml
[dependencies]
ra8875_async = { path = "." }
```

## Acknowledgements

Based on the code in https://github.com/ReeceStevens/ra8875 which in turn was
adapted from Adafruit's open-source driver for their RA8875 line of TFT displays.

