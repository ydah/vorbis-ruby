<div align="center">

# vorbis-ruby

<p align="center">
  <a href="https://rubygems.org/gems/vorbis"><img src="https://img.shields.io/gem/v/vorbis?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/vorbis"><img src="https://img.shields.io/gem/dt/vorbis?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="https://rubygems.org/gems/vorbis"><img src="https://img.shields.io/badge/Ruby-3.1%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.1.0"></a>
  <a href="https://github.com/ydah/vorbis-ruby/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/vorbis-ruby/main.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/vorbis-ruby/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/vorbis-ruby/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://github.com/ydah/vorbis-ruby/actions/workflows/zizmor.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/vorbis-ruby/zizmor.yml?style=flat-square&amp;branch=main&amp;label=zizmor" alt="zizmor status"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/vorbis-ruby/issues"><img src="https://img.shields.io/github/issues/ydah/vorbis-ruby?style=flat-square&amp;label=issues" alt="Open issues"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> · <a href="#usage">Usage</a> · <a href="#license">License</a>
</p>

</div>

Ruby FFI bindings for libvorbis and libvorbisenc. Provides Vorbis audio codec encoding functionality.

## Installation

### System Requirements

libvorbis and libvorbisenc must be installed on your system.

macOS:

```bash
brew install libvorbis
```

Debian / Ubuntu:

```bash
sudo apt-get install libvorbis-dev
```

Fedora / RHEL:

```bash
sudo dnf install libvorbis-devel
```

### Gem Installation

Add to your Gemfile:

```ruby
gem "vorbis-ruby"
```

Or install directly:

```bash
gem install vorbis-ruby
```

## Usage

```ruby
require "vorbis"

File.open("output.ogg", "wb") do |f|
  encoder = Vorbis::Encoder.new(
    channels: 2,
    rate: 44100,
    quality: 0.4,
    comments: { "ARTIST" => "Test", "TITLE" => "Hello" }
  )

  encoder.write_headers { |data| f.write(data) }

  # PCM data as per-channel float arrays (-1.0 to 1.0)
  samples = [Array.new(1024, 0.0), Array.new(1024, 0.0)]
  encoder.encode(samples) { |data| f.write(data) }

  encoder.finish { |data| f.write(data) }
  encoder.close
end
```

## API Reference

### `Vorbis::Encoder`

High-level encoder that manages all Vorbis resources internally.

- `initialize(channels:, rate:, quality: 0.4, comments: {})` — Create encoder with VBR quality (-0.1 to 1.0)
- `write_headers { |data| }` — Yield OGG header pages
- `encode(samples) { |data| }` — Encode PCM samples (array of per-channel float arrays) and yield OGG pages
- `finish { |data| }` — Signal end-of-stream and yield remaining OGG pages
- `close` — Release all resources

### `Vorbis::Info`

Low-level wrapper for `vorbis_info`.

- `encode_init_vbr(channels:, rate:, quality:)` — Set up VBR encoding
- `encode_init(channels:, rate:, nominal_bitrate:, max_bitrate: -1, min_bitrate: -1)` — Set up CBR/ABR encoding
- `channels`, `rate`, `bitrate_nominal` — Accessors
- `clear` — Release resources

### `Vorbis::Comment`

Low-level wrapper for `vorbis_comment`.

- `add_tag(tag, value)` — Add a comment tag
- `query(tag, index = 0)` — Query a tag value
- `query_count(tag)` — Count tags with a given name
- `vendor` — Get the vendor string
- `clear` — Release resources

### `Vorbis::DspState`

Low-level wrapper for `vorbis_dsp_state`.

- `headerout(comment)` — Generate 3 header packets
- `analysis_buffer(samples)` — Get per-channel write buffers
- `wrote(samples)` — Notify samples written (0 for EOS)
- `clear` — Release resources

### `Vorbis::Block`

Low-level wrapper for `vorbis_block`.

- `blockout` — Extract a block from DSP state
- `analysis_and_addblock` — Analyze block and add to bitrate management
- `flush_packet` — Flush a packet from bitrate management
- `clear` — Release resources

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).
