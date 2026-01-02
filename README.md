# env

**The Physics Engine of Your Distributed Universe**

This crate provides the `Env` trait — an abstraction over time, filesystem, and randomness that enables deterministic simulation testing.

## Why This Exists

Consider this code:

```rust
fn save_important_data(data: &[u8]) -> io::Result<()> {
    let mut f = File::create("data.txt")?;
    f.write_all(data)?;
    Ok(())
}
```

**Question:** After this function returns, is `data` durable?

**Answer:** No. The data is in the OS buffer cache. A power failure could lose it.

Now consider:

```rust
fn save_important_data(data: &[u8]) -> io::Result<()> {
    let mut f = File::create("data.txt")?;
    f.write_all(data)?;
    f.sync_all()?;  // <-- Added this
    Ok(())
}
```

**Question:** Now is it durable?

**Answer:** Still no. The file exists, but the *directory entry* might not be durable.

```rust
fn save_important_data(data: &[u8]) -> io::Result<()> {
    let tmp = "data.txt.tmp";
    let mut f = File::create(tmp)?;
    f.write_all(data)?;
    f.sync_all()?;
    std::fs::rename(tmp, "data.txt")?;
    File::open(".")?.sync_all()?;  // <-- Sync the directory
    Ok(())
}
```

**This** is the correct pattern for atomic durable writes.

The `Env` trait forces you to think about these semantics by modeling them explicitly in simulation.

---

## The Trait

```rust
pub trait Env: Clone + Send + Sync + 'static {
    type File: File;
    type Dir: Dir;
    
    // === Time ===
    fn now_micros(&self) -> u64;
    fn sleep(&self, micros: u64);
    
    // === Filesystem ===
    fn open(&self, path: &Path, opts: OpenOptions) -> Result<Self::File>;
    fn mkdir(&self, path: &Path) -> Result<()>;
    fn remove(&self, path: &Path) -> Result<()>;
    fn rename(&self, from: &Path, to: &Path) -> Result<()>;
    fn exists(&self, path: &Path) -> bool;
    fn read_dir(&self, path: &Path) -> Result<Self::Dir>;
    fn atomic_write(&self, path: &Path, data: &[u8]) -> Result<()>;
    
    // === Randomness ===
    fn random(&self) -> u64;
}

pub trait File: Send + Sync {
    fn read(&self, buf: &mut [u8]) -> Result<usize>;
    fn read_at(&self, buf: &mut [u8], offset: u64) -> Result<usize>;
    fn write(&self, buf: &[u8]) -> Result<usize>;
    fn write_at(&self, buf: &[u8], offset: u64) -> Result<usize>;
    fn sync(&self) -> Result<()>;
    fn datasync(&self) -> Result<()>;
    fn len(&self) -> Result<u64>;
    fn set_len(&self, len: u64) -> Result<()>;
    fn seek(&self, pos: SeekFrom) -> Result<u64>;
}
```

---

## Two Implementations

### `RealEnv` — Production

Thin wrapper over `std::fs`. Used in production.

**Key implementation details:**

1. **Use `pread`/`pwrite`** (`read_at`/`write_at`) — These are thread-safe and don't use a shared file cursor.

2. **No Mutex on File** — Multiple threads can read simultaneously using positional I/O.

3. **`atomic_write` must sync directory** — After rename, sync the parent directory.

### `SimEnv` — Simulation

In-memory filesystem with explicit durability modeling.

**Key implementation details:**

1. **Two-tier storage model:**
   - `unstable`: Data written but not synced (lost on crash)
   - `stable`: Data that has been synced (survives crash)

2. **Deterministic randomness:**
   - All "random" decisions come from seeded PRNG
   - Same seed = same execution = reproducible bugs

3. **Torn write simulation:**
   - On crash, partially-written sectors may contain garbage
   - Forces consumers (WAL, LSM) to actually check CRCs

---

## The Durability Model

### What `write()` Means

