Unicode extra-field traversal in `.3mf` auxiliary extraction.

Summary:
- Opening a crafted `.3mf` can write files outside the intended `Auxiliaries/` extraction directory.
- The caller validates `stat.m_filename`, but the extraction sink may instead use the Unicode path extra field.
- This was verified end-to-end against installed OrcaSlicer.

Affected code:
- caller-side check: [bbs_3mf.cpp](/Users/buszk/Workspace/claude-code-workdir/orcaslicer_src/src/libslic3r/Format/bbs_3mf.cpp#L1777)
- extraction sink: [bbs_3mf.cpp](/Users/buszk/Workspace/claude-code-workdir/orcaslicer_src/src/libslic3r/Format/bbs_3mf.cpp#L2631)

Root cause:
```cpp
std::string name(stat.m_filename);
std::replace(name.begin(), name.end(), '\\', '/');

if (name.find("/../") != std::string::npos) {
    continue;
}
```

Later:
```cpp
if (stat.m_is_utf8) {
    dest_file = stat.m_filename;
} else {
    ...
    dest_file = ZipUnicodePathExtraField::decode(extra.substr(0, n), stat.m_filename);
}
```

So:
- the filter checks `stat.m_filename`
- the sink may extract using `ZipUnicodePathExtraField::decode(...)`

If those differ, the validated path and extracted path are not the same string.

Verified archive layout:
- `stat.m_filename = Auxiliaries/safe.txt`
- `m_is_utf8 = 0`
- decoded path examples:
  - `Auxiliaries/../escape.txt`
  - `Auxiliaries/../../escape2.txt`
  - `Auxiliaries/../../../../escape4.txt`
  - `Auxiliaries/../../../../../../../../../tmp/orca_unicode_totmp.txt`

End-to-end verification:
1. A crafted `.3mf` is opened in OrcaSlicer.
2. Caller-side `"/../"` check sees only `Auxiliaries/safe.txt`.
3. Extraction uses the Unicode extra-field path instead.
4. Orca writes outside the intended `Auxiliaries/` subtree.

Verified writes:
- one-level escape:
  - [`/var/folders/py/hvwj0blj49z175xw_7_vlmxh0000gn/T/orcaslicer_model/Mon_Mar_09/00_00_33#38680#52/escape.txt`](/var/folders/py/hvwj0blj49z175xw_7_vlmxh0000gn/T/orcaslicer_model/Mon_Mar_09/00_00_33#38680#52/escape.txt)
- two-level escape:
  - [`/var/folders/py/hvwj0blj49z175xw_7_vlmxh0000gn/T/orcaslicer_model/Mon_Mar_09/escape2.txt`](/var/folders/py/hvwj0blj49z175xw_7_vlmxh0000gn/T/orcaslicer_model/Mon_Mar_09/escape2.txt)
- four-level escape:
  - [`/var/folders/py/hvwj0blj49z175xw_7_vlmxh0000gn/T/escape4.txt`](/var/folders/py/hvwj0blj49z175xw_7_vlmxh0000gn/T/escape4.txt)
- user-observed external temp target:
  - `/tmp/orca_unicode_totmp.txt`

Assessment:
- This is a real path-validation bypass.
- It is stronger than a temp-subtree escape because it can reach at least the user temp root, and in practice was observed reaching `/tmp`.
- That gives a local project-file open -> attacker-controlled file write primitive.

PoCs:
- recreated `/tmp` target:
  - [`/tmp/orca_text_poc/orca_unicode_aux_totmp.3mf`](/tmp/orca_text_poc/orca_unicode_aux_totmp.3mf)
- four-level escape:
  - [`/tmp/orca_text_poc/orca_unicode_aux_escape4.3mf`](/tmp/orca_text_poc/orca_unicode_aux_escape4.3mf)
- two-level escape:
  - [`/tmp/orca_text_poc/orca_unicode_aux_escape2.3mf`](/tmp/orca_text_poc/orca_unicode_aux_escape2.3mf)

Local confirmation:
- `miniz` reports the safe filename:
  - `stat.m_filename = Auxiliaries/safe.txt`
- Orca-compatible Unicode decode returns the traversal path:
  - `Auxiliaries/../../../../../../../../../tmp/orca_unicode_totmp.txt`

Recommended fix:
- Normalize and validate the exact path that will be extracted, after Unicode extra-field decoding.
- Reject absolute paths and any normalized path containing `..` segments.
- Enforce that the final canonical destination stays under the intended auxiliary extraction root.
