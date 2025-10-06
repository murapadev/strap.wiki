# STRAP — STRAP Trims, Rejoins And Parses

[![CI](https://github.com/murapadev/strap/workflows/CI/badge.svg)](https://github.com/murapadev/strap/actions)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![C](https://img.shields.io/badge/language-C-blue.svg)](<https://en.wikipedia.org/wiki/C_(programming_language)>)

A small, efficient C library providing missing utilities for safe and comfortable string manipulation and time helpers. Designed to be lightweight, portable, and easy to integrate into C projects.

## 🚀 Quick Start

```bash
# Clone and build
git clone https://github.com/murapadev/strap.git
cd strap
make

# Install (optional)
sudo make install
```

### Basic Usage

```c
#include <stdio.h>
#include "strap.h"

int main(void) {
    // Safe line reading
    char *line = afgets(stdin);
    if (line) {
        char *trimmed = strtrim(line);
        printf("Trimmed: '%s'\n", trimmed);
        free(line);
        free(trimmed);
    }

    // String joining
    const char *parts[] = {"Hello", "world", "from", "STRAP"};
    char *joined = strjoin(parts, 4, " ");
    printf("%s\n", joined);
    free(joined);

    return 0;
}
```

## 📚 Documentation

- [[Quick Start Guide]] - Get up and running in minutes
- [[API Reference]] - Detailed function documentation
- [[Examples]] - Code examples and use cases
- [[Cookbook]] - Practical recipes for logs, CSV wrangling, and templating
- [[Contributing]] - How to contribute to STRAP

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](https://github.com/murapadev/strap/blob/main/CONTRIBUTING.md) for guidelines.

## 🗺️ Roadmap

### v0.3 (Current) ✅

- [x] Extended locale-aware string helpers
- [x] Optional arena allocator for transient strings
- [x] Timezone-aware time utilities
- [x] Unified error reporting system

### v0.4 (Upcoming)

- [x] Additional performance optimizations
  - [x] SIMD-accelerated hot paths for `strtrim`/`strjoin`
  - [x] Streaming-friendly buffering for `afgets` and file utilities (`strap_line_buffer_read`)
- [x] Extended string manipulation utilities
  - [x] High-level split helpers with delimiter limits and predicates (`strsplit_limit`, `strsplit_predicate`)
  - [x] Case-insensitive comparison helpers (`strap_strcasecmp`, `strcaseeq`)
- [x] Cross-platform improvements
  - [x] Official Windows/MSVC build scripts and CI coverage
  - [x] Locale/timezone shims for BSD and musl targets
- [x] Enhanced documentation
  - [x] Cookbook-style guides that solve real-world text processing tasks
  - [x] API reference refresh with usage notes and complexity details

## 📄 License

MIT Licensed - see [LICENSE](https://github.com/murapadev/strap/blob/main/LICENSE) for details.

---

**STRAP** - Making C string and time operations safer and more convenient.
