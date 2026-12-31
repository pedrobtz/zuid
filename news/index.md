# Changelog

## zuid (development version)

## zuid 0.1.0

CRAN release: 2026-12-11

- Initial CRAN submission.
- A README and two articles, “Reading what an identifier knows” and “A
  UUID in every alphabet”.
- A generator call given both `time` and `random` is a pure function of
  its arguments: the same arguments give the same identifiers, and the
  session’s monotonic state is left alone.
- [`snowflake()`](https://pedrobtz.github.io/zuid/reference/xid.md)
  takes `rollback = "reset"`, and keeps one sequence per layout shared
  by every worker, so alternating workers never repeat a value.
  [`scru64()`](https://pedrobtz.github.io/zuid/reference/scru128.md)
  keeps one state per node.
- Version 7 UUIDs, TypeIDs, SCRU128 and SCRU64 raise
  `zuid_overflow_error` at the end of their time range instead of
  wrapping or emitting a reserved timestamp.
- [`id_valid()`](https://pedrobtz.github.io/zuid/reference/id_parse.md)
  checks a zuid vector under its own alphabet, `min_length` and layout,
  and
  [`id_encode()`](https://pedrobtz.github.io/zuid/reference/id_encode.md)
  requires an ASCII `sep`.
- [`id_detect()`](https://pedrobtz.github.io/zuid/reference/id_detect.md)
  names each element’s format, or `NA` with its candidates when the
  evidence does not settle it; only structured formats are tried without
  a `hint`. `id_parse(format = NULL)` detects one format for the whole
  vector, or raises `zuid_ambiguous_error` or `zuid_mixed_error`.
- NanoID, Cuid2, Sqids and CID parse and validate, and
  [`nanoid()`](https://pedrobtz.github.io/zuid/reference/nanoid.md) and
  [`sqids()`](https://pedrobtz.github.io/zuid/reference/nanoid.md)
  generate.
  [`id_parse()`](https://pedrobtz.github.io/zuid/reference/id_parse.md)
  and
  [`id_valid()`](https://pedrobtz.github.io/zuid/reference/id_parse.md)
  take `alphabet` and `min_length` for NanoID and Sqids, and the
  parameters travel with the vector.
  [`id_fields()`](https://pedrobtz.github.io/zuid/reference/id_fields.md)
  reads a Sqid’s numbers and a CID’s version, codec, hash function and
  digest, and
  [`id_bytes()`](https://pedrobtz.github.io/zuid/reference/id_format.md)
  gives a CID’s binary form. A Sqid of no numbers is `""` and parses
  back, as the specification says; a NanoID has at least one symbol. A
  [`sqids()`](https://pedrobtz.github.io/zuid/reference/nanoid.md)
  element that is partly `NA` is an error.
- [`id_bytes()`](https://pedrobtz.github.io/zuid/reference/id_format.md)
  and
  [`id_from_bytes()`](https://pedrobtz.github.io/zuid/reference/id_format.md)
  keep names, as column names or list names. For a CID,
  [`id_bytes()`](https://pedrobtz.github.io/zuid/reference/id_format.md)
  returns a list of raw vectors.
- XID, ObjectId and Snowflake: parsing, fields and
  [`xid()`](https://pedrobtz.github.io/zuid/reference/xid.md),
  [`objectid()`](https://pedrobtz.github.io/zuid/reference/xid.md) and
  [`snowflake()`](https://pedrobtz.github.io/zuid/reference/xid.md).
  [`id_layout()`](https://pedrobtz.github.io/zuid/reference/id_layout.md)
  gives the Twitter, Discord, Instagram, Sonyflake and SCRU64 layouts
  and builds custom ones, whose sequence has at most 31 bits so it reads
  as an integer; a Snowflake is read and generated only under a layout,
  which travels with the vector.
  [`id_convert()`](https://pedrobtz.github.io/zuid/reference/id_convert.md)
  moves between `xid` and `objectid`.
- SCRU128, SCRU64 and KSUID parse, validate and read their fields, and
  [`scru128()`](https://pedrobtz.github.io/zuid/reference/scru128.md),
  [`scru64()`](https://pedrobtz.github.io/zuid/reference/scru128.md) and
  [`ksuid()`](https://pedrobtz.github.io/zuid/reference/scru128.md)
  generate them. The SCRU generators follow their references: monotonic,
  with counter overflow moving the timestamp forward, and a clock
  rollback beyond the tolerance a `zuid_clock_error` unless
  `rollback = "reset"`.
- ULID, TypeID and UPID:
  [`id_parse()`](https://pedrobtz.github.io/zuid/reference/id_parse.md),
  [`id_valid()`](https://pedrobtz.github.io/zuid/reference/id_parse.md),
  [`id_fields()`](https://pedrobtz.github.io/zuid/reference/id_fields.md)
  and the rest read them, and
  [`ulid()`](https://pedrobtz.github.io/zuid/reference/ulid.md),
  [`typeid()`](https://pedrobtz.github.io/zuid/reference/ulid.md) and
  [`upid()`](https://pedrobtz.github.io/zuid/reference/ulid.md) generate
  them. ULIDs from one session strictly increase, by the specification’s
  rule, with `zuid_overflow_error` when the random component would
  overflow.
- [`id_convert()`](https://pedrobtz.github.io/zuid/reference/id_convert.md)
  moves values between `uuid`, `ulid`, `typeid` and `upid`, keeping the
  bytes; other pairs are a `zuid_convert_error`.
- [`id_encode()`](https://pedrobtz.github.io/zuid/reference/id_encode.md)
  and
  [`id_decode()`](https://pedrobtz.github.io/zuid/reference/id_encode.md)
  write and read bytes of any length in hex, Crockford base32, RFC 4648
  base32 and base32hex, base36, base58, base62, base64url, the sortable
  base62 and base64 of the IETF draft, a caller’s alphabet (ShortUUID’s
  by default), Proquint and Niceware words. Each form writes what the
  mainstream Go and Python libraries write. Every encoding is also a
  UUID form in
  [`id_format()`](https://pedrobtz.github.io/zuid/reference/id_format.md)
  and
  [`id_parse()`](https://pedrobtz.github.io/zuid/reference/id_parse.md).
- [`uuid()`](https://pedrobtz.github.io/zuid/reference/uuid.md)
  generates UUID versions 1, 4, 6, 7 (the default) and 8 from the
  operating system’s entropy source, never R’s random number generator.
  Version 7 values from one session strictly increase, and `random` and
  `time` give reproducible output.
  [`zuid_info()`](https://pedrobtz.github.io/zuid/reference/zuid_info.md)
  reports the entropy source and the generator state.
- [`id_parse()`](https://pedrobtz.github.io/zuid/reference/id_parse.md)
  and
  [`id_valid()`](https://pedrobtz.github.io/zuid/reference/id_parse.md)
  read UUIDs in every RFC 9562 text form (canonical, compact, URN,
  braced, uppercase) and validate them at three levels: syntax,
  structure and strict.
- [`id_fields()`](https://pedrobtz.github.io/zuid/reference/id_fields.md),
  [`id_time()`](https://pedrobtz.github.io/zuid/reference/id_fields.md)
  and
  [`id_version()`](https://pedrobtz.github.io/zuid/reference/id_fields.md)
  read the version, variant, time, clock sequence, node and random bits
  of every UUID version.
- [`id_format()`](https://pedrobtz.github.io/zuid/reference/id_format.md),
  [`id_bytes()`](https://pedrobtz.github.io/zuid/reference/id_format.md)
  and
  [`id_from_bytes()`](https://pedrobtz.github.io/zuid/reference/id_format.md)
  move between text forms and bytes;
  [`id_from_bytes()`](https://pedrobtz.github.io/zuid/reference/id_format.md)
  has no default format.
- [`uuid_nil()`](https://pedrobtz.github.io/zuid/reference/uuid_nil.md),
  [`uuid_max()`](https://pedrobtz.github.io/zuid/reference/uuid_nil.md)
  and
  [`id_formats()`](https://pedrobtz.github.io/zuid/reference/id_formats.md).
- zuid vectors keep their class through subsetting, assignment,
  [`c()`](https://rdrr.io/r/base/c.html),
  [`rep()`](https://rdrr.io/r/base/rep.html),
  [`unique()`](https://rdrr.io/r/base/unique.html) and data frames,
  compare by value, sort by bytes, and combine with vctrs when it is
  loaded.
- [`zuid_info()`](https://pedrobtz.github.io/zuid/reference/zuid_info.md)
  reports the package version and the generated tables compiled into it,
  the Niceware word list and the Sqids blocklist, with their pinned
  upstream sources.