```
┌─────────────┐    write()    ┌─────────────┐    (background)   ┌─────────────┐
│ Application │ ──────────────▶│  OS Buffer  │ ─────────────────▶│    Disk     │
│   Memory    │               │   Cache     │                   │  Platters   │
└─────────────┘               └─────────────┘                   └─────────────┘
                                    │
                                    │  sync()
                                    ▼
                              ┌─────────────┐
                              │    Disk     │
                              │  Platters   │
                              └─────────────┘
```

- **After `write()`:** Data is in OS buffer. Power loss = data lost.
- **After `sync()`:** Data is on disk platters. Power loss = data survives.

### The Simulation Model

```rust
struct SimFileData {
    stable: Vec<u8>,    // Survives crash
    unstable: Vec<u8>,  // Lost on crash
}

impl SimFileData {
    fn write(&mut self, offset: usize, data: &[u8]) {
        // Data goes to unstable only
        self.unstable[offset..].copy_from_slice(data);
    }
    
    fn sync(&mut self) {
        // Unstable becomes stable
        self.stable = self.unstable.clone();
    }
    
    fn crash(&mut self, rng: &mut Rng, config: &SimConfig) {
        // Option 1: Clean cut (nothing from unstable survives)
        // Option 2: Torn write (partial sector survives, corrupted)
        
        if rng.gen() < config.torn_write_prob {
            // Simulate torn write: some garbage persists
            let tear_point = rng.gen_range(0..self.unstable.len());
            // ... complex logic to simulate partial sector writes
        }
        
        self.unstable.clear();
    }
}
```

---

## Torn Write Simulation

### What is a Torn Write?

Disks write in **sectors** (512 bytes or 4KB). A crash during a write can result in:

1. **Nothing written** — Write didn't start
2. **Partial sector** — Sector contains mix of old and new data (possibly garbage)
3. **Full sector, next sector not started** — Clean boundary

### Why It Matters

If your WAL doesn't check CRCs, it might read a torn write as valid data:

```
Before crash: [CRC: AAAA][Len: 0010][Data: HelloWorld]
After crash:  [CRC: AAAA][Len: 0010][Data: Hello\x00\xFF\x3B\x9C\x00]
                                           ↑ Torn write garbage
```

The CRC (`AAAA`) was computed for `HelloWorld`, but the data is now `Hello` + garbage. A proper WAL must detect this.

### SimConfig

```rust
pub struct SimConfig {
    /// Probability of torn write on crash (0.0 = clean, 1.0 = always torn)
    pub torn_write_prob: f64,
    
    /// Fill torn regions with random garbage (vs zeros)
    pub torn_write_garbage: bool,
    
    /// Probability that write() returns an error
    pub write_error_prob: f64,
    
    /// Probability that sync() returns an error
    pub sync_error_prob: f64,
    
    /// If true, sync() is a no-op (disk lies about durability)
    pub sync_noop: bool,
}
```

---

## Implementation Requirements

### `RealEnv`

| Function | Implementation Notes |
|----------|---------------------|
| `read_at` | Use `std::os::unix::fs::FileExt::read_at`. Thread-safe, no mutex needed. |
| `write_at` | Use `std::os::unix::fs::FileExt::write_at`. Thread-safe. |
| `sync` | Call `std::fs::File::sync_all`. This syncs both data and metadata. |
| `datasync` | Call `std::fs::File::sync_data`. Syncs data only (faster). |
| `atomic_write` | Write to temp file, sync, rename, sync parent directory. |

**Warning:** Do NOT use a `Mutex<File>`. This serializes all I/O and prevents concurrent reads.

**Warning:** The `read()` and `write()` methods (cursor-based) have race conditions in multi-threaded contexts. Document this and prefer `read_at`/`write_at`.

### `SimEnv`

