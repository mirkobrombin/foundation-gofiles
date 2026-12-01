# gofiles

File operations for Foundation programs that behave as Go's `os` package does and word their
failures as Go's `*os.PathError` does, for programs that must report the same errors as the Go
programs they replace.

| Go | Here |
| --- | --- |
| `os.MkdirAll` | `MakeAll` |
| `os.MkdirTemp(dir, prefix)` | `MakeTemporaryDirectory` |
| `os.CreateTemp(dir, prefix)` | `CreateTemporary` |
| `os.WriteFile` | `WriteFileMode` |
| `(*os.File).Write` | `WriteAll` |
| `os.CreateTemp`, `Write`, `Sync`, `Close`, `Rename` | `WriteReplacing` |
| `os.ReadDir` names | `ReadNames`, `SortedNames` |
| `append(os.Environ(), entry)` | `EnvironmentWith` |
| `&os.PathError{...}` text | `PathFailure` |

`EnvironmentWithout` drops variables by name. Both environment helpers return the form
`linux.Program.Environment` takes.

## Use

```
dependency gofiles ^0.1.0 registry foundation
```

```foundation
import gofiles
import std.bytes

fn keep(directory String, content String) Result<void, String> {
    gofiles.MakeAll(directory, 448) else reason {
        return .Err(reason)
    }
    gofiles.WriteReplacing(directory, ".state-", directory + "/state", bytes.FromText(content))
}
```

## License

MIT OR Apache-2.0.
