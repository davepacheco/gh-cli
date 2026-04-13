# Building gh on illumos

## Quick start

```
gmake install prefix=$HOME/install
```

Note: use `gmake` (GNU make), not `make`. The system `make` on illumos does not
understand the GNU make syntax used in this project's Makefile and will fail
immediately with a parse error.

## Background: the survey package patch

This repo includes a local patch to the archived
[`github.com/AlecAivazis/survey/v2`](https://github.com/AlecAivazis/survey)
package to fix a build failure on illumos. The upstream package is read-only
and will not receive fixes.

### What fails without the patch

```
# github.com/AlecAivazis/survey/v2/terminal
terminal/runereader_posix.go: undefined: syscall.SYS_IOCTL
terminal/runereader_posix.go: undefined: ioctlReadTermios
terminal/runereader_posix.go: undefined: ioctlWriteTermios
```

### Why it fails

The survey package's `terminal/runereader_posix.go` (build tag `!windows`)
manipulates terminal settings by calling
`syscall.Syscall6(syscall.SYS_IOCTL, ...)` directly. Two things go wrong on
illumos:

1. **`syscall.SYS_IOCTL` is not defined.** On Linux and BSD, ioctl is a normal
   syscall with a number. On illumos (Solaris), ioctl goes through libc via a
   different mechanism (`sysvicall6`), so the Go `syscall` package does not
   export `SYS_IOCTL`. The illumos `zsysnum_solaris_amd64.go` only defines
   `SYS_EXECVE` and `SYS_FCNTL`.

2. **No platform constants file.** The package uses per-platform files
   (`runereader_bsd.go`, `runereader_linux.go`, etc.) to supply
   `ioctlReadTermios` and `ioctlWriteTermios` constants. There is no
   `runereader_solaris.go` or `runereader_illumos.go`.

### The fix

The patched copy lives in `vendor-patches/survey-v2/` and is wired into the
build via a `replace` directive at the top of `go.mod`:

```
replace github.com/AlecAivazis/survey/v2 => ./vendor-patches/survey-v2
```

Two files were changed relative to the upstream module:

**`terminal/runereader_posix.go`** — added `!solaris` to the build constraint
(in Go, `GOOS=illumos` satisfies the `solaris` constraint):

```diff
-//go:build !windows
-// +build !windows
+//go:build !windows && !solaris
+// +build !windows,!solaris
```

**`terminal/runereader_solaris.go`** — new file (build tag `solaris`, covers
illumos) with a full reimplementation of `SetTermMode`, `RestoreTermMode`, and
`ReadRune` that uses `golang.org/x/sys/unix.IoctlGetTermios` /
`IoctlSetTermios` instead of `syscall.Syscall6`. This is the same approach used
by `golang.org/x/term` for Solaris/illumos. The relevant constants on illumos
are `unix.TCGETS` / `unix.TCSETS` (0x540d / 0x540e).

`golang.org/x/sys` was also added to the `require` block in
`vendor-patches/survey-v2/go.mod`. Because the main `go.mod` already requires
`golang.org/x/sys v0.42.0` (as an indirect dependency), Go's minimum version
selection uses that version and no `go.sum` changes are needed.

### If you need to update the patch

The patch directory is a plain copy of the upstream module with the two file
changes above applied. To regenerate it from scratch:

```sh
cp -r "$(go env GOPATH)/pkg/mod/github.com/\!alec\!aivazis/survey/v2@v2.3.7/." \
      vendor-patches/survey-v2/
chmod -R u+w vendor-patches/survey-v2/
# re-apply the two edits described above
```