| Function | Implementation Notes |
|----------|---------------------|
| `write_at` | Write to `unstable` buffer only. |
| `sync` | Copy `unstable` to `stable`. If `sync_noop`, do nothing. |
| `crash` | Clear `unstable`. Optionally simulate torn write first. |
| `random` | Return `rng.gen()`. PRNG must be seeded for determinism. |
| `now_micros` | Return virtual clock. Only advances via `sleep()` or external control. |

---

## Exam Questions

These tests define what "correct" means. Your implementation must pass all of them.

### Exam 1: Write Visibility

```rust
#[test]
fn write_is_visible_before_sync() {
    let env = SimEnv::new(42);
    let path = Path::new("/test.txt");
    
    let file = env.open(path, OpenOptions::write()).unwrap();
    file.write_at(b"hello", 0).unwrap();
    // No sync!
    
    let mut buf = [0u8; 5];
    file.read_at(&mut buf, 0).unwrap();
    
    // Write should be visible to reads (it's in the buffer)
    assert_eq!(&buf, b"hello");
}
```

### Exam 2: Crash Loses Unsynced Data

```rust
#[test]
fn crash_loses_unsynced_data() {
    let env = SimEnv::new(42);
    let path = Path::new("/test.txt");
    
    // Write without sync
    let file = env.open(path, OpenOptions::write()).unwrap();
    file.write_at(b"hello", 0).unwrap();
    drop(file);
    
    // Crash!
    env.crash();
    
    // File should be empty (or not exist)
    let file = env.open(path, OpenOptions::read());
    match file {
        Ok(f) => assert_eq!(f.len().unwrap(), 0),
        Err(_) => {} // File doesn't exist is also acceptable
    }
}
```

### Exam 3: Sync Makes Data Durable

```rust
#[test]
fn sync_makes_data_durable() {
    let env = SimEnv::new(42);
    let path = Path::new("/test.txt");
    
    // Write AND sync
    let file = env.open(path, OpenOptions::write()).unwrap();
    file.write_at(b"hello", 0).unwrap();
    file.sync().unwrap();
    drop(file);
    
    // Crash!
    env.crash();
    
    // Data should survive
    let file = env.open(path, OpenOptions::read()).unwrap();
    let mut buf = [0u8; 5];
    file.read_at(&mut buf, 0).unwrap();
    assert_eq!(&buf, b"hello");
}
```

### Exam 4: Torn Write Produces Garbage

```rust
#[test]
fn torn_write_produces_garbage() {
    let config = SimConfig {
        torn_write_prob: 1.0,  // Always tear
        torn_write_garbage: true,
        ..Default::default()
    };
    
    let mut found_garbage = false;
    
    for seed in 0..100 {
        let env = SimEnv::with_config(seed, config.clone());
        let path = Path::new("/test.txt");
        
        let file = env.open(path, OpenOptions::write()).unwrap();
        // Write a known pattern
        file.write_at(&[0xAA; 4096], 0).unwrap();
        // Don't sync
        drop(file);
        
        env.crash();
        
        // Read back and check for garbage
        if let Ok(file) = env.open(path, OpenOptions::read()) {
            let mut buf = [0u8; 4096];
            let n = file.read_at(&mut buf, 0).unwrap_or(0);
            
            // Look for bytes that aren't 0xAA or 0x00
            for &b in &buf[..n] {
                if b != 0xAA && b != 0x00 {
                    found_garbage = true;
                    break;
                }
            }
        }
    }
    
    assert!(found_garbage, "Torn write simulation never produced garbage");
}
```

### Exam 5: Deterministic Replay

```rust
#[test]
fn deterministic_replay() {
    fn run_scenario(seed: u64) -> Vec<u64> {
        let env = SimEnv::new(seed);
        (0..10).map(|_| env.random()).collect()
    }
    
    let seed = 12345;
    let run1 = run_scenario(seed);
    let run2 = run_scenario(seed);
    
    assert_eq!(run1, run2, "Same seed must produce same sequence");
}
```

### Exam 6: Concurrent Reads (RealEnv only)

