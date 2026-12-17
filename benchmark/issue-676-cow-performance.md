# Issue #676: Copy-on-write performance check

**Date:** 2026-11-01  
**Branch:** `Babcock`  
**Commit:** `699de2de` (`Added cow to syntax tree`)

## Result

The branch's formatter COW wrapper used more memory and took longer than the ordinary dictionary copies it replaces in this microbenchmark. With 30,000 copies of the float formatter dictionary, COW retained **12.137 MiB** versus **8.017 MiB** for independent dictionaries, and creating the copies took **0.195 s** versus **0.039 s** (about 5.1 times longer).

| Copies | Implementation | Creation (median) | Mutation (median) | Retained memory | Peak memory |
| --- | --- | ---: | ---: | ---: | ---: |
| 30,000, read only | `dict.copy()` | 0.0386 s | — | 8.017 MiB | 8.017 MiB |
| 30,000, read only | branch `copy_cow()` | 0.1949 s | — | 12.137 MiB | 12.138 MiB |
| 30,000, mutate 10% | `dict.copy()` | 0.0285 s | 0.0004 s | 8.017 MiB | 8.040 MiB |
| 30,000, mutate 10% | branch `copy_cow()` | 0.1921 s | 0.0280 s | 12.733 MiB | 12.756 MiB |

Each row is the median of five runs. The test copied the 11-entry float formatter used by `ValueNode`; the regular-dict path models the previous `self._FORMATTERS[token_type].copy()` behavior. For the mutation case, every tenth copy changed `precision` once. The measurements include the list and all retained copy objects under `tracemalloc`.

## Interpretation and limits

This is evidence against the current wrapper for this target: a proxy object with a parent reference costs more than copying this small dictionary, and the first write pays for materializing it. A larger shared object graph could have a different result, but the current formatter change does not show a memory or speed improvement at this workload.

This is a dependency-free microbenchmark of `LibraryOfCowgress.copy_cow()` loaded directly from `montepy/_abc/cow.py`. It does **not** measure full MCNP parsing, actual `ValueNode` construction, or syntax-tree COW. I could not run `pytest` or `benchmark/benchmark_big_model.py`: this environment lacks `sly`, and the attempt to install dependencies did not complete. Python reported by the system interpreter: 3.12.3.

## Reproduction

From the repository root, run Python with this snippet (it requires only the standard library):

```python
import gc, importlib.util, statistics, time, tracemalloc

spec = importlib.util.spec_from_file_location("montepy_cow", "montepy/_abc/cow.py")
cow = importlib.util.module_from_spec(spec)
spec.loader.exec_module(cow)
base = {
    "value_length": 0, "precision": 5, "zero_padding": 0, "sign": "-",
    "divider": "e", "exponent_length": 0, "exponent_zero_pad": 0,
    "as_int": False, "int_tolerance": 1e-6, "is_scientific": True,
}
N, REPS = 30_000, 5

def measure(mode, mutate):
    gc.collect()
    tracemalloc.start()
    start = time.perf_counter()
    if mode == "dict":
        copies = [base.copy() for _ in range(N)]
    else:
        shared = cow.LibraryOfCowgress(base)
        copies = [shared.copy_cow() for _ in range(N)]
    created = time.perf_counter()
    if mutate:
        for item in copies[::10]:
            item["precision"] = 6
    done = time.perf_counter()
    current, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    return created - start, done - created, current, peak

for mutate in (False, True):
    for mode in ("dict", "cow"):
        rows = [measure(mode, mutate) for _ in range(REPS)]
        print(mode, mutate, *(statistics.median(row[i] for row in rows)
                              for i in range(4)))
```
