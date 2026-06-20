# khatmah-recitations

Quran recitation audio + word-timed transcripts for the **Khatmah** app, served over
`raw.githubusercontent.com` (same delivery model as `khatmah-hafs-qcf4` /
`khatmah-warsh-qcf4`).

## Layout

```
<riwaya>/<reader-id>/
  audio/<surah>.opus        # 1..114, one Opus file per surah
  transcript/<surah>.json   # 1..114, segment-timed transcript (start/end/words)
```

Raw URL pattern:

```
https://raw.githubusercontent.com/LhacenMed/khatmah-recitations/main/<riwaya>/<reader-id>/audio/<surah>.opus
https://raw.githubusercontent.com/LhacenMed/khatmah-recitations/main/<riwaya>/<reader-id>/transcript/<surah>.json
```

## Readers

| Riwaya | Reader id        | Name                              |
|--------|------------------|-----------------------------------|
| warsh  | `mohamed-laghdaf`| الشيخ محمد لغظف ولد محمد سيدي       |