```rust
#[test]
fn concurrent_reads_work() {
    use std::thread;
    use std::sync::Arc;
    
    let env = RealEnv;
    let dir = tempdir().unwrap();
    let path = dir.path().join("test.txt");
    
    // Write test data
    let file = env.open(&path, OpenOptions::write()).unwrap();
    for i in 0u64..1000 {
        file.write_at(&i.to_le_bytes(), i * 8).unwrap();
    }
    file.sync().unwrap();
    
    // Read concurrently from multiple threads
    let file = Arc::new(env.open(&path, OpenOptions::read()).unwrap());
    
    let handles: Vec<_> = (0..10).map(|t| {
        let file = Arc::clone(&file);
        thread::spawn(move || {
            for i in 0u64..1000 {
                let mut buf = [0u8; 8];
                file.read_at(&mut buf, i * 8).unwrap();
                let val = u64::from_le_bytes(buf);
                assert_eq!(val, i, "Thread {} read wrong value at offset {}", t, i * 8);
            }
        })
    }).collect();
    
    for h in handles {
        h.join().unwrap();
    }
}
```

---

## Common Traps

### Trap 1: Mutex on File

**Wrong:**
```rust
pub struct RealFile(Mutex<fs::File>);
```

**Why:** Serializes all I/O. Your LSM tree will be single-threaded.

**Right:**
```rust
pub struct RealFile(fs::File);  // pread/pwrite are thread-safe
```

### Trap 2: Forgetting to Sync Directory

**Wrong:**
```rust
fn atomic_write(&self, path: &Path, data: &[u8]) -> Result<()> {
    let tmp = path.with_extension("tmp");
    fs::write(&tmp, data)?;
    fs::rename(&tmp, path)?;
    Ok(())
}
```

**Why:** The rename may not be durable. Power loss could leave you with neither file.

**Right:**
```rust
fn atomic_write(&self, path: &Path, data: &[u8]) -> Result<()> {
    let tmp = path.with_extension("tmp");
    let mut f = File::create(&tmp)?;
    f.write_all(data)?;
    f.sync_all()?;
    fs::rename(&tmp, path)?;
    if let Some(parent) = path.parent() {
        File::open(parent)?.sync_all()?;  // Sync directory!
    }
    Ok(())
}
```

### Trap 3: Clean Crash Simulation

**Wrong:**
```rust
fn crash(&mut self) {
    self.unstable.clear();  // Always clean cut
}
```

**Why:** Never produces torn writes. Your WAL might not actually check CRCs.

**Right:** Implement proper torn write simulation with configurable probability.

### Trap 4: Using Real Time in Tests

**Wrong:**
```rust
#[test]
fn test_timeout() {
    let start = Instant::now();
    // ... do something ...
    assert!(start.elapsed() < Duration::from_secs(1));
}
```

**Why:** Flaky on slow CI machines. Not deterministic.

**Right:** Use `env.now_micros()` and virtual time.

---

## Files to Implement

```
env/
├── Cargo.toml
├── README.md           # This file
└── src/
    ├── lib.rs          # Trait definitions, re-exports
    ├── real.rs         # RealEnv implementation
    ├── sim.rs          # SimEnv implementation
    └── sim/
        ├── mod.rs      # SimEnv struct
        ├── fs.rs       # SimFs, SimFileData
        ├── clock.rs    # Virtual clock
        └── config.rs   # SimConfig
```

---

## Dependencies

```toml
[package]
name = "env"
version.workspace = true
edition.workspace = true

[dependencies]
rand = { workspace = true }
thiserror = { workspace = true }

[dev-dependencies]
tempfile = "3"
```

---

## Success Criteria

You have completed this phase when:

1. All exam questions pass
2. `cargo test -p env` passes
3. `cargo clippy -p env` has no warnings
4. You can explain why `fsync` on the directory matters
5. You can explain what a torn write is and how your simulation produces them
